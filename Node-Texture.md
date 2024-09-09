![image](https://github.com/user-attachments/assets/431dcbaf-5ecc-4081-96ed-4632c3e0a36f)

***

## Function

Add a Mutable texture to the graph. The texture will be converted to Mutable's own storage format, the original texture asset won't be included in in the packaged game. It will be possible to modify the texture in-game.

***

## Use Cases

Override one of the textures of a mesh section's material.
Connect it to texture operation nodes to generate a new customized texture.
Define a mask to restrict other modifications.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/bf407458-bd84-4d0d-908e-ce5c8bd0ec0e">

**Texture:** Texture asset that will be this texture output.

***

## Output Pins

**Texture:** Texture value defined by this node.