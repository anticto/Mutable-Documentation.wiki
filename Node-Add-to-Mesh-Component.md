<img width="160" alt="image" src="https://github.com/user-attachments/assets/c56b9bed-5eb4-43f9-a78a-ab9a41274ea1">
<img width="160" alt="image" src="https://github.com/user-attachments/assets/fd071aec-a946-4ea5-94f1-0a683b90550f">

## Function
Adds additional Mesh Sections to an already existing Mesh Component node. 

## Node Properties
* **Parent Component Name:** Name of the parent Mesh Component.
* **Num LODs:** How many LODs the USkeletalMesh will have. See Auto LOD Strategy below.
* **Auto LOD Strategy:** See [Automatic from mesh](Node-Mesh-Componen##automatic-from-mesh) section.

## Input Pins
* **LOD _n_:** Adds all connected Mesh Sections to the component's _n_ LOD.

## Output Pins
* **Component:** If connected, activate this node. The activation can be conditionally using Switch, Variation, and Object nodes.
