<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/604054368-3cb76f2f-a5e4-4c76-a52a-bc57c1c63e9d.png" />

The [Modifier](Modifiers) version of [Mesh Remove](Mesh-Remove): it removes the shared geometry from every Mesh Section selected by its tags, instead of from a single connected Mesh. When the removed geometry covers one or more full layout blocks, those blocks are removed, freeing layout space in the final Texture.

This modifier has the common [modifier properties](Modifiers) and no additional properties.

> [!WARNING]
> Each LOD is processed individually, so the Remove Mesh vertices need to match the modified Mesh vertices at every LOD.