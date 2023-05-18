(WARNING) The content discussed in this page is directly related to the **[[mutable/unreal-engine-4/user-documentation/nodes/mesh-layout/|Mesh Layout]]** node. More information about the node can be found in its [[ mutable/unreal-engine-4/user-documentation/nodes/mesh-layout/ | Node Reference page ]].

As told in the [[ mutable/unreal-engine-4/user-documentation/basic-concepts/#texture-layouts | Basic Concepts page ]], in Mutable, UV layouts of every mesh can be separated and organized into blocks to achieve some rendering, optimization and organization benefits. This page explains three examples of usage with the **Mesh Layout** node.

(NOTE) The resulting Customizable Object of this example can be found in the [[ mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/TextureLayout// named "TextureLayout_Object"

# Texture and Material merge

Mutable allows different meshes' textures to be merged if they share material. This example shows a simple Customizable Object with a Child Object that adds a mesh and its texture to a base one. The example consists of a yellow and black pillar which can be extended with small pink pillars on the side.

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1c6bd4c3-8449-4550-93ad-7f77f6e7d558)

> The base object has its UVs ready to be organized in two blocks

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f14d2d5c-8cb2-44c2-81b0-2f4c6e67b178)

> This accessory's UVs will form only one block

All these skeletal meshes share the same material with only a texture parameter that is the color texture map (shown in the middle of the previous images).

## Object Structure

The node graph of this example consist of a Base Object with a Child Object. The Child Object uses Extend Material to add a mesh with its texture to the parent.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/22814442-ad57-4638-be03-f2a54d5c0df2)

> This is how the Node Graph looks like.

## The Mesh Layout blocks

The [[ mutable/unreal-engine-4/user-documentation/nodes/mesh-layout/ | Mesh Layout ]] node must be connected to the left connections in a Skeletal Mesh node, in the material that is going to be separated or set in blocks.

In its properties tab, the node allows to set a grid resolution in which to create the blocks. The resolution of the base mesh's Mesh Layout will establish the resolution of all the child meshes of the same Customizable Object hierarchy.

In this example, the base mesh has a resolution of 2x2 and is organized in two blocks. These two blocks were strategically set as the mesh inside one of them will be entirely removed in a future customization.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/40e95bd4-9b31-46a0-ba7b-8d4a4c2cda09)

> In this case, the original texture set in this mesh is 256x256 and the block resolution is 2x2. This means that any block unit of a child mesh will be 128x128.

The following image shows the resulting UV layout if no Child Object is active.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5f606912-3d02-46b1-8fe7-61f75b5869f9)

> Resulting UV layouts of each material can be displayed by clicking on the "UV" button in the Preview Instance Viewport tab in Mutable editor.

## Texture Merge

The Child Object only extends the material of its parent. This means that its mesh is added to the base mesh and its texture is added to the base texture. The block resolution of this child's Mesh Layout is set to 1x1. This 1x1 block will be added to the base blocks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c299570e-ac7d-4337-b99e-e8a9055e2598)

> In this case, the original texture of this child mesh is 256x256, but as it is set in a 1x1 block, it will be resized to 128x128 when merged with the base object texture. If the texture was already 128x128 no resizing would be applied.

(IMPORTANT) Texture size and block resolution must be planned when creating asset's UV layouts in order to have the most optimized and desired quality and appearence.

The following image shows the resulting UV layout with this Child Object active.


![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ea3a5f9b-f9cb-4195-9331-01ae7eb69ad5)


> The 1x1 block has been added to the empty spot.

(WARNING) When the number and size of blocks increases (as in the "Bandit_forRPG" character example) Mutable handles the distribution of the resulting merged blocks.

## Resulting Textures

The following images show the resulting textures.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9254446a-ea85-4ce1-b012-aecb53a98e13)

> When there is only the base mesh

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81891a97-1241-4e76-8fec-acba2861b1a7)

> When the child mesh is active

# Use blocks for mesh removal

Mutable allows mesh removal by selecting blocks in their UV layout. This can be achieved with the [[ mutable/unreal-engine-4/user-documentation/nodes/remove-mesh-blocks/ | Remove Mesh Blocks ]] node.

In this extension of the previous example, a bigger and blue base is added to the yellow pillar. A part of the yellow pillar mesh will be overlapped by the new blue base, so this part will be removed.

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/745ed346-bf96-4cb9-a87f-d34e25e6cb65)

> This other accessory's UVs will consist on only one 2x1 block that will replace a block from its parent.

## Object Structure

A second Child Object has been added to the example. This child has the same structure as the previous one but with the addition of 

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d3bf4429-29a7-4796-802d-718d5fbc4e33)

> This is how the Node Graph looks like.

## How it works

In this case, the child mesh has a Mesh Layout with a resolution of 2x2 and only a 1x2 block.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6fe2a301-bb3c-4c94-84cf-a6da87e3751d)

> One of the two blocks of this child will be placed in the empty space of the base layout and the other will replace the removed mesh of the base mesh.

In addition to the Mesh Layout node, this Child Object has a Remove Mesh Blocks node that refers to the Base Object material. When this is set in the Node Properties tab, the blocks of the base mesh are displayed and they can be selected. The Remove Mesh Blocks node will remove any mesh that is inside a selected block.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1976b65b-4968-47cd-984d-8779aa111481)

> In this case, the top-right 1x1 block is selected. This block contains the black base part of the yellow pillar. This part will be removed.

When the Customizable Object is compiled and the blue base Child Object is active, the black base is removed and the blocks of the new blue base are merged to the resulting UV layout.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e6b0d722-70eb-4bd6-bbdd-561339d18f4c)

## Resulting textures

The following image shows the resulting texture when the second Child Object is applied.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/637a7ae9-84b9-450a-8350-354858e941be)

# Use blocks as masks

Several nodes in Mutable allow to select some parts of the mesh by selecting the needed blocks.

[[ mutable/unreal-engine-4/user-documentation/nodes/edit-material/ | Edit Material ]] node and [[ mutable/unreal-engine-4/user-documentation/nodes/texture-project/ | Texture Project ]] node allows the selection of the parent's material blocks. The selected blocks will be affected by the operation, Unselected blocks won't.

# Example with a complex block structure

The following images show the block structure of the Customizable Object example character "Bandit_forRPG".

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/728bbb02-258c-4513-960e-3a7ad0076892)

> Mesh Layout node properties showing the block structure of the character.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ad857e65-d7a9-49d5-85f2-1afe3bc51259)

> Parameters of the instance set to default

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8a4f11c2-9fe8-4494-8419-d7f4496ef22d)

> Instance example with its resulting color texture

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b0ddf04c-37ad-495d-8a9c-34b6d6d7c632)

> Another instance example with its resulting texture