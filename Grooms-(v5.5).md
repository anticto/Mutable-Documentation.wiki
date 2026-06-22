> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Grooms).

---

⚠️**EXPERIMENTAL**⚠️

# Overview
This feature is currently experimental, so expect limitations, bugs, and future API breakage.

## Current Limitations
* Modifier nodes can not be applied to Mesh Components bound by grooms.
* Mutable generated Skeletal Mesh must have the same number of LODs as the Source Skeletal Mesh in the Binding Asset.

## Requirements
To use grooms with Mutable you need to enable _Grooms Extensions For Mutable_ plugin in Project Settings. Once enabled, you will see a new pin appearing in existing Object nodes.

<img width="464" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/949e7969-f70a-4de6-a0ba-4d7839d1c54d.png">
<img width="103" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/42974f3b-668e-4c43-8728-818c6b8413ff.png">

## Usage
Grooms can be added to any Skeletal Mesh Component tagged by Mutable (see [Node Mesh Component](Node-Mesh-Component-(v5.5))). Groom Components will be dynamically created as children of tagged Skeletal Mesh Component.

1. Create a new Groom Constant node and specify, with the _Component Name_, which component do you want it to bound.
2. In the Node Properties panel, specify the Groom and Binding assets. The Binding asset must have, as Target Skeletal Mesh, the same Skeletal Mesh as the one in the bound Skeletal Mesh Component. Other properties will be automatically copied to the dynamically created Groom Component.
3. Connect the newly created node to an Object node. Notice that Groom Constant nodes can be conditionally activated using Group nodes.

<img width="889" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/fede9cd6-e027-487f-b14c-5ce5573a5f6a.png">
<img width="395" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/bb9b151e-fde2-4cba-9c54-28b23fb90a32.png">
<img width="477" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/65ff561d-ec97-4697-b29c-b38138c90c01.png">


