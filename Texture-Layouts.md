As introduced in the [Basic Concepts page](Basic-Concepts#texture-layouts), UV layouts of every mesh can be managed by Mutable to optimize its use. They can be separated and organized into blocks to achieve some rendering, optimization and organization benefits. This page explains three examples of what it can do.

# Texture and Mesh Section merge

Mutable allows the textures of different meshes to be merged if they share material. This example shows a simple Customizable Object with a Child Object that adds a mesh and its texture to a base one. The example consists of a yellow and black pillar which can be extended with small pink pillars on the side.

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1c6bd4c3-8449-4550-93ad-7f77f6e7d558)

> The base object has its UVs ready to be organized in two blocks

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f14d2d5c-8cb2-44c2-81b0-2f4c6e67b178)

> This accessory's UVs will form only one block

All these skeletal meshes share the same material with only a texture parameter that is the color texture map (shown in the middle of the previous images).

## Object Structure

The node graph of this example consist of a Base Object with a Child Object. The Child Object uses an Extend Mesh Section modifier to add a mesh fragment with its texture to the base mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/22814442-ad57-4638-be03-f2a54d5c0df2)


## The UV layout settings

In the properties tab of the the [Skeletal Mesh Node](Node-Skeletal-Mesh), it allows to set a grid resolution in which to create the blocks. The resolution of the base mesh's Mesh Layout will establish the resolution of all the child meshes of the same Customizable Object hierarchy.

In this example, the base mesh has a resolution of 2x2 and is organized in two blocks. These two blocks were strategically set as the mesh inside one of them will be entirely removed in a future customization.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/40e95bd4-9b31-46a0-ba7b-8d4a4c2cda09)

> In this case, the original texture set in this mesh is 256x256 and the block resolution is 2x2. This means that any block unit of a child mesh will be 128x128.

The following image shows the resulting UV layout if no Child Object is active.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5f606912-3d02-46b1-8fe7-61f75b5869f9)

> Resulting UV layouts of each mesh section can be displayed by clicking on the "UV" button in the Preview Instance Viewport tab in Mutable editor.

## Texture Merge

The Extend Mesh modifier extends the mesh sections it is applied to, based on its tags (see [Tags and Modifiers](Modifiers)). This means that its mesh is added to the modified mesh section and its textures are added to the modified section's textures. The block resolution of this child's Mesh Layout is set to 1x1. This 1x1 block will be added to the base blocks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c299570e-ac7d-4337-b99e-e8a9055e2598)

> In this case, the original texture of this child mesh is 256x256, but as it is set in a 1x1 block, it will be resized to 128x128 when merged with the modified object texture. If the texture was already 128x128 no resizing would be applied.

(IMPORTANT) Texture size and block resolution must be planned when creating asset's UV layouts in order to have the most optimized and desired quality and appearance.

The following image shows the resulting UV layout with this Child Object active.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ea3a5f9b-f9cb-4195-9331-01ae7eb69ad5)

> The 1x1 block has been added to the empty spot.

## Resulting Textures

The following images show the resulting textures.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9254446a-ea85-4ce1-b012-aecb53a98e13)

> When there is only the base mesh

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81891a97-1241-4e76-8fec-acba2861b1a7)

> When the child mesh is active

# Use blocks for mesh removal

Mutable allows mesh removal by selecting blocks in their UV layout. This can be achieved with the [Remove Mesh Blocks](Node-Remove-Mesh-Blocks) modifier node.

In this extension of the previous example, a bigger and blue base is added to the yellow pillar. A part of the yellow pillar mesh will be overlapped by the new blue base, so this part will be removed.

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/745ed346-bf96-4cb9-a87f-d34e25e6cb65)

> This other accessory's UVs will consist on only one 2x1 block that will replace a block from its parent.

## Object Structure

A second Child Object has been added to the example. This child has the same structure as the previous one but with the addition of 

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d3bf4429-29a7-4796-802d-718d5fbc4e33)


## How it works

In this case, the child mesh has a UV layout grid with a resolution of 2x2 with only a 1x2 block.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6fe2a301-bb3c-4c94-84cf-a6da87e3751d)

> One of the two blocks of this child will be placed in the empty space of the base layout and the other will replace the removed mesh of the base mesh.

In addition to the Mesh Layout node, this Child Object has a Remove Mesh Blocks modifier node that affects the Base Object mesh section. When the right tags are set in the Node Properties tab, the UV layout of the modified mesh is displayed and UV layout blocks can be added. The Remove Mesh Blocks node will remove any mesh that is inside any of these blocks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1976b65b-4968-47cd-984d-8779aa111481)

> In this case, the top-right 1x1 block is selected. This block contains the black base part of the yellow pillar. This part will be removed.

When the Customizable Object is compiled and the blue base Child Object is active, the black base is removed and the blocks of the new blue base are merged to the resulting UV layout.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e6b0d722-70eb-4bd6-bbdd-561339d18f4c)

## Resulting textures

The following image shows the resulting texture when the second Child Object is applied.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/637a7ae9-84b9-450a-8350-354858e941be)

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

# UV Layout Properties

Several nodes in the Mutable graph handle the management of texture UV layouts. Additionally, some nodes can also use UV layout blocks to control their operation, like the [Remove Mesh Blocks](Node-Remove-Mesh-Blocks) modifier node.

Each Mesh Section may have several UV channels used in the materials, usually for texturing. In Mutable you can specify how each of these should be managed.

