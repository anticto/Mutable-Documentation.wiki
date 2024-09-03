![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3095e7f4-7752-4a35-beb8-3fc3ba485e2e)

***

## Function

Fully activate one morph of a parent's material.

***

## Use Cases

Activate a morph when a child customizable object is activated, like an ear deformation for very heavy earrings.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/0b5752e8-5cd1-440f-8228-55cb6d74fc83">


**(Material dropdown):** Parent material that has its morph activated.

**Morph Target **(dropdown)**:** Target morph to apply. It's applied with a weight of 1.0. If any other weight is required, there's the [[/w/mutable/unreal-engine-4/user-documentation/nodes/mesh-morph/|Mesh Morph Node]] offering finer control.

***

## Output Pins

**Material:** Material with the morph applied.
