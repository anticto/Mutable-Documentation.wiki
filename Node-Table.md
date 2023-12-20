<p align="center">
<img width = 450 src="https://github.com/anticto/Mutable-Documentation/assets/69459179/0b4cf2b1-5860-4917-9b34-56a6fb0626b3">
</p align="center">

## Function
Generates a pin for each column of the selected Data Table asset. Each row of the table represents a variation of the asset.

## Use Cases
Generate multiple variations of assets with a single node.

## Node Properties
<img align=left width = 450 src="https://github.com/anticto/Mutable-Documentation/assets/69459179/035a7ba1-d0c6-4c69-b35f-c826860427aa">

**Parameter Name:** Name of the parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Table:** Data Table asset that will be represented in the node.

**Parameter UI Metadata:** Metadata associated to this texture parameter.

**Column:** Mesh column to edit in the layout editor.

**Layout:** Layout of the mesh to edit in the layout editor.

**Animation Column:** Animation column that will be used for the mesh column selected previously.

**Animation Slot:** Integer column that will be used to select an Animation Slot from the Animation column selected previously.

**Add Block:** Creates a new block in the block editor.

**Remove Block:** Removes the block currently selected at the block editor.

**Generate Blocks:** Generate blocks automatically from the UVs.

**Grid Size:** Defines the grid partition. There's 1x1, 2x2, 4x4, 8x8, 16x16 and 32x32. A material node uses this to define the resolution of one square of grid. In a material extension node, this will define to what size are all the added texture parameters stretched to keep with the ancestor's material resolution-to-block ratio. [[Here is an example of how the grid size and the resolution interact]|Texture-Layouts]].

**Layout Strategy:** Select the texture layout packing strategy. The strategy can be "Resizable Layout" or "Fixed Layout".

**Block Editor:** Click and drag the yellow squares to move a block around. Click and drag the small purple dot at the lower right corner to change the size of that block. The UV layout that is overlayed in the block editor comes from the skeletal mesh that this layout node is connected to.

<br>

## Output Pins
This node will generate an output pin for each column of the Data Table asset selected on the node properties. The name of the pin will be the name of the column ("column name" + "information" for meshes).

### Supported variable types:
* Skeletal & Static Meshes as Soft Object Pointers. The node generates one pin for each material slot in the mesh for each LOD in which it is active.
* Material Instances as Soft Object Pointers.
* Textures as Soft Object Pointers.
* Anim Instances as Soft Class Pointers . The node won't generate a pin for this type of variable as it has to be managed from the node properties tab.
* Integers. The node won't generate a pin for this type of variable as it has to be managed from the node properties tab.
* Floats.
* Linear Colors.

> [[Tutorial|Use-Data-Tables-with-Table-Nodes]]
