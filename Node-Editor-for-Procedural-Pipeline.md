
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
3. Open the script and follow the xNode documentation for implementation. To help, below is a commented example node implementation that has a single > float input and 2 float outputs:
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

public class SimpleNode : Node {

	// Use this for initialization
	protected override void Init() {
		base.Init();
	}

	// define inputs and outputs for the node using the tags
	[Input] public float value;
	[Output] public float result1;
	[Output] public float result2;
	
	// Return the correct value of an output port when requested
	public override object GetValue(NodePort port)
	{
		// Check which output is being requested. 
		// In this node, there aren't any other outputs than "result".
		if (port.fieldName == "result1")
		{
			// Return input value + 1
			return GetInputValue<float>("value", this.value) + 1;
		}
		if (port.fieldName == "result2")
		{
			// Return input value - 1
			return GetInputValue<float>("value", this.value) - 1;
		}
		// Hopefully this won't ever happen, but we need to return something
		// in the odd case that the port isn't "result"
		else return null;
	}
}
```
These nodes can then be added to the graph and used.

## Notes
### Styling
The main styling we are concerned with is changing the colour of various output and input connections. To modify these right click on the graph and select preferences to edit the colours.

### Previews
By default only fields are shown, it is possible to add a texture visualisation to a node when relevant and instruction on how to do this can be found here https://github.com/Siccity/xNode/wiki/Node-Editors

### Menus
When adding a node by default it will appear in the right click menu, it is possible and recommended to embed nodes in sub menus to prevent clutter. To do this read https://github.com/Siccity/xNode/wiki/Nodes at the bottom under Tips the process is explained.
