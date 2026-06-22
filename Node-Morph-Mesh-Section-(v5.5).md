> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Morph-Mesh-Section).

---

<img width="145" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8b0e40f3-eb2a-4ba2-9043-a372b2c9bacd.png">

## Function

Bake one morph on a mesh section with a given weight.

## Use Cases

Apply a character's nose shape when selected.
Deform an accessory when another one is selected.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). In addition to that, this node has the following properties:

<img width="395" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/50288898-b592-45f9-ba0d-a4de8d578c16.png">

**(Material dropdown):** Parent material that has its morph activated.

**Morph Target **(dropdown)**:** Name of the morph target to apply to the modified mesh section. This is a morph that must exist in the modified mesh section's base mesh. Otherwise the modifier will have no effect.

## Input Pins

**Factor** : Scalar value used to control the morph weight. If it is not connected the default weight of 1 is used.

## Output Pins

**Modifier:** Modifier that will morph the mesh sections where it is applied.
