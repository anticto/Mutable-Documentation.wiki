![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9250f725-f571-4552-9b86-97ac3bf14d57)

***

## Function

Define a constant projector. It can't move, scale or rotate at runtime. The texture that is projected can still be changed, depending on the configuration of the other inputs of the [texture project node](https://github.com/anticto/Mutable-Documentation/wiki/Node-Texture-Project) that is connected to the projector constant.

***

## Use Cases
Define a static projector, like a facial scar.
Define a projector with a fixed transform but with modifiable contents, like the emblem of a shield or a shoulder-pad.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/c5d25581-89a3-4eb2-a9eb-fb4b1c36552f">

**Copy **(button)**:** Utility for copying the current transform seen in the Preview Instance Viewport. Useful for applying the same transform to different projectors or to manually save a copy of the current transform before trying some new location.

**Paste **(button)**:** Utility for pasting the output of a projector copy button. It allows to set this projector transform the same as the one copied from.

**Projector Bone **(dropdown)**:** Utility for setting the gizmo location and rotation to match the chosen bone. Really helpful for cylindrical projectors.

**Parameter UI Metadata:** [[/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to this constant projector.

**Projector Type **(dropdown)**:** Allows choosing between planar, wrapping and cylindrical projectors.
Planar projectors are best on more or less flat surfaces.
Wrapping projectors are intended to use on top of more complex geometry.
Cylindrical projectors are intended to use as wrap around elongated sections of mesh smaller than the projector radius.

**Projecion Angle (degrees):** When a cylindrical projector is chosen, defines the angle around which the texture will be stretched. An angle of 360º means that the texture will wrap around and the ends will touch at the back. This parameter is ignored if the projector type is not cylindrical.

***

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/bdb31b1b-1083-4b95-b2b7-db9e50ef633b">

**(red 3D gizmo):** Used to define the projector transformation: location, rotation and scale.

For planar and wrapping projectors: The red box defines the volume that will be affected by the projector. Texture outside this volume will never be modified by the projector.

For cylindrical projectors: The red cylinder defines the volume that will be affected by the projector. This is further limited by the projection angle. Texture outside this volume will never be modifiec by the projector.

***

## Output Pins

**Value:** Constant projector as setup in the properties located where the red gizmo defines.