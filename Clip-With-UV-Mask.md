<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/604054602-94aa7815-08d4-4e85-96be-32e55d926791.png" />

A [Modifier](Modifiers) that removes the geometry of an affected Material selected by the UV layout Mask Texture connected to it. Only the faces that fall completely inside the mask are removed, along with the vertices and edges that define only deleted faces. It allows fine-grained Mesh clipping in texture space.

## Properties

This modifier has the common [modifier properties](Modifiers). In addition:

* **UV Channel for Mask:** UV channel used to test the geometry against the Mask Texture.
* **Face Cull Strategy:** Decides which faces are removed during clipping.
