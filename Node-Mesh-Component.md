<img width="150" alt="image" src="https://github.com/user-attachments/assets/85b32371-cc5d-4de6-8726-f1e273c9e5ce">
<img width="150" alt="image" src="https://github.com/user-attachments/assets/8298897e-81b8-410b-98fa-90b669b76e35">


## Function
Represents an Unreal's Skeletal Mesh Component.

Gameplay hierarchy:
* **USkeletalMeshComponent**: Represented by this node.
    * **USkeletalMesh**: Mutable generated Skeletal Mesh.
        * **LOD**: Represented by a LOD pin.
            * **Section**: Represented by Mesh Section node.

## Use Cases
Define multiple components


## Node Properties
* **Component Name:** Unique name of the component. Gameplay code will reference this name.
* **Reference Skeletal Mesh:** See Reference Skeletal Mesh section in https://github.com/anticto/Mutable-Documentation/wiki/Basic-Concepts
* **Num LODs:** How many LODs will the USkeletalMesh have. See Auto LOD Strategy below.
* **Auto LOD Strategy:**
    * **Only manually created LODs:** Only connected LOD will appear in the resulting USkeletalMesh.
    * **Automatic from mesh:** Automatically populates all LODs below this pin. See Automatic from mesh section.
    * **Inherit from parent component:** Invalid. Only valid in Add To Mesh Component nodes.
    
### Automatic from mesh
Example:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/63426f36-c22a-4149-a65d-828942ea31f1">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/88a31dd4-5971-40e2-a454-5d81a3f33550">

## Input Pins
* **LOD N:** Adds a new Mesh Section to the specified LOD.


## Output Pins
* **Component:** Output pin representing a component.

