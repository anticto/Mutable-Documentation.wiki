## Overview
This article explains how to interpolate between a base skin texture of a character and a modified sunburned version of the same using **Mutable** for Unreal Engine. The gradient from one to another can be controlled by the end-user by moving a slider to get all the intermediated values as well.

We recommend visiting the [[ Basic Concepts | Basic-Concepts ]] page before start creating any Customizable Object.

## Control the gradation of sunburned skin with a slider

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/TextureInterpolation named "Texture Interpolation"

### Assets required
* One material asset or material instance of a character with one color parameter
* One skeletal mesh of the character with the previous material applied
* One texture asset of the base skin texture of the character
* One texture asset of the character’s skin modified (sunburned)
The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/TextureInterpolation

### Steps

1. The first step is to create a basic [Customizable Object](Create-a-basic-Customizable-Object) asset with the Base Object, the Material, and the Skeletal Mesh. Link all the connections with the same name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c982ce8d-4e36-4c47-b847-218e1e818ba6)

In this example, the Customizable Object asset is named "Texture Interpolation", the Reference Skeletal is "Texture Interpolation_BaseBody", the Material is called “TextureInterpolation_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one. Link the “Mesh” connections between them, but leave the “Base Color” disconnected.

2. The objective of this example is to interpolate between two textures, the base skin and the sunburned skin one and control its gradation by moving a slider. To begin with, a [Texture Interpolate](https://github.com/anticto/nodes/texture-interpolate/index.html) node must be created from the “Base Color” connection of the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/56ebaee2-ca26-4794-8556-46d849d40cc1)

3. In the Node Properties tab, leave the Number Targets as default, because the interpolation is between two target textures.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/25b976a5-c234-4bdb-86e4-17d3ecbe4ebe)

4. The “Factor” connection allows choosing an interpolation parameter, that in this case should be a slider. Create a [Float Parameter](https://github.com/anticto/nodes/float-parameter/index.html) node by dragging and dropping from the "Factor" connection of the Texture Interpolate node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f65b1173-15fb-4cf9-a571-2bad9fecbcbd)

5. In the Node Properties tab, change the “Default Value” to "0" to change the slider's selector position and make it be at the starting point, the base skin texture. Write a name for the parameter.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4b5c1a42-6f80-4e31-9543-bf686ce7ad83)

In this example, the Parameter Name is “Sunburned Skin” and the “Default Value” is changed to “0”.

6. Now, the “Target 0” should be connected to the base skin texture, because this is the default texture from which the gradation to the sunburned skin starts. Link the “Target 0” connection of the Texture Interpolate node to the “Base Color” of the Skeletal Mesh node. The base color texture is already applied to the Material and the Skeletal Mesh assets, for this reason, it has its own slot.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/15869488-ebe5-499e-94a2-a8d1fc3f909b)

7. Finally, the second target must be set up. Create a [Texture](https://github.com/anticto/nodes/texture/index.html) from the “Target 1” connection of the Texture Interpolate node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e8d6a443-3250-4249-901a-949d99da895c)

8. In the Node Properties tab, select the modified sunburned skin texture.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/fda6743e-a26a-4877-889c-a65ea52c3133)

In this case, the selected texture is “TextureInterpolation_SunburnedSkin”

9. Check that the Source Graph tab looks like the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5d4cf11c-6862-42ba-b781-77f3551d425d)

10. Compile. In the Preview Instance Properties tab, a slider called Sunburned Skin should have appeared.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e2d0cdac-a118-406a-b96f-0f4edd3eedac)

Move the slider's selector and verify that the interpolation works properly.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/23477148-d8da-4ed2-94ee-f64e28e90fef)