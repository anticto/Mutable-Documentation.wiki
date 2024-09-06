<p align="left">
<img width="200" alt="image" src="https://github.com/user-attachments/assets/ef9f600a-c679-4b1a-9bdf-ce0ce76b18f1">
</p align="left">

## Function
Generates a pin for each column of the selected Data Table asset. Each row of the table represents a variation of the asset.

## Use Cases
Generate multiple variations of assets with a single node.

## Node Properties
<br>

<img align=left width = 550 src="https://github.com/user-attachments/assets/c4a73b54-09ee-4788-a8a4-ddc9e3d551d0">

#### Table Properties:

**Parameter Name:** Name of the parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Add None Option:** If this option is set to true, a "None" option will be added automatically to the Parameter's options. A "None" option could be considered as a new Table row with all the asset columns empty.

**Table Gathering Mode:** Source where the node gather the data.
* **Data Table**: The data will be gathered from a Data Table asset.
* **Struct + Asset Registry**: The user needs to provide a Struct asset. On compilation time, the asset registry will search all Data Tables that were created from this struct. Then, a Composite Data Table will be generated from all these Data Tables. The Table Node will use the data from this Composite Data Table to generate the Parameter Options.

**Filter Paths:** If **Struct + Asset Registry** is the method selected, the user can specify where the asset registry can search the references of the struct. If there is no path specified, the asset registry will look through all the assets of the engine.

**Default Row Name:** Determines the name of the row that will be used as the parameter's default value. If this value is not specified, the first row of the table will be selected as the default value. In case that a "None" option has been added automatically, it will be set as the first row of the table.

####Compilation Restrictions Category:
**Version Column:** If the CO has a **Version Bridge** asset specified, the user can decide which rows of a Data Table will be compiled in the CO's compilation. As this asset can be any type of asset, with this node property, the user can select which column of a Data Table will be used as the version of the rows.
**Disable Checked Rows:** Users can specify a bool column to determine if a row will be compiled or not. If this node option is set to true and there is a bool column in the Data Table, all rows with the bool value set to **True** will be discarded from the CO's compilation and will not appear as a Parameter Option.

####UI Category:
**Options UI Metadata Column:**
**Options Thumbnail Column:**
**Parameter UI Metadata:** Metadata associated to this texture parameter.
**Gather Tags:**

####Animation Properties Category:
**Mesh Column:**
**Animation Blueprint Column:** Animation column that will be used for the mesh column selected previously
**Animation Slot Column:** Integer column that will be used to select an Animation Slot from the Animation column selected previously.
**Animation Tags Column:**

####Layout Editor Category:
**Mesh Section:** Mesh Section to edit in the layout editor
**UV Channel:**
**Layout Editor:** 


**Column:** .

**Layout:** Layout of the mesh to edit in the layout editor.

**Animation Column:** .

**Animation Slot:** 

**Add Block:** Creates a new block in the block editor.

**Remove Block:** Removes the block currently selected at the block editor.

**Generate Blocks:** Generate blocks automatically from the UVs.

**Grid Size:** Defines the grid partition. There's 1x1, 2x2, 4x4, 8x8, 16x16 and 32x32. A material node uses this to define the resolution of one square of grid. In a material extension node, this will define to what size are all the added texture parameters stretched to keep with the ancestor's material resolution-to-block ratio. [[Here is an example of how the grid size and the resolution interact]|Texture-Layouts]].

**Layout Strategy:** Select the texture layout packing strategy. The strategy can be "Resizable Layout" or "Fixed Layout".

**Block Editor:** Click and drag the yellow squares to move a block around. Click and drag the small purple dot at the lower right corner to change the size of that block. The UV layout that is overlayed in the block editor comes from the skeletal mesh that this layout node is connected to.

</br>

---

## Output Pins
This node will generate an output pin for each column of the Data Table asset selected on the node properties. The name of the pin will be the name of the column ("column name" + "information" for meshes).

## Supported variable types:
<img align="right" height="600" alt="image" src="https://github.com/user-attachments/assets/389c0765-297d-4d70-ac99-7ad42f9dda29">

### Assets that Generate Pins:
* Soft Object References:
  * Meshes: **USkeletalMesh** and **UStaticMesh**.
  >The node will generate a pin for each LOD and for each material section
  * Textures: **UTexture**, **UTexture2D** and **UTexture2DArray**
  * Material: **UMaterialInstance**.
  * Animation: **UPoseAsset**
* Structures:
  * Colours: **FLinearColor**
* Numbers:
  * Scalars: **Float**

### Assets that do not Generate Pins:
* Soft Class References:
  * Animation: **UAnimInstance**
* Structures:
  * Tags: **FGameplayTagContainer**.
* Mutable: **FMutableParamUIMetadata**.
* Numbers:
  * Integers: **Int**
* Bool

<br>

## Table Node [["How to"|Use-Data-Tables-with-Table-Nodes]].
