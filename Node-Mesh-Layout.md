![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8d2e4dad-7287-4236-863c-b8f2462069f1)

***

## Function

Defines of how the material UV layout is cut into logical pieces. When destined to a [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/|Material Node]], it also defines the resolution per layout block of that material for any extension that is made to that material.

***

## Use Cases

Define that the resolution relationship between a material and any addition to that material, like when adding a hair to a character to make sure that the hair uses up as much texture space as the head alone does.
Allow Mutable to optimize texture space by reorganizing the final UV, like when removing a large chunk of torso mesh because the character now wears a jacket.

***

## Node Properties

**Add Block **(button)**:** Create a new block in the block editor.

**Remove Block **(button)**:** Remove the block currently selected at the block editor.

**(block size dropdown):** Defines the grid partition. There's 1x1, 2x2, 4x4, 8x8, 16x16 and 32x32. A [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/|material node]] uses this to define the resolution of one square of grid. In a [[/w/mutable/unreal-engine-4/user-documentation/nodes/extend-material/|material extension]], this will define to what size are all the added texture parameters stretched to keep with the ancestor's material resolution-to-block ratio. [[/w/mutable/unreal-engine-4/user-documentation/texture-layouts/| Here is an example of how the grid size and the resolution interact]].

**(block editor):** Click and drag the yellow squares to move a block around. Click and drag the small purple dot at the lower right corner to change the size of that block. The UV layout that is overlayed in the block editor comes from the skeletal mesh that this layout node is connected to.

**Layout Strategy **(dropdown)**:** Select the texture layout packing strategy. The strategy can be "Resizable Layout" or "Fixed Layout". [[/w/mutable/unreal-engine-4/user-documentation/nodes/mesh-layout/texture-layout-packing-strategies/| Here is an explanation with examples of the different texture layout packing strategies.]]

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/762334a6-e75b-4cf5-981d-2c4ac8b64cd3)

***

## Output Pins

**Layout:** Layout defined in this node. To what skeletal mesh is this ultimately connected, defines what UV will be overlayed in the block editor.
