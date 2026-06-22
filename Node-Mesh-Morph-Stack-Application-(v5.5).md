> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Mesh-Morph-Stack-Application).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/5ffc268b-de10-48c0-8d7d-45bcb7b0760b.png)

***

## Function

Apply a [Mesh Morph Stack Definition](Node-Mesh-Morph-Stack-Definition-(v5.5)) node to a mesh.

***

## Use Cases

If the amount of morph targets to apply to a  mesh is large, it is recommended to use a Morph Stack Application (with a [Mesh Morph Stack Definition](Node-Mesh-Morph-Stack-Definition-(v5.5)) node) instead of using several [Mesh Morph](Node-Mesh-Morph-(v5.5)) nodes. 

***

## Node Properties

This node has no properties.

***

## Input Pins

**Mesh**: The skeletal mesh to be morphed.

**Stack**. The stack definition to apply to the skeletal mesh.

***

## Output Pins

**Result Mesh**:  The morphed mesh.