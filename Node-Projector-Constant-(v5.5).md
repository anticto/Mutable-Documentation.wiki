> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Projector).

---

<img width="139" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2bc3740b-2ec5-40fb-9b46-081226dcb46c.png">

***

## Function

Define a constant projector. It can't move, scale or rotate at runtime. The texture that is projected can still be changed, depending on the configuration of the other inputs of the [texture project node](Node-Texture-Project-(v5.5)) that is connected to the projector constant.

***

## Use Cases
Define a static projector, like a facial scar.
Define a projector with a fixed transform but with modifiable contents, like the emblem of a shield or a shoulder-pad.

***

## Node Properties

<img width="341" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/eaec5e1a-8996-4f37-a2c8-5aa3c5032bb6.png">

* **Copy **(button)**:** Utility for copying the current transform seen in the Preview Instance Viewport. Useful for applying the same transform to different projectors or to manually save a copy of the current transform before trying some new location.

* **Paste **(button)**:** Utility for pasting the output of a projector copy button. It allows to set this projector transform the same as the one copied from.

* **Projector Type **(dropdown)**:** Allows choosing between planar, wrapping and cylindrical projectors.
Planar projectors are best on more or less flat surfaces.
Wrapping projectors are intended to use on top of more complex geometry.
Cylindrical projectors are intended to use as wrap around elongated sections of mesh smaller than the projector radius.

* **Projecion Angle (degrees):** When a cylindrical projector is chosen, defines the angle around which the texture will be stretched. An angle of 360º means that the texture will wrap around and the ends will touch at the back. This parameter is ignored if the projector type is not cylindrical.

* **Projector Bone **(dropdown)**:** Utility for setting the gizmo location and rotation to match the chosen bone. Really helpful for cylindrical projectors.

* **Parameter UI Metadata:** [Metadata](UI-Metadata-(v5.5)) associated to this constant projector.

***

<img width="658" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/35cf056b-e899-47ca-9a1e-402db88e7ecc.png">

**(red 3D gizmo):** Used to define the projector transformation: location, rotation and scale.

For planar and wrapping projectors: The red box defines the volume that will be affected by the projector. Texture outside this volume will never be modified by the projector.

For cylindrical projectors: The red cylinder defines the volume that will be affected by the projector. This is further limited by the projection angle. Texture outside this volume will never be modifiec by the projector.

***

## Output Pins

**Value:** Constant projector as setup in the properties located where the red gizmo defines.