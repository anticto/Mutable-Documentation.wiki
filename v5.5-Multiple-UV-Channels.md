> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](v5.8-Multiple-UV-Channels).

---

Mutable supports using multiple UV channels in Mesh Sections, each with its [layout strategy](v5.5-texture-layouts). This means texture parameters can have different customization options per UV channel.

# How to use them?

To use multiple UV channels inside Mutable, the material graph and the Customizable Object graph must follow some rules.

Textures must be declared as texture parameters inside the material graph to be accessible. Texture parameters should have a valid UV channel, which can be set in the material graph and the Mesh Section node. Some nodes need to be set up accordingly.

<img width="140" alt="image" src="https://github.com/user-attachments/assets/be1e7044-69e3-440b-aceb-07c1d93813ac">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8d86a4e5-af37-45ee-9ef0-ca6bd5dc25fa">

Below, you will find the list of the nodes that can interact with different or multiple UV channels and an overview of how they do it.

## Mesh Section node

In the Node Properties tab of this node, we can decide which texture parameters are exposed to it and how the layout will affect the texture.

[Mesh Section node reference page](v5.5-Node-Mesh-Section)

## Skeletal Mesh node

The behavior of each UV channel can be defined per mesh section in the Layout Editor category inside the Node Properties tab.

[Skeletal Mesh node reference page](v5.5-Node-Skeletal-Mesh)

## Table node

The behavior of each UV channel can be defined per mesh section in the Layout Editor category inside the Node Properties tab.

[Table node reference page](v5.5-Node-Table)

## Edit Mesh Section Modifier node

It is possible to edit texture parameters from a Mesh Section with an Edit Mesh Section modifier node in any Object. This node lets you select which textures are edited and specify which part of the texture is affected by using UV layout blocks.

Edit Mesh section nodes can only edit textures from a single UV channel. To edit all textures from Mesh Sections with multiple UV channels, an edit 
node will be required for each of the channels to modify.

[Edit Mesh Section node reference page](v5.5-Node-Edit-Mesh-Section)

## Remove Mesh Blocks modifier node

The "UV Layout" property in the node properties can be used to select the UV channel to remove blocks from. The mesh fragment within the layout blocks will be removed from all textures and UV channels.

[Remove Mesh Blocks node reference page](v5.5-Node-Remove-Mesh-Blocks).

## Texture Project node

The UV channel to project to can be specified in the node’s properties tab with the option “Layout”.

[Texture Project node reference page](v5.5-Node-Texture-Project).

## Group Projector Parameter node

The UV channel to project to can be specified in the node’s properties tab with the option “UVLayout”.

[Group Projector Parameter node reference page](v5.5-Node-Group-Projector-Parameter).