![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b59d7c4a-4b11-464e-a87a-5fc2f8558a35)

***

## Function

Apply a pose to a mesh. Modifies the skeleton's reference pose and adjusts the vertices' positions accordingly.

***

## Use Cases

Change the pose of a character to make it taller.
It can be used in Group Projector nodes to project textures in a specific pose. It may be useful to project to specific mesh parts without interference from nearby parts.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/b8ccac50-788b-42c5-aba8-2b5e407baceb">

**(Pose Asset):** Pose to apply to the mesh.

***

## Input Pins

**Mesh:** Mesh to apply the pose to.

**Table Pose:** Pose asset supplied by a data table. Allows to have different poses per table row. Overwrites the Pose Asset specified in the node properties. 

***

## Output Pins

**Mesh:** Mesh with the applied pose.