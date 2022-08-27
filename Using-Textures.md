# Texture Nodes
## All Textures
All textures workflow same as like in Blender. But there is some more setup required in Unity.  

![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/alltextures_v2.PNG)

## Image Texture
To create Image Texture Node, just drag your image to Blender Node Graph Editor or create new Image Texture Node with `Shift + A` then drag your image to texture socket.

![](https://github.com/Warwlock/blender-nodes-subgraph/blob/main/Images/imagetexture_v2.gif)

## Limitations
High calculation needed textures:  
* Noise Texture  
* Voronoi Texture  
* Musgrave Texture  

Those textures are procedurally generated textures. That's why using them too much and in high settings will result so much calculations in gpu side. So be careful while using those textures.