# Overview
This tool is a unity editor extension that allows the construction of a Directed Acyclic Graph (DAG) to visualise, debug and implement procedural pipelines.

## Implementation Principles
There are 2 major components to the implementation: **Logic** and **UI**

### Logic
This involves the modelling and saving of the graph in addition to handling rule enforcement and data flow

### UI
This renders the graph to the screen and allows for interaction and visualisation of data flow through the pipeline

## Structure

The basic structure is as follows, the graph contains nodes and edges.
Edges represent the flow of data from one node's output to another's input.
Nodes themselves are in essence functions, they implement an interface with a run method that is called to execute the nodes. Their inputs and outputs are in the form of sockets and a node can have any number of inputs and outputs. Output sockets take the data from one node and distribute it to any relevant input nodes (one to many). Input sockets receive this data (1 to 1). To paraphrase, output sockets can connect to many inputs, but input sockets can connect to only one output. Both types of socket have a datatype they are capable of receiving and transmitting which type restricts the flow of data.