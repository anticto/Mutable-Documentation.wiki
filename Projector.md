<img width="100%" alt="image" src="https://github.com/user-attachments/assets/7f2d162d-7edb-4231-9452-b61d8e3607c4" />

Defines a constant projector, used with the [Texture Project](Texture-Project) node to project a texture onto a mesh. Use the Viewport to move the projector gizmo: it defines the volume affected by the projector, and anything outside that volume is never modified.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/35cf056b-e899-47ca-9a1e-402db88e7ecc" />

## Properties
* **Projector Type:**
    * **Planar:** Best on more or less flat surfaces.
    * **Wrapping:** Intended to use on top of more complex geometry.
    * **Cylindrical:** Intended to use as wrap around elongated sections of mesh smaller than the projector radius.

* **Projection Angle:** When a cylindrical projector is chosen, defines the angle (in degrees) around which the texture will be stretched. An angle of 360º means that the texture will wrap all the way around, with the ends touching at the back.

