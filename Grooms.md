⚠️**EXPERIMENTAL**⚠️

# Overview

Unreal Engine Grooms are not directly supported in Mutable yet. In some workflows where instances are baked in the editor it is possible to apply grooms, the same way they are applied to normal skeletal meshes, but there is no in-game support yet.

## Requirements
To use groom first you must to enable _Grooms Extensions For Mutable_ plugin in Project Settings. Keep in mind that this plugin is currently experimental, so expect bugs and future API breakage. Once enabled, you will see a new pin appearing in existing Object nodes.

<img width="466" alt="image" src="https://github.com/user-attachments/assets/0ff3f933-930c-46bd-99eb-ef85202a4be5">
<img width="103" alt="image" src="https://github.com/user-attachments/assets/42974f3b-668e-4c43-8728-818c6b8413ff">

## Current Limitations
* No real-time groom binding supported. This means that Modifiers nodes can be applied to meshes where grooms are bound.
* Mutable generated Skeletal Mesh must have the same number of LODs as the Source Skeletal Mesh in the Binding Asset.

## Usage

<img width="890" alt="image" src="https://github.com/user-attachments/assets/b61dda94-24c6-496a-a3e9-c14c5162a440">
<img width="395" alt="image" src="https://github.com/user-attachments/assets/bb9b151e-fde2-4cba-9c54-28b23fb90a32">
<img width="477" alt="image" src="https://github.com/user-attachments/assets/65ff561d-ec97-4697-b29c-b38138c90c01">


