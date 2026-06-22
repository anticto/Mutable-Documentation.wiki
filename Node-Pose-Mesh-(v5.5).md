> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Pose-Mesh).

---

<img width="176" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a44c0f4f-7845-46e0-9bba-b918a807eb86.png">

***

## Function

Changes the reference pose of a mesh. This node modifies the skeleton's reference pose and adjusts the vertices' positions accordingly. The pose will be baked onto the generated mesh.

***

## Use Cases

Adjust the height of a character. Character proportions and mesh parts placement can be modified with this node.

Avoid projecting to nearby geometry when using group projector nodes. A tattoo projected onto the arm might also be projected onto the torso below it. Selecting a pose for the projection can help move parts out of the way if they should not be affected by the projector.

***

## Node Properties

**Pose Asset:** Pose asset to apply to the mesh.

<img width="286" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/4d96febb-d78f-4d7d-a6a8-3a1950989788.png">

***

## Input Pins

**Mesh:** Mesh to apply the pose to.

**Table Pose:** Pose asset supplied through a data table. Allows to have different poses per table row. Overwrites the Pose Asset specified in the node properties. 

***

## Output Pins

**Mesh:** Mesh with the applied pose.