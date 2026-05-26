> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Node-Clip-With-UV-Mask-(v5.8)).

---

<img width="144" alt="image" src="https://github.com/user-attachments/assets/a4e60eb7-f7b5-41cb-977f-d94c8df34d9e">

## Function

Remove all the geometry selected by a UV layout mask texture.

## Use Cases

Fine grained mesh clipping in texture space.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). In addition to that, this node has the following properties:

<img width="394" alt="image" src="https://github.com/user-attachments/assets/9519f883-93c5-4938-a008-f4f07be611f0">

**UVChannel for Mask:** UV Channel to use to create check the geometry against the mask texture.

## Input Pins

**Texture** : Mask to use against the selected UV channel faces to select what parts of the mesh to remove.

## Output Pins

**Modifier:** Modifier that will perform the mesh removal.