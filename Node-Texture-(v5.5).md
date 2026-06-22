> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Texture).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/431dcbaf-5ecc-4081-96ed-4632c3e0a36f.png)

***

## Function

Add a Mutable texture to the graph, it can only be a 2D texture. The texture will be converted to Mutable's own storage format, the original texture asset won't be included in in the packaged game. It will be possible to modify the texture in-game.

***

## Use Cases

Override one of the textures of a mesh section's material.
Connect it to texture operation nodes to generate a new customized texture.
Define a mask to restrict other modifications.

***

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/43da951f-f5e5-47ea-a26e-a7373182b101.png)

**Texture:** The original Texture asset that will be this node's source art.

***

## Output Pins

**Texture:** The Mutable Texture converted from the source art texture asset.