<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/603510915-e95ce009-5862-4e59-a6dd-dda9fcde1056.png" />

Removes the part of a Skeletal Mesh that is completely enclosed in a mesh volume. The Skeletal Mesh to modify is provided through the **Base Skeletal Mesh** input, and the enclosing volume through the **Clip Skeletal Mesh** input.

Clipping is done per LOD: each LOD of the Base Skeletal Mesh is clipped with the **matching** LOD of the Clip Skeletal Mesh (LOD 0 with LOD 0, LOD 1 with LOD 1, and so on).

> [!WARNING]
> If the Clip Skeletal Mesh does not have a LOD at the same index as the base LOD being processed, that base LOD is left unclipped. Make sure the Clip Skeletal Mesh has as many LODs as the base mesh you intend to clip.
