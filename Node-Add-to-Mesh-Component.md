<img width="150" alt="image" src="https://github.com/user-attachments/assets/85b32371-cc5d-4de6-8726-f1e273c9e5ce">
<img width="150" alt="image" src="https://github.com/user-attachments/assets/8298897e-81b8-410b-98fa-90b669b76e35">


## Function
Adds additional Mesh Sections to an already existing Mesh Component node. 

## Node Properties
* **Parent Component Name:** Name of the parent Mesh Component.
* **Num LODs:** How many LODs the USkeletalMesh will have. See Auto LOD Strategy below.
* **Auto LOD Strategy:** See [Automatic from mesh](Node-Mesh-Componen##automatic-from-mesh) section.
    
### Automatic from mesh
Starting at the connected LOD, automatically generate lower resolution LODs using those found in the connected Skeletal Mesh nodes. Example:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6197912e-3a0f-4870-9ddd-33e0dbe7a550">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/2430b4e1-564a-40fb-8f0e-a2e6a5b48fd4">


## Input Pins
* **LOD _n_:** Adds all connected Mesh Sections to the component's _n_ LOD.

## Output Pins
* **Component:** If connected, activate this node. The activation can be conditionally using Switch, Variation, and Object nodes.
