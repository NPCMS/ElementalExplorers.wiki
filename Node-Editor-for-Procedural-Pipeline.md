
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
The entire tool is held in ```Assets/ProceduralPipeline```. Inside this folder there are 