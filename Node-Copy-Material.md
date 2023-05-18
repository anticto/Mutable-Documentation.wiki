![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e960eca2-e9ae-4f68-b139-71074e075827)

***

## Function
Duplicates a  [[ /w/mutable/unreal-engine-4/user-documentation/nodes/material/  | Material Node]]. Duplicates all Material Node inputs and properties except for the Mesh. A new Mesh has to be defined through the Mesh pin.

***

## Use Cases

Modify a Material Node mesh without having to create and configure a new Material Node.

***

## Node Properties

This material does not have any property.

***

## Input Pins

**Base Material:** Material Node to duplicate. Only a Material Node can be connected to this pin (a connection through an [[ /w/mutable/unreal-engine-4/user-documentation/nodes/import-pin/| Import Material Pin]] is also allowed).

**Mesh:** New mesh section that this Material will be use.

***

## Output Pins

**Material:** The resulting duplicated Material with the new Mesh.
