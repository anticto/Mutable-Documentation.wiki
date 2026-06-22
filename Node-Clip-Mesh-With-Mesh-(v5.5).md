> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Clip-Mesh-With-Mesh).

---

<img width="170" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/76553f7c-2f39-4e92-b715-998543afc98f.png">

## Function

Removes the part of a mesh section that is completely enclosed in a mesh volume. It only removes the faces that fall completely inside the cutting volume, along with the vertices and edges that define only faces that are deleted.

## Use Cases

Remove geometry from occluded parts of the base object, like the head when wearing a full helmet.
Remove the same geometry from many different child objects, across any LOD, like when a jacket uses a volume to remove any shirt, torso, hoodie, and accessory that is under it, hidden from the player, keeping the visible parts intact.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). In addition to that, this node has the following properties:

<img width="397" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/45fc0bbe-3fcd-4313-9201-efc4cbfd78c2.png">

**Transform** : 3D transform to apply to the clip mesh before clipping the modified mesh section.

## Preview

The CO Preview widget in the UI will display the currently set input Clip Mesh together with a 3D transform widget that can be used fort adjustment.

<img width="325" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/bcb3b14f-0b75-4cfc-94b4-e68873e6cfa5.png">

## Input Pins

**Clip Mesh:** Skeletal or Static mesh defining the volume that encapsulates everything that needs to be deleted.

## Output Pins

**Modifier:** Modifier that cuts the modified mesh section with the given clip mesh.