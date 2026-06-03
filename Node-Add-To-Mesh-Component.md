<img width="160" alt="image" src="https://github.com/user-attachments/assets/c56b9bed-5eb4-43f9-a78a-ab9a41274ea1">
<img width="160" alt="image" src="https://github.com/user-attachments/assets/fd071aec-a946-4ea5-94f1-0a683b90550f">

Adds additional Mesh Sections to an already existing Mesh Component node. Connect Mesh Sections to the **LOD _n_** inputs to add them to that LOD, and connect the **Component** output to activate the node — optionally conditionally, through Switch, Variation, and Group nodes.

<img width="608" alt="image" src="https://github.com/user-attachments/assets/761f4fa3-6535-41b1-8b8a-a3a82d0a50d6">

## Node Properties
<img width="395" alt="image" src="https://github.com/user-attachments/assets/516bf6bd-a6a7-4c52-8ae3-310b7afbd8a9">

* **Parent Component Name:** Name of the parent Mesh Component.
* **Num LODs:** How many LODs the generated Skeletal Mesh will have. See Auto LOD Strategy below.
* **Auto LOD Strategy:**
    * **Only manually created LODs:** Only LOD with connections will appear in the generated Skeletal Mesh.
    * **Automatic from mesh:** See [Automatic from mesh](Node-Mesh-Componen##automatic-from-mesh) section.
    * **Inherit from parent component:** Use parent Mesh Component node strategy.
