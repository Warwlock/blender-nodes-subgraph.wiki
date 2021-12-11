# Texture Nodes
## All Textures
All textures workflow same as like in Blender. But there is some more setup required in Unity.  

![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/textureusage_1.PNG)

## Vector Input
You must connect `Vector` input in Texture Nodes to any `Vector3` socket in Material Input Node.  
Then use `Position Node` or `UV Node` in Shader Graph.  

![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/textureusage_2.PNG)  
![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/textureusage_3.PNG)  

## Image Texture
In Image Texture Node, you should also connect `Image Texture` input to any `Texture2D` socket in Material Input Node.  

![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/textureusage_4.PNG)  
![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/textureusage_5.PNG)  

## Limitations
High calculation needed textures:  
* Noise Texture  
* Voronoi Texture  
* Musgrave Texture  

Those textures are procedurally generated textures. That's why using them too much and in high settings will result so much calculations in gpu side. So be careful while using those textures.