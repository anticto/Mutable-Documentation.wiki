Mutable allows to use multiple UV channels in the Mesh Sections and Materials of the Customizable Objects. This way, the texture parameters used in several UV channels can be used inside Mutable to create customizations.

# How to use them?

In order to use multiple UV channels inside Mutable, we must configure the material graph and all the nodes related to the textures that affect the used UV channels.

These textures must be declared as texture parameters inside the material graph, so they are exposed in the Mutable graph. Also, these textures must have a TexCoord node in the material graph to indicate which UV layout we are going to use.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ee0defeb-05ca-4ccd-9cd6-ee43e23f19a9)

The following is a list of the nodes that are involved in the use of multiple UV channels in a Customizable Object and the way they must be set.

## Mesh Section node

In the Node Properties tab of this node, we can decide which texture parameters are exposed to the node. The selected ones will appear in the "Textures" array inside "Customizable Object".

Each texture parameter must have assigned the proper channel in the "UVLayout" parameter.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a5abd017-96e9-4603-902a-645c0da02211)

## Skeletal Mesh node

The Skeletal Mesh node will show, with yellow connections, all the UV channels from each section and LOD of the mesh. Mesh Layout nodes will be connected to these yellow connections of the Skeletal Mesh.

## Mesh Layout node

As explained in the [reference page of the Mesh Layout node](Node-Mesh-Layout) and in the [Texture Layouts page](Texture-Layouts), this node allows to organize the UV islands of a mesh in blocks and define a size in relation to other Child Object layouts.

In case of needing Mesh Layouts for an UV channel, all the previous UV channels must have their own Mesh Layout node assigned.

**Example**: If a Skeletal Mesh with 4 UV channels is used (0, 1, 2 and 3) and a Mesh Layout for the channel 3 is needed, the channels 0, 1 and 2 will also need a Mesh Layout each one. If, in this Skeletal Mesh, only channel 1 needs a Mesh Layout node, channel 0 must have its own as well and Mesh Layouts in channels 2 and 3 would be optional.

## Edit Mesh Section Modifier node

It is possible to edit texture parameters from a Customizable Object with an Edit Mesh Section modifier node in any Object. This node lets you select which textures are edited, and specify what part of the texture is affected, by using UV layout blocks.

In the Node Properties tab of this node, there is a parameter called "Layout" with a drop-down menu. In this menu the UV channel can be selected. Once selected, the layout and the blocks from the Mesh Layout node will appear.

The selected Layout must match the channel of the texture to be edited in the node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/131d0ff2-12bc-443f-9a97-07ca0cf35376)

In order to modify textures that use different UV channels, multiple Edit Mesh section nodes need to be added: one for each channel.

## Remove Mesh Blocks modifier node

It is also possible to decide from which UV Layout we want to use to define the blocks to remove. Of course the mesh fragment that is removed will disappear from all textures.

[Remove Mesh Blocks node reference page](Remove-Mesh-Blocks).

## Texture Project node

In the Node Properties tab of this node there is a menu called "Layout" that allows the selection of an specific UV Layout. The selected layout will be the one where the projection will happen.

[Texture Project node reference page](Node-Texture-Project).

## Group Projector Parameter node

In the Node Properties tab of this node there is a menu called "Layout" that allows the selection of an specific UV Layout. The selected layout will be the one where the projection will happen.

[Group Projector Parameter node reference page](Node-Group-Projector-Parameter).