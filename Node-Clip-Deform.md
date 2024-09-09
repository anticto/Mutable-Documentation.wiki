⚠️**EXPERIMENTAL**⚠️

<img width="151" alt="image" src="https://github.com/user-attachments/assets/3787845e-12eb-4562-8e1b-9951d07ea4db">

## Function
  
This modifier defines a deformation from a mesh to the clip shape mesh where the clip shape dictates the amount of deformation to apply to the vertices. 
Vertices in the affected meshes are attached to the clip shape mesh surface using the selected bind method. Then the Uv Y coordinate value of the clip shape mesh at the point of attachment (interpolated) is used to vary the amount of deformation. Form 0, where the vertices will remind untouched to, 1 where the vertices will move to the position of the attachment point, interpolating linearly for values in-between. Additionally, all triangles from the original mesh attached to a part of the surface with a deform value of 1, an thus touching the clip shape surface, will be clipped. 

## Use Cases

This node can be used to tuck clothing garments into others and clip the unseen parts when a more generic shape than the ellipses provided by the
[[ClipMorphMesh | Node-Clip-Mesh-With-Plane-and-Morph]] Node is needed.

## Node Properties

This node is a modifier and has all the [[standard modifier properties|Node-Modifier-Properties]]. In addition to that, this node has the following properties:

<img width="395" alt="image" src="https://github.com/user-attachments/assets/81fabadc-3c51-46fb-9aa1-2e8e16c2f72b">

**Binding Method**: There is three binding methods available. Closest Project, Closest to Surface and Normal Project. 
* **Closest Project** : Attaches to the closes clip shape face but uses the normals of this face to project the point.
* **Closest To Surface** : Attaches to the closes point on the clip shape mesh surface.
* **Normal Project** : Uses the direction of the normal from the affected mesh vertices to find the attachment position on the clip surface.

## Output Pins

**Modifier:** Modifier that will perform the deform and clipping effect.
