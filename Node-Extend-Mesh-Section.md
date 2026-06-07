<img width="961" height="488" alt="image" src="https://github.com/user-attachments/assets/3e1ec88c-ebba-4911-b451-494afa856e50" />

Extend an ancestor's material: add a new mesh section, and add its corresponding texture to the ancestor's material texture parameters.

## Properties

This node is a modifier and has all the [standard modifier properties](Modifiers). In addition to that, this node has the following properties:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/27f45dc2-8447-40af-b1c1-0e01a7b5cb04">

* **Reference Material:** The reference material that determines the parameters that can be edited. One texture pin and one mask pin is exposed per texture parameter that the material has. It is usually the same material used by the Mesh Sections being edited.

* **Enable Tags:** Tags that will be enabled when this modifier is applied to any mesh section. This is also the tag list used to decide what other modifiers are applied to the extended mesh data (but not the originally modified data).

The new mesh fragment is supplied through the **Add Mesh** input. For each texture parameter in the Reference Material, a texture pin is exposed for the texture added to the modified mesh section. The modified mesh section's material layout partition size defines the relative sizes of these added textures, and each modified material texture's resolution defines the resolution of one block for the added mesh. It is *mandatory* to connect all of these pins; otherwise the merged mesh would lack texture data for some channels.

