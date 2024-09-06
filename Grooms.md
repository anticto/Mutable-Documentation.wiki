⚠️**EXPERIMENTAL**⚠️

# Overview
This feature is currently experimental, so expect limitations, bugs and future API breakage.

## Current Limitations
* Modifiers nodes can not be applied to Mesh Sections where grooms are bound to.
* Mutable generated Skeletal Mesh must have the same number of LODs as the Source Skeletal Mesh in the Binding Asset.

## Requirements
To use grooms with Mutable you need to enable _Grooms Extensions For Mutable_ plugin in Project Settings. Once enabled, you will see a new pin appearing in existing Object nodes.

<img width="466" alt="image" src="https://github.com/user-attachments/assets/0ff3f933-930c-46bd-99eb-ef85202a4be5">
<img width="103" alt="image" src="https://github.com/user-attachments/assets/42974f3b-668e-4c43-8728-818c6b8413ff">

## Usage
Grooms can be added to any Skeletal Mesh Component tagged by Mutable (see [Node Mesh Component](Node-Mesh-Component)). 

1. Create a new Groom Constant node and specify, with the _Component Name_, which component do it you want to attach.
2. In the Node Properties panel, specify the Groom and Binding assets. The Binding asset must have the same Target Skeletal Mesh as the Skeletal Mesh Component which will bind to. Other properties will be automatically copied to the Groom Component on creation.
3. Connect the newly created node to an Object node. Notice that Groom Constant nodes can be conditionally activated using Object nodes.

<img width="890" alt="image" src="https://github.com/user-attachments/assets/b61dda94-24c6-496a-a3e9-c14c5162a440">
<img width="395" alt="image" src="https://github.com/user-attachments/assets/bb9b151e-fde2-4cba-9c54-28b23fb90a32">
<img width="477" alt="image" src="https://github.com/user-attachments/assets/65ff561d-ec97-4697-b29c-b38138c90c01">


