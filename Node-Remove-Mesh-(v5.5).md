> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Mesh-Remove-(Modifier)).

---

<img width="179" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/3065d44b-75f6-4ce6-9199-47049aa25686.png">

## Function
Remove the faces of a mesh section that are defined only by vertices with matching position in the mesh section mesh and the input mesh. It also removes any vertices and edges that no longer form a face. If the mesh removed covers at least all the faces included in one or more layout blocks, those blocks are removed, freeing final texture layout space. Only faces with the 3 matching vertexes are removed.

## Use Cases

Fine-grained artist-controlled selection of geometry to be clipped.

WARNING: Each LOD is processed individually, so the input mesh LOD vertices need to match the modified mesh vertices at all LODs. This usually doesn't work with automatically generated LODs for the input remove mesh.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). This node doesn't have any additional properties.

<img width="395" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e8d74d30-afd3-430e-add8-392087bd897c.png">

## Input Pins

**Remove Mesh:** Mesh to be removed. A kind of mesh "mask", the faces included in this mesh are to be deleted from the mesh section being modified.

## Output Pins

**Modifier:** Modifier that will remove the mesh when applied.
