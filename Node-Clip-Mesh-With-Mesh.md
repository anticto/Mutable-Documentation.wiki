![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/29664f25-d142-4a6f-af3b-a2a84024f64a)

***

## Function

Removes the part of a mesh section that is completely enclosed in a mesh volume. It only removes the faces that fall completely inside the cutting volume, along with the vertices and edges that define only faces that are deleted.

***

## Use Cases

Remove geometry from occluded parts of the base object, like the head when wearing a full helmet.
Remove the same geometry from many different child objects, across any LOD, like when a jacket uses a volume to remove any shirt, torso, hoodie, and accessory that is under it, hidden from the player, keeping the visible parts intact.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/a042ab75-0aeb-4f99-8673-83cdd4f4f75d">

**(Customizable Object searchbox):** Customizable Object from the same hierarchy that contains the material that is being removed from.

**(Clipping Method):** ComboBox to decide which method will select the mesh section that is going to be clipped. The options are: **Mesh Section**, **Tags** or **Mesh Section & Tags**.

**(Material dropdown):** Material that is being removed from. The faces from this material that are completely enclosed within the input Clip Mesh are deleted, along with any dangling edges and vertices.

**Tags **(array)**:** Tags defined by this material modification. Any [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/|Material Node]] that defines any of these tags, also receives the material removal when the Customizable Object this node is connected to is active.

(IMPORTANT) Changing from Material to Tags will set the selected material to "None". Also, changing from Tags to Material will clear the array of tags.

***

## Input Pins
**Clip Mesh:** Skeletal or Static mesh defining the volume that encapsulates everything that needs to be deleted.

***

## Output Pins

**Modifier:** Modifier that activates with the Customizable Object it is connected to, but cuts the mesh section chosen in the node properties and any other mesh section in any customizable object in the same hierarchy that has any of the same tags defined. The modification removes the faces enclosed by the clip mesh from those mesh sections, and any vertex and edge that was only defined by deleted faces.