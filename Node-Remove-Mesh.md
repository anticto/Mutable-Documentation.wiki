<img width="967" height="485" alt="image" src="https://github.com/user-attachments/assets/3cb76f2f-a5e4-4c76-a52a-bc57c1c63e9d" />

Remove the faces of a mesh section that are defined only by vertices with matching position in the mesh section mesh and the input mesh. It also removes any vertices and edges that no longer form a face. If the mesh removed covers at least all the faces included in one or more layout blocks, those blocks are removed, freeing final texture layout space. Only faces with the 3 matching vertexes are removed. The geometry to remove is supplied through the **Remove Mesh** input, which acts as a mesh "mask": the faces it contains are deleted from the mesh section being modified.

> [!WARNING]
> Each LOD is processed individually, so the input mesh's LOD vertices need to match the modified mesh vertices at all LODs. This usually doesn't work with automatically generated LODs for the input remove mesh.

## Properties

This node is a modifier and has all the [standard modifier properties](Modifiers). This node doesn't have any additional properties.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e8d74d30-afd3-430e-add8-392087bd897c">

