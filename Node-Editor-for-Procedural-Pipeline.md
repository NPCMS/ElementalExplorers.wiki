
# Overview
This tool is a unity editor extension that allows the construction of a Directed Acyclic Graph (DAG) to visualise, debug and implement procedural pipelines.
It is built using xNode (https://github.com/Siccity/xNode)
<details>
<summary>Any issues with finding xNode or other package related issues?</summary>
<br>
xNode needs to be added to your manifest.json file.
To do this navigate to the root of you unity project and go into Packages/manifest.json add an additional item as follows:

``` "com.github.siccity.xnode": "https://github.com/siccity/xNode.git" ```

</details>

## Structure
The entire tool is held in ```Assets/ProceduralPipeline```. There are 3 relevant folders in this directory:

### GraphTemplate
This folder holds the xNode graph creating script. It shouldn't need modification and allows the creation of serializable bespoke graphs.

### Graphs
This folder holds instances (Scriptable Objects) of a pipeline, every iteration or variation of the graph should be stored here.
To create a new graph, right click and select ```Create/Procedural Pipeline```

### Nodes
This is where individual nodes are implemented. Any node in this folder will be available in all graphs allowing for reusabillity.
The process for creating a new node is as follows:
1. Create a new folder for the node: ```Node/myNewNode```
2. Right click and select ```Create/xNode/Node C# Script```. This creates a new C# script that represents the node and any inputs and outputs.
3. Open the script and follow the xNode documentation for implementation. The node must inherit from ExtendedNode for the additional functionality added, or from OutputNode if the node is an output. To help, below is a commented example node implementation that has a single > float input and 2 float outputs:
```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

public class SimpleNode : ExtendedNode {

	// Use this for initialization
	protected override void Init() {
		base.Init();
	}

	// define inputs and outputs for the node using the tags
	[Input] public float value;
	[Input] public float[] someReferenceCreatedByPipeline;
	[Output] public float result1;
	[Output] public float result2;
	
	// Return the correct value of an output port when requested
	public override object GetValue(NodePort port)
	{
		// Check which output is being requested. 
		if (port.fieldName == "result1")
                {
                    // Return precomputed result1 (value + 1)
                    return result1;
		}
		if (port.fieldName == "result2")
		{
			// Return precomputed result2 (value - 1)
			return result2;
		}
		// Hopefully this won't ever happen, but we need to return something
		// in the odd case that the port isn't "result"
		else return null;
	}

	//this is where the values are computed
	//run by the ProceduralManager script when building the pipeline
	public override void CalculateOutputs(Action<bool> callback)
	{
		//get the single input
		//string is variable name followed by the variable as a fallback
		//value can be set by the editor if no connection is made, so must be set as the fallback parameter
		float inputValue = GetInputValue("value", value);
		result1 = inputValue + 1;
		result2 = inputValue - 1;
		//callback when the computation has finished
		//true if the node successfully executed, false otherwise
		//false will stop the execution of the pipeline
		callback.Invoke(true);
	}

	//Set any reference values created by the pipeline (e.g. textures, api data) to null
	//So that garbage collection collects and reduces pipeline size/memory footprint
	public override void Release()
	{
		someReferenceCreatedByPipeline = null;
        }
}
```
These nodes can then be added to the graph and used. The callback function allows for asynchronous computation, as long as the callback is from the main thread.

The ```Release()``` function should set any reference types in the input/output which are created within the pipeline as null. For example, a Material reference in the Assets folder would not have to be set to null as it persists regardless of the pipeline however elevation data which is created by the pipeline should be set to null on any input/output. This clears any references to the object within the pipeline therefore allowing the garbage collector to remove it from memory, avoiding large memory usage and large asset size.

Here is an example of a simple OutputNode:
```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

public class OutputTerrainMaterialNode : OutputNode
{
    //output nodes should have no output connections, only inputs
    [Input] public string identifier;
    [Input] public Texture2D texture;

     // Use this for initialization
     protected override void Init() {
         base.Init();
     }

    //this function will be called by the ProceduralManager at the end of execution
    //a function in manager will then be called from this node applying whatever output this node has recieved
    public override void ApplyOutput(ProceduralManager manager)
    {
        //calls the set material texture function in the manager, and gets the inputs
        manager.SetTerrainMaterialTexture(GetInputValue<string>("identifier", identifier), GetInputValue<Texture2D>("texture", texture));
    }

    //no computation is required so CalculateOutputs instantly calls success
    public override void CalculateOutputs(Action<bool> callback)
    {
        callback.Invoke(true);
    }
}

```


## Notes
### Styling
The main styling we are concerned with is changing the colour of various output and input connections. To modify these right click on the graph and select preferences to edit the colours.

### Previews
Nodes are also responsible for their own custom GUI. ExtendedNode has a virtual function:
```csharp
public virtual void ApplyGUI() { }
```
where the node can override and call GUI functions.
An example of a custom GUI for rendering a preview texture is as follows:
```csharp
    public override void ApplyGUI()
    {
        base.ApplyGUI();

        EditorGUILayout.LabelField(new GUIContent(preview), GUILayout.Width(128), GUILayout.Height(128));
    }
```

Where 'preview' is a ```Texture2D``` which was initialised in the CalculateOutputs method.

### Menus
When adding a node by default it will appear in the right click menu, it is possible and recommended to embed nodes in sub menus to prevent clutter. To do this read https://github.com/Siccity/xNode/wiki/Nodes at the bottom under Tips the process is explained.

# Data types

All data types must be serializable, so the class/struct should have the [System.Serializable] attribute and contain no references or other unserializable data.

## Current data types

All of these types cannot be cast, trying to connect ports with differing types will most likely output null.

```GlobeBoundingBox``` is a struct containing four double precision floats containing latitude and logitudes defining a bounding box on the globe.

```ElevationData``` is a class containing a 2D float array (has to be normalized between 0-1 before output), the minimum and maximum height to scale and offset the terrain on output.

```Texture2D``` is a Unity class containing a 2D array of colours to represent a image.  

Other built in data types e.g. ```float```, ```integer```, ```double``` ports can be connected together as long as they can be cast.

# Nodes
## FetchCorrectBBox
|             | FetchCorrectBBox                                                                                                                   |
|-------------|------------------------------------------------------------------------------------------------------------------------------------|
| Description | Generates a bounding box from a Lat Long pair, where the lat long pair is the bottom left and the width is the offset right and up |
| Inputs      | Lat (double), Long (double), Width (double)                                                                                        |
| Outputs     | GlobeBoundingBox                                                                                                                   |
