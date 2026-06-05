<img width="100%" alt="image" src="https://github.com/user-attachments/assets/fe30766a-cd48-480a-b1a0-926529b411bd" />

Change the weight of a mesh morph target. The morph weight is driven by the **Factor** input.

Additionally, the node can also deform physics bodies and skeletons to accommodate the new proportions of the resulting mesh. This functionality, still experimental, is analogous to the [Mesh Reshape](Node-Mesh-Reshape) node: the source mesh takes the role of the base shape mesh and the target is the morphed mesh, and a similar bone selection is available.

## Properties
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/5b1ae4e6-89b7-412d-8c39-bbb7d5eac12e" />

* **(Morph Targets dropdown):** Morph target from the input mesh that will be changed.

* **(Reshape Skeleton):** Experimental. Weather or not the skeleton should be morphed.

* **(Reshape Physics Volumes):** Experimental. Morph target from the input mesh that will be changed.

* **(Bones To Deform):** Experimental. Selection of bones that will be affected if ReshapeSkeleton is enabled.

* **(Physics Bodies To Deform):** Experimental. Selection of physics bodies that will be affected if Reshape Physics Volumes is enabled. 




















































