> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Node-Skeletal-Mesh-Merge-(Modifier)).

---

<img width="160" alt="image" src="https://github.com/user-attachments/assets/c56b9bed-5eb4-43f9-a78a-ab9a41274ea1">
<img width="160" alt="image" src="https://github.com/user-attachments/assets/fd071aec-a946-4ea5-94f1-0a683b90550f">

## Function
Adds additional Mesh Sections to an already existing Mesh Component node. 

<img width="608" alt="image" src="https://github.com/user-attachments/assets/761f4fa3-6535-41b1-8b8a-a3a82d0a50d6">

## Node Properties
<img width="395" alt="image" src="https://github.com/user-attachments/assets/516bf6bd-a6a7-4c52-8ae3-310b7afbd8a9">

* **Parent Component Name:** Name of the parent Mesh Component.
* **Num LODs:** How many LODs the generated Skeletal Mesh will have. See Auto LOD Strategy below.
* **Auto LOD Strategy:**
    * **Only manually created LODs:** Only LOD with connections will appear in the generated Skeletal Mesh.
    * **Automatic from mesh:** See [Automatic from mesh](Node-Mesh-Componen-(v5.5)##automatic-from-mesh) section.
    * **Inherit from parent component:** Use parent Mesh Component node strategy.

## Input Pins
* **LOD _n_:** Adds all connected Mesh Sections to the component's _n_ LOD.

## Output Pins
* **Component:** If connected, activate this node. The activation can be conditionally using Switch, Variation, and Group nodes.
