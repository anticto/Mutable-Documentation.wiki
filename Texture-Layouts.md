Mutable can manage the UV layouts of every mesh, organizing them into blocks for rendering, optimization, and organization benefits. This page walks through a few examples, then documents the layout properties.

# Texture and Mesh Section merge

Mutable can merge the textures of different meshes that share a material. This example uses a yellow-and-black pillar (the Base Object) that can be extended with small pink pillars on the side (a Child Object).

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1c6bd4c3-8449-4550-93ad-7f77f6e7d558)

> The base object has its UVs ready to be organized in two blocks

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f14d2d5c-8cb2-44c2-81b0-2f4c6e67b178)

> This accessory's UVs will form only one block

All these skeletal meshes share the same material, whose only texture parameter is the color map (shown in the middle of the previous images).

## Object Structure

The graph is a Base Object with a Child Object that uses an Extend Mesh Section modifier to add a mesh fragment and its texture to the base mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/22814442-ad57-4638-be03-f2a54d5c0df2)


## The UV layout settings

In the [Skeletal Mesh Node](Node-Skeletal-Mesh) properties you set the grid resolution for the blocks. The base mesh's Mesh Layout resolution establishes the resolution for all child meshes in the same Customizable Object hierarchy.

Here the base mesh uses a 2x2 resolution organized into two blocks — set this way because the mesh inside one of them will be entirely removed in a later customization.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/40e95bd4-9b31-46a0-ba7b-8d4a4c2cda09)

> In this case, the original texture set in this mesh is 256x256 and the block resolution is 2x2. This means that any block unit of a child mesh will be 128x128.

Resulting UV layout with no Child Object active:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5f606912-3d02-46b1-8fe7-61f75b5869f9)

> Resulting UV layouts of each mesh section can be displayed by clicking on the "UV" button in the Preview Instance Viewport tab in Mutable editor.

## Texture Merge

The Extend Mesh modifier adds its mesh and textures to the mesh sections it targets (selected by tags — see [Tags and Modifiers](Modifiers)). This child's Mesh Layout uses a 1x1 block, which is added to the base blocks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c299570e-ac7d-4337-b99e-e8a9055e2598)

> In this case, the original texture of this child mesh is 256x256, but as it is set in a 1x1 block, it will be resized to 128x128 when merged with the modified object texture. If the texture was already 128x128 no resizing would be applied.

> [!IMPORTANT]
> Texture size and block resolution must be planned when creating your assets' UV layouts, to achieve the desired quality and appearance with optimal use of space.

Resulting UV layout with the Child Object active:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ea3a5f9b-f9cb-4195-9331-01ae7eb69ad5)

> The 1x1 block has been added to the empty spot.

## Resulting Textures

The resulting textures:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9254446a-ea85-4ce1-b012-aecb53a98e13)

> When there is only the base mesh

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81891a97-1241-4e76-8fec-acba2861b1a7)

> When the child mesh is active

# Use blocks for mesh removal

Mutable can remove mesh by selecting blocks in its UV layout, using the [Remove Mesh Blocks](Node-Remove-Mesh-Blocks) modifier node.

Extending the previous example, a larger blue base is added to the yellow pillar. The part of the pillar overlapped by the blue base is removed.

## Assets

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/745ed346-bf96-4cb9-a87f-d34e25e6cb65)

> This other accessory's UVs will consist of only one 2x1 block that will replace a block from its parent.

## Object Structure

A second Child Object has been added to the example. This child has the same structure as the previous one, but adds a Remove Mesh Blocks modifier node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d3bf4429-29a7-4796-802d-718d5fbc4e33)


## How it works

In this case, the child mesh has a UV layout grid with a resolution of 2x2 with only a 1x2 block.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6fe2a301-bb3c-4c94-84cf-a6da87e3751d)

> One of the two blocks of this child will be placed in the empty space of the base layout and the other will replace the removed mesh of the base mesh.

This Child Object also has a Remove Mesh Blocks modifier targeting the Base Object's mesh section. With the right tags set, the modified mesh's UV layout is shown and blocks can be added; the node removes any mesh inside those blocks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1976b65b-4968-47cd-984d-8779aa111481)

> In this case, the top-right 1x1 block is selected. This block contains the black base part of the yellow pillar. This part will be removed.

When compiled with the blue base active, the black base is removed and the blue base's blocks are merged into the resulting layout.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e6b0d722-70eb-4bd6-bbdd-561339d18f4c)

## Resulting textures

Resulting texture with the second Child Object applied:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/637a7ae9-84b9-450a-8350-354858e941be)

# Example with a complex block structure

Block structure of the example character "Bandit_forRPG":

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/728bbb02-258c-4513-960e-3a7ad0076892)

> Mesh Layout node properties showing the block structure of the character.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ad857e65-d7a9-49d5-85f2-1afe3bc51259)

