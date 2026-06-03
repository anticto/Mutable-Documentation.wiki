<img width="214" alt="image" src="https://github.com/user-attachments/assets/19ff6f54-9be8-4799-970d-d0713e00ef0d">

Modify part of the textures connected to the material parameters of a Mesh Section.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties). In addition to that, this node has the following properties:

<img width="385" alt="image" src="https://github.com/user-attachments/assets/9db6726a-2039-42df-9d0f-bc38c0a4c9b9">

**Reference Material:** The reference material that determines the parameters that can be edited. One texture pin and one mask pin is exposed per texture parameter that the material has. It is usually the same material used by the Mesh Sections being edited.

**Edit UV Channel:** UV Channel to use to create the blocks to decide the parts of the texture to patch mesh.

**Grid Size** : Size of the grid where blocks will be defined.

**Layout** : Blocks defined in the UV layout to be patched.

For each texture parameter in the Reference Material, an optional texture pin and a matching mask pin are exposed. The **texture** is blended onto the material's original texture; connecting it is optional, and when left empty that texture parameter is left unaltered. The **mask** restricts which pixels are modified — white is fully replaced, black is left as the parent, and grey blends between the two — and only applies to the texture parameter of the same name (when something is connected there) and to the blocks defined in the layout.

