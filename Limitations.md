## Graph Limitations
* When you create a graph, you must add `Material Input` and `Material Output` nodes everytime.   
* When you create a graph, it instantly opens. That's why renaming graph can be hard.  
* You can open only one window at a time.  

## Node Limitations
* Sometimes dragging ports can cause some glitches.  
* Some of texture nodes reqiures more computing power like `Noise Texture`, `Voronoi Texture`. That's why be careful while using them.  
* `RGB Curve` node requires extra setup before using it.  

## Generating Subgraph Limitations
* Adding and removing ports from `Material Input` and `Material Output` nodes, causes to disconnects input ports from subgraph in shader graph.  
* There is one line of functions for each output in HLSL file. That's why depending on your node setup, shader optimisation might be worse.  

## Unity Limitations
* In Unity Version 2020.3, there is no Built-In support for Shader Graph.  
* You can't use one subgraph for each vertex and fragment blocks in Shader Graph at the same time.