> Parameters of the instance set to default

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8a4f11c2-9fe8-4494-8419-d7f4496ef22d)

> Instance example with its resulting color texture

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b0ddf04c-37ad-495d-8a9c-34b6d6d7c632)

> Another instance example with its resulting texture

# UV Layout Properties

Several nodes manage texture UV layouts, and some use UV layout blocks to control their operation, like the [Remove Mesh Blocks](Node-Remove-Mesh-Blocks) modifier node.

A Mesh Section may have several UV channels (usually for texturing), and you can specify how each is managed:

* Try to **optimize the layout automatically**. This is the default.
* **Manually optimize** the texture layout blocks. The user will define the texture blocks in the properties of each relevant node.
* **Don't manage the layout** and leave the mesh data unmodified. This is necessary if the channel is used for special purposes in the material, or if none of the textures sampled with these UVs is managed by Mutable (Pass-through textures).

## Layout Properties

These properties appear in the [Skeletal Mesh](Node-Skeletal-Mesh) and [Table](Node-Table) nodes, for each layout of each mesh section.

<img width="635" alt="image" src="https://github.com/user-attachments/assets/33adb23d-2d86-49a7-9f8c-2f2bbfb43810">

* **Mesh Section:** selects which mesh section to edit (by LOD and material name). In the Table node you also pick among the meshes in different columns; rows all share the same layout properties.

* **UV Channel:** selects which of the section's UV channels you are editing.

* **Layout Strategy:** the main layout setting:
  * **Overlay:** leaves the UV coordinates untouched, so merged sections overlap. Useful when assets are pre-planned to avoid layout conflicts (e.g. reserving space for each swappable part). Mutable performs no layout optimization and doesn't modify the textures on this channel.
  * **Resizable:** packs the blocks and extends the textures as needed when blocks don't fit. Useful when the layout's contents vary a lot; final textures may be larger or smaller than the source.
  * **Fixed:** like Resizable, but only up to **Max Grid Size** (see below); beyond that, blocks are shrunk to fit. Useful to enforce a texture budget when assets aren't planned for it.

With **Resizable** or **Fixed**, the layout is split into blocks — created manually in the **Layout** block editor, automatically, or a mix. Two restrictions apply:

* Every vertex must belong to a block, or it ends up in a random one.
* In UV space, a face cannot cross block boundaries, or it would be stretched across the texture.

## Automatic blocks

With **Resizable** or **Fixed**, any geometry not assigned to a manual block is split automatically, creating new blocks alongside the manual ones.

* **Automatic Blocks Strategy:** how new blocks are created.
  * **Rectangles:** creates grid-aligned rectangular blocks, splitting as much as possible without triangles crossing grid boundaries. Tune with the **Grid Size** property.
  * **UV Islands:** bounds each UV triangle island with a grid-aligned rectangle and generates a texture mask per island (since they may overlap). More CPU-expensive.

* **Automatic Merge Blocks Strategy:** (only with **UV Islands**) controls how generated blocks are merged:
  * **Merge child blocks:** a UV island fully inside another's bounding rectangle is merged into it.
  * **Don't merge:** no merging.

* **Consolidate Blocks:** a layout-editor button that converts the previewed automatic blocks into manual ones, so their properties can be edited.

## Layout Blocks Editor

The Layout Blocks editor shows a mesh section's UV channel, with tools to create blocks manually and preview the automatic ones.

* Manual blocks appear in yellow, with a knob to resize them.
* Selected manual blocks turn blue and offer extra properties via right-click (see Advanced properties below).
* Automatic blocks appear in grey and can't be edited; any texture mask shows in red over the masked faces.

Add and remove blocks from the toolbar. Select them by right-clicking, or right-drag for a rectangle selection. Zoom with the mouse wheel and pan with the middle button. The right-click menu can reset the view to the 0,0–1,1 UV space, or delete/duplicate the selected blocks.

<img width="616" alt="image" src="https://github.com/user-attachments/assets/aac72e5c-1aeb-482c-b7ab-91601178260f">

## Advanced properties

### LOD Warning control

Automatically generated LODs can move UVs, pushing a vertex outside a block that was correct at LOD 0. Mutable moves it back automatically but warns by default. These warnings can be suppressed with:

* **Ignore Unassigned Vertices Warning:** ignore this warning when compiling.
* **First LOD to ignore:** ignore warnings from this LOD onward (only when the option above is enabled).

### Block Shrink Priorities

With the **Fixed** strategy, blocks may need shrinking to fit. You can set per-block priorities (manual blocks only, via their right-click menu); lower-priority blocks shrink first.

### Block Masks

Some layout operations let you define a block's faces with a texture mask, set via the **Block Mask** option in a selected block's right-click menu.