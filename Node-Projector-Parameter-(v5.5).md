> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Projector-Parameter).

---

<img width="129" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/7aa0ff20-89a0-4125-ae04-37f5a444bde0.png">

***

## Function

Expose a runtime modifiable projector parameter from the Customizable Object.

***

## Use Cases

Put a tattoo on a character or a decal on a jacket allowing the player to choose the location and size of it.

***

## Node Properties

<img width="342" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/ac5f0b54-271f-45b3-ac71-d36d1442c4a4.png">

**Copy **(button)**:** Utility for copying the current transform seen in the Preview Instance Viewport. Useful for applying the same transform to different projectors or to manually save a copy of the current transform before trying some new location.

**Paste **(button)**:** Utility for pasting the output of a projector copy button. It allows to set this projector transform the same as the one copied from.

**Projector Type **(dropdown)**:** Allows choosing between planar, wrapping and cylindrical projectors.
Planar projectors are best on more or less flat surfaces.
Wrapping projectors are intended to use on top of more complex geometry.
Cylindrical projectors are intended to use as wrap around elongated sections of mesh smaller than the projector radius.

**Parameter Name:** Name of the projector parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Projection Angle (degrees):** When a cylindrical projector is chosen, defines the angle around which the texture will be stretched. An angle of 360º means that the texture will wrap around and the ends will touch at the back. This parameter is ignored when the projector type is not cylindrical.

**Projector Bone **(dropdown)**:** Utility for setting the gizmo location and rotation to match the chosen bone. Really helpful for cylindrical projectors.

**Parameter UI Metadata:** [Metadata](UI-Metadata-(v5.5)) associated to this projector parameter.

***

<img width="658" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/35cf056b-e899-47ca-9a1e-402db88e7ecc.png">

**(red 3D gizmo):** Used to define the projector default transformation: location, rotation and scale.

For planar and wrapping projectors: The red box defines the volume that will be affected by default by the projector. This can change at runtime when the parameter is modified.

For cylindrical projectors: The red cylinder defines the volume that will be affected by the projector. It is further limited by the projection angle.  Both can change at runtime when the parameter is modified.

***

## Output Pins

**Value:** Projector that can be relocated, resized and/or rotated at runtime. Default transformation defined by the red gizmo.