* Try to **optimize the layout automatically**. This is the default.
* **Manually optimize** the texture layout blocks. The user will define the texture blocks in the properties of each relevant node.
* **Don't manage the layout** and leave the mesh data unmodified. This is necessary if the channel is used for special purposes in the material, or if none of the textures sampled with these UVs is managed by Mutable (Pass-through textures).

## Layout Properties

These properties appear in the [Skeletal Mesh Node](Node-Skeletal-Mesh) and the [Table Node](Node-Table) for each available layout in each mesh section represented by the nodes.

<img width="635" alt="image" src="https://github.com/user-attachments/assets/33adb23d-2d86-49a7-9f8c-2f2bbfb43810">

* **Mesh Section** is used to select which of the mesh sections in the node mesh you want to set the properties for. The Mesh section includes the LOD, and the Mesh Section's material name. Additionally, in the Table node it is necessary to select between there may be several meshes in different columns of the table. Meshes in different rows will all have the same texture layout properties.

* **UV Channel** each mesh section may have several UV channels, and with this property you can select which one you are editing.

* **Layout Strategy** is the main layout setting:
  * **Overlay** will leave the UV coordinates untouched. When merging mesh sections they will overlap. This is useful if you have planned your assets so that they don't have texture layout conflicts, for instance reserving space for each mesh part that can be swapped. Mutable will not do any texture layout optimization and will not modify the textures that use this channel.
  * **Resizable** will pack the layout blocks and extend the textures as much as necessary when blocks don't fit in the texture space. This is useful when the contents of the textures using this layout can change a lot. The final textures may be larger or smaller than the source assets.
  * **Fixed** will also pack the layout blocks and extend the textures but only up to a grid size specified in **Max Grid Size** (see below). From there on, the texture blocks will be shrunk so that all of them can be packaged. This is useful to ensure a texture budget is not exceeded when assets have not been planned for it.

When using **Resizable** or **Fixed** as a strategy, the layout (and so its textures) will be split in blocks. This can be done manually, by creating the blocks in the **Layout** block editor, automatically following various strategies, or a mix of the two (define some manual blocks and the rest will be split automatically). There are two restrictions:

* All vertices must be assigned to a block. Otherwise, Mutable wouldn't know what to do with them and would end in random blocks.
* In UV texture space, faces cannot cross the limits of a block. Otherwise some vertices of a face would move to different places stretching the face across the texture.

## Automatic blocks

When using **Resizable** or **Fixed** as a strategy, if not all the geometry is assigned to a block manually, the automatic block splitting will be used. This feature will create new blocks in addition to the ones created manually (if any). 

* **Automatic Blocks Strategy** This is the strategy used to create new blocks.
  * **Rectangles** : Create blocks using rectangles following the grid resolution. It will split the blocks as much as possible while triangles don't cross the grid boundaries. The result can be adjusting by adjusting the **Grid Size** property.
  * **UV Islands** : Create blocks by analyzing the mesh topology and bounding triangle islands in UV space with rectangles following the grid. In addition it will generate texture masks for each island, since they may overlap in the grid. This strategy is more expensive on the CPU side. 

* **Automatic Merge Blocks Strategy** This is relevant only if **UV Islands** is selected in the previous property. It controls how the initially generated blocks are merged into bigger blocks:
  * **Merge child blocks** This option will make sure that if a UV island falls entirely inside the bounding rectangle of another one, it will be merged and will not have its own block.
  * **Don't merge** No merging will happen once blocks are generated.

* **Consolidate Blocks** This button in the layout editor can be used to turn the automatically generated blocks from the preview into manual blocks so further editing of their properties is possible.

## Layout Blocks Editor

The Layout Blocks editor widget shows a mesh section UV channel and has the tools necessary to create blocks manually and see previews of the automatically created blocks.

* Manually created blocks will appear in yellow, and will contain a know to resize them. 
* The currently selected manually created blocks are shown in blue. They also have a context menu with additional properties when right-clicked. See the Advanced Properties section below for more information.
* Automatically created blocks will appear in grey, and cannot be edited. If they contain a texture mask, it will be shown in red over the masked UV faces.

Blocks can be added and removed with the buttons in the toolbar. They can be selected by right clicking or dragging with the right button to do a rectangle selection.

The view can be zoomed with the mouse wheel, and panned by pressing the middle mouse button. A context menu that appears with right click contains an option to reset the view to the standard unit space 0,0 to 1,1 of the UV layout.

The context button on the selected blocks has options to delete or duplicate them.

<img width="616" alt="image" src="https://github.com/user-attachments/assets/aac72e5c-1aeb-482c-b7ab-91601178260f">

## Advanced properties

### LOD Warning control

When using automatically generated LODs, some algorithms may move the UVs and may place some vertices outside a block from LOD 0 that was correct. For those cases Mutable can automatically move that vertex back into the block, but by default it will generate a warning. This warnings can be supressed with the following options:

* **Ignore Unassigned Vertices Warning** : Ignore this error when compiling the asset.
* **First LOD to ignore** : Ignore compilation warnings from the specified LOD on. Only relevant if the previous check is toggled. 

### Block Shrink Priorities

When using the **Fixed** packing strategy, some texture blocks may need to be shrunk to fit into the texture space. It is possible to specify which blocks to shrink first by setting blocks priorities. This can be done only for manually created blocks in the context menu that appears when they are selected and then right-clicked. The blocks with lower priority will be shrunk first.

### Block Masks

For some layout operations it is interesting to specify the faces that should belong to a block by using a texture mask. This texture mask can be specified with the **Block Mask** option of the context menu of the selected block.