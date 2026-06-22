> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Multiple-UV-Channels).

---

Mutable supports using multiple UV channels in Mesh Sections, each with its [layout strategy](texture-layouts-(v5.5)). This means texture parameters can have different customization options per UV channel.

# How to use them?

To use multiple UV channels inside Mutable, the material graph and the Customizable Object graph must follow some rules.

Textures must be declared as texture parameters inside the material graph to be accessible. Texture parameters should have a valid UV channel, which can be set in the material graph and the Mesh Section node. Some nodes need to be set up accordingly.

<img width="140" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/be1e7044-69e3-440b-aceb-07c1d93813ac.png">
<img width="400" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8d86a4e5-af37-45ee-9ef0-ca6bd5dc25fa.png">

Below, you will find the list of the nodes that can interact with different or multiple UV channels and an overview of how they do it.

## Mesh Section node

In the Node Properties tab of this node, we can decide which texture parameters are exposed to it and how the layout will affect the texture.

[Mesh Section node reference page](Node-Mesh-Section-(v5.5))

## Skeletal Mesh node

The behavior of each UV channel can be defined per mesh section in the Layout Editor category inside the Node Properties tab.

[Skeletal Mesh node reference page](Node-Skeletal-Mesh-(v5.5))

## Table node

The behavior of each UV channel can be defined per mesh section in the Layout Editor category inside the Node Properties tab.

[Table node reference page](Node-Table-(v5.5))

## Edit Mesh Section Modifier node

It is possible to edit texture parameters from a Mesh Section with an Edit Mesh Section modifier node in any Object. This node lets you select which textures are edited and specify which part of the texture is affected by using UV layout blocks.

Edit Mesh section nodes can only edit textures from a single UV channel. To edit all textures from Mesh Sections with multiple UV channels, an edit 
node will be required for each of the channels to modify.

[Edit Mesh Section node reference page](Node-Edit-Mesh-Section-(v5.5))

## Remove Mesh Blocks modifier node

The "UV Layout" property in the node properties can be used to select the UV channel to remove blocks from. The mesh fragment within the layout blocks will be removed from all textures and UV channels.

[Remove Mesh Blocks node reference page](Node-Remove-Mesh-Blocks-(v5.5)).

## Texture Project node

The UV channel to project to can be specified in the node’s properties tab with the option “Layout”.

[Texture Project node reference page](Node-Texture-Project-(v5.5)).

## Group Projector Parameter node

The UV channel to project to can be specified in the node’s properties tab with the option “UVLayout”.

[Group Projector Parameter node reference page](Node-Group-Projector-Parameter-(v5.5)).