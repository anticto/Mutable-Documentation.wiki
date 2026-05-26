> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Node-Copy-Mesh-Section-(v5.8)).

---

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e960eca2-e9ae-4f68-b139-71074e075827)

***

## Function
Duplicates a Mesh Section node by copying its material inputs and properties with the exception of the mesh. A new has to be defined through the mesh pin.

***

## Use Cases

Modify an existing [Mesh Section](Node-Mesh-Section-(v5.5)) node without having to create a duplicate.

***

## Node Properties

This node does not have any property.

***

## Input Pins

**Base Mesh Section:** Mesh Section node to duplicate.

**Mesh:** New mesh that this Mesh Section will instead use.

***

## Output Pins

**Mesh Section:** The resulting duplicated Mesh Section with the new mesh.
