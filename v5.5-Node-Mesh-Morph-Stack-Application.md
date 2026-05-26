> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](v5.8-Node-Mesh-Morph-Stack-Application).

---

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5ffc268b-de10-48c0-8d7d-45bcb7b0760b)

***

## Function

Apply a [Mesh Morph Stack Definition](v5.5-Node-Mesh-Morph-Stack-Definition) node to a mesh.

***

## Use Cases

If the amount of morph targets to apply to a  mesh is large, it is recommended to use a Morph Stack Application (with a [Mesh Morph Stack Definition](v5.5-Node-Mesh-Morph-Stack-Definition) node) instead of using several [Mesh Morph](v5.5-Node-Mesh-Morph) nodes. 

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