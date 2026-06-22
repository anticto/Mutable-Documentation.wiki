<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/604054063-3e1ec88c-ebba-4911-b451-494afa856e50.png" />

A [Modifier](Modifiers) that extends a Mesh Section by:
1. Merging the connected Mesh into the affected Mesh Sections' Meshes.
2. Adding the connected Textures to the affected Mesh Sections' Material Texture Parameters (only affects those in Mutable mode) as new blocks. See [Texture Packing](Texture-Packing) for how the added blocks are laid out.

## Properties

This modifier has the common [modifier properties](Modifiers). In addition:

* **Reference Material:** Material that determines which Texture Parameters are exposed. One Texture pin is added per Texture Parameter. Usually the same Material used by the extended Mesh Sections.
* **Enable Tags:** Tags enabled when this modifier is applied. This list also decides which other modifiers are applied to the newly added Mesh data.
