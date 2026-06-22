> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Mesh-Morph-Stack-Definition).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/bd89ed2a-4d2d-4560-a879-59b5f3e46572.png)

***

## Function

Provide a simple workflow to assign weights to a large number of morphs targets in a mesh.

***

## Use Cases

If the amount of morph targets to apply to a mesh is large, it is recommended to use a Morph Stack Definition (with a [Mesh Morph Stack Application](Node-Mesh-Morph-Stack-Application-(v5.5)) node) instead of using several [Mesh Morph](Node-Mesh-Morph-(v5.5)) nodes.

***

## Node Properties

This node has no properties.

***

## Input Pins

**Mesh**: The skeletal mesh which contains the morph targets to modify.

**(Morph target name) Target**: Optional, when this pin is not connected to a float or curve node, the morph target will not be applied.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/dd32de67-e3a9-4e46-9e24-06d1498f9706.png)

***

## Output Pins

**Stack**: Stack definition with all the linked morphs prepared to be apply.
