<img width="1165" height="588" alt="image" src="https://github.com/user-attachments/assets/2aaef835-db30-4bad-9396-50a1d9ae5a78" />

Changes the reference pose of a mesh. This node modifies the skeleton's reference pose and adjusts the vertices' positions accordingly. The pose will be baked onto the generated mesh.

Selecting a pose can also help move parts out of the way so a [Group Projector](Node-Group-Projector-Parameter) does not affect nearby geometry — for example, preventing a tattoo projected onto the arm from also hitting the torso beneath it.

## Properties

* **Pose Asset:** Pose asset to apply to the mesh.

<img width="286" alt="image" src="https://github.com/user-attachments/assets/4d96febb-d78f-4d7d-a6a8-3a1950989788">

The **Mesh** input provides the mesh to apply the pose to. A **Table Pose** can also be supplied through a data table, allowing a different pose per table row; it overwrites the Pose Asset specified above.

