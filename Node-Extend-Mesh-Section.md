![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e2e07eaf-e4a0-44a9-a869-de5f336561e5)

***

## Function

Extend an ancestor's material: add a new mesh section, and add its corresponding texture to the ancestor's material texture parameters.

***

## Use Cases

Put a jacket on top of other clothing.
Grow hair on a bald character.
Put on a hat to partially cover the messy hair.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/0083eb45-61ad-4a26-a950-2eee2ed3c5ce">

**(combobox):** Ancestor material to which the input section and textures are added.

***

## Input Pins

**Add Mesh:** The new mesh section that is added to the ancestor material. Clipping geometry is **NOT** automatically removed, there are [[/w/mutable/unreal-engine-4/user-documentation/remove-unseen-parts/|specific procedures to achieve that]].

**(parent material texture name):** Texture added to the corresponding ancestor's texture parameter.
The ancestor material layout partition size defines the relative sizes of the materials. Each of the ancestor material textures resolution defines what is the resolution of one block for that texture for the added material. An extend material with a mesh layout with more partitions will use more space at the end, resulting in more detail but also a larger final texture. [[/w/mutable/unreal-engine-4/user-documentation/texture-layouts/|Further details and examples.]]

***

## Output Pins

**Material:** Material extension. This output is not a substitute for the ancestor's material output, it does not mean that the material node can now be disconnected, it just contains the information to add the new mesh and texture to that material node, at the corresponding texture parameters.
