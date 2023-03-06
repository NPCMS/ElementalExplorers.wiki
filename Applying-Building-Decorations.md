# Workflow

* Create a static grammar in Grammars.cs this should be a static list<string>.
* Apply this grammar to a building class based on the information you have about the building in OSMbuildingDataClassesNode.cs (constructor I believe)
* Construct a parser for this grammer by implementing the AbstractDescentParser.cs this should be quite easily done by  copying the example one and changing the terminal tokens.
* Then inside of this parse you have to have a draw function. This could involve changing the createRoof function for example in DataToObjects.cs . We could potentially extend functionality so that they are supplied a prefab (random from a list) as an input parameter. The rest of the base functionality should make it quite easy. The main task that is left will be asset finding / creation.