<img width="100%" alt="image" src="https://github.com/user-attachments/assets/7f2d162d-7edb-4231-9452-b61d8e3607c4" />

Defines a constant projector location. Used with [Texture Project](Texture-Project) node to project a Texture into another. Use the Viewport to move the projector gizmo. The gizmo defines the volume that will be affected by the projector. Texture outside this volume will never be modified by the projector.

* **Projector Type (dropdown):** Allows choosing between planar, wrapping and cylindrical projectors.
Planar projectors are best on more or less flat surfaces.
Wrapping projectors are intended to use on top of more complex geometry.
Cylindrical projectors are intended to use as wrap around elongated sections of mesh smaller than the projector radius.

* **Projecion Angle:** When a cylindrical projector is chosen, defines the angle (degrees) around which the texture will be stretched. An angle of 360º means that the texture will wrap around and the ends will touch at the back.

