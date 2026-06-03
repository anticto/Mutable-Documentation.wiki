<img width="170" alt="image" src="https://github.com/user-attachments/assets/76553f7c-2f39-4e92-b715-998543afc98f">

Removes the part of a mesh section that is completely enclosed in a mesh volume. It only removes the faces that fall completely inside the cutting volume, along with the vertices and edges that define only faces that are deleted. The cutting volume is supplied as a Skeletal or Static mesh through the **Clip Mesh** input.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties). In addition to that, this node has the following properties:

<img width="397" alt="image" src="https://github.com/user-attachments/assets/45fc0bbe-3fcd-4313-9201-efc4cbfd78c2">

**Transform** : 3D transform to apply to the clip mesh before clipping the modified mesh section.

## Preview

The CO Preview widget in the UI will display the currently set input Clip Mesh together with a 3D transform widget that can be used fort adjustment.

<img width="325" alt="image" src="https://github.com/user-attachments/assets/bcb3b14f-0b75-4cfc-94b4-e68873e6cfa5">