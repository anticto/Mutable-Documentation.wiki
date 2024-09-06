![image]()

## Function
Represents an Unreal's Skeletal Mesh Component.

* USkeletalMeshComponent (Represented by this node)
    * USkeletalMesh (Mutable generated Skeletal Mesh)
        * LOD (Represented by a LOD pin)
            * Mesh Section (Represented by Mesh Section nodes)

## Use Cases
Define multiple components


## Node Properties
** Component Name **: Unique name of the component. Gameplay code will reference this name.
** Reference Skeletal Mesh: **
** Num LODs: ** How many LODs will the USkeletalMesh have. See Auto LOD Strategy below.
** Auto LOD Strategy: **
    * **Only manually created LODs:** Only connected LOD will appear in the resulting USkeletalMesh.
    * ** Automatic from mesh:** Automatically populates all LODs below this pin. It will automatically use consecutive LODs from connected Skeletal Mesh Nodes. Example:
    
    <img width="789" alt="image" src="https://github.com/user-attachments/assets/63426f36-c22a-4149-a65d-828942ea31f1">
    <img width="812" alt="image" src="https://github.com/user-attachments/assets/88a31dd4-5971-40e2-a454-5d81a3f33550">

    * **Inherit from parent component:** Invalid. Only valid in Add To Mesh Component nodes.

## Input Pins
** LOD N: ** Adds a Mesh Section to the specified LOD generated Skeletal Mesh.


## Output Pins
** Component: **