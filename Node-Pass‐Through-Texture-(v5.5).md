> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Pass‐Through-Texture).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/910832b0-c060-4122-aba2-1fb43a2f6bb9.png)

***

## Function

Add a pass-through texture to the graph, it can be any type of texture. The texture asset will be just referenced from Mutable and its contents not accessed, the original texture asset will be included in in the packaged game. It won't be possible to modify the texture in-game, just switch it with other pass-through textures in switch or variation nodes.

***

## Use Cases

Override one of the textures of a mesh section's material.

***

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/9bc1f76b-504b-4b5b-acd5-944e1adf7d5b.png)

**Texture:** The original Texture asset that will be referenced in this node. It doesn't have to be a 2D texture, it can be any type of texture derived from UTexture.

***

## Output Pins

**Texture:** The referenced texture, to be connected to a Mesh section's material channel or to a switch or variation node.