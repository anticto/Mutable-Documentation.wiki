> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Edit-Mesh-Section).

---

<img width="214" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/19ff6f54-9be8-4799-970d-d0713e00ef0d.png">

## Function

Modify part of the textures connected to the material parameters of a Mesh Section.

## Use Cases

Add a skin tight bandage to the forearm of a character that can be done with just texture and normal map.
Change the whole skin of a burnt defeated character to coal black.
Add wrinkles to make an aged face.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). In addition to that, this node has the following properties:

<img width="385" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/9db6726a-2039-42df-9d0f-bc38c0a4c9b9.png">

**Reference Material:** The reference material that determines the parameters that can be edited. One texture pin and one mask pin is exposed per texture parameter that the material has. It is usually the same material used by the Mesh Sections being edited.

**Edit UV Channel:** UV Channel to use to create the blocks to decide the parts of the texture to patch mesh.

**Grid Size** : Size of the grid where blocks will be defined.

**Layout** : Blocks defined in the UV layout to be patched.

## Input Pins

**(texture parameter name):** The texture that will be blended on the modified material's original texture. There is one of these pins per texture parameter in the reference material but connecting them is optional. When the pin is empty the corresponding texture parameter will be left unaltered.

**(texture parameter name) Mask:** Optional texture restricting the exact pixels that will be modified by the changes. White for what is completely replaced, black for what is left as the parent is. Grey is used as blending factor between the two. The mask only applies to the texture parameter with its same name, if there is something connected there, and only for the blocks defined in the layout properties.

## Output Pins

**Modifier:** The resulting modifier.
