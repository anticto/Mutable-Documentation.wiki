## Overview

This article explains how to change a character's skin tone by selecting a new one from a color bar using *Mutable Character Customization System* for Unreal Engine. In this example, a gradient skin color bar is used to get a wide range of color shades by moving a selector slider. Moreover, the blending effect between the character's base color and the color bar tones is introduced to help with a better result.

We recommend visiting the [[ Basic Concepts | Basic-Concepts ]] page before start creating any Customizable Object.

## Change the skin tone of a character

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/SkinTone named "SkinTone"

### Assets required

* One material asset or material instance of a character with one color parameter
* One skeletal mesh of the character with only one material slot
* One texture asset of the base skin texture of the character
* One mask texture of the character's skin
* One texture asset of a "skin color bar" with gradient colors
* The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/SkinTone

### Steps

1. The first step is to create a basic [Customizable Object](Create-a-basic-Customizable-Object) asset with the Base Object, the Material, and the Skeletal Mesh. Link all the connections with the same name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8620d388-5120-437e-bf83-113ab9a429f8)

In this example, the Customizable Object asset is named "Skin Tone", the Reference Skeletal is "SkinTone_BaseBody", the Material is called “SkinTone_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. As the objective is to change the skin tone of a character, a node that can modify the texture parameters of the skeletal mesh's material and apply a "color bar" instead of a simple texture is needed. A Texture Layer node allows modifying a base texture with blending options and masks. From the "Base Color" connection in the Material node, create a [Texture Layer](https://github.com/anticto/Mutable-Documentation/nodes/texture-layer/index.html) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6f589e67-ecbf-4c40-b438-8ac5437de1ad)

3. With the Texture Layer node selected, at the Graph Node Properties tab, click the "+" button in the Layers sub-tab. This creates a layer that results in two new slots in the Texture Layer node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b2359d6c-8e74-4a80-9a29-3b3f3399ea64)

Each layer created in the Texture Layer node has two connections: the "Layer X" and the "Mask X" connections.

Still in the Graph Node Properties tab, click to unfold the tab of the new layer created. Choose the blending effect preferred among all the options displayed by unfolding the Effect sub-tab. This effect will determine the visual interaction between the samples from a color bar texture and the base layer.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81d698c3-6de0-43a4-8a94-cbee18645c3f)

The Effect in this example is left by default as "Cotle Softlight".

After finishing all the steps, if the colors displayed on the character are not similar to the ones on the color bar, try changing the blending effect.

4. Create a [Texture](Node-Texture) node by dragging and dropping from the "Base" connection of the **Texture Layer** node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8c8cd37d-b354-4456-a9de-468921b95c4e)

5. With the new Texture node selected, select the base texture for the character in the Graph Node Properties tab. This texture is the one on which the blending effect will be applied.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8cc148e2-3e41-4cbe-a87a-1017a19413c2)

In this example, the "SkinTone_BaseTexture_D" texture is used.

6. Create another **Texture** node from the "Mask 0" connection of the **Texture Layer**. This node allows setting up a mask (black and white texture) which excludes from the "color variation nodes" the non-skin parts of the character's base texture, in this case, the eyes.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/080ccb25-622c-49d1-a7ff-76c49a353bbb)

7. In the Graph Node Properties, select the mask texture.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d314be42-2ac3-4ca1-8b84-ae5ff6382da4)

In this example, for the "Mask 0" connection, the "SkinTone_SkinMask" texture is used.

8. In the "Layer 0" connection, a texture with color information has to be connected. As the color bar has multiple colors, it is necessary to add a node that takes a sample from this bar's values. Create a [Sample Texture](https://github.com/anticto/Mutable-Documentation/nodes/sample-texture/index.html) node. Link its "Color" connection to the "Layer 0" one of the Texture Layer node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4704bd37-9d7c-47ea-80d0-6c02d8fda8e1)

9. Create a **Texture** node from the "Texture" connection of the **Sample Texture** node. In this node, the skin color bar is to be set up.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bbf1fb26-e816-49ae-a0a8-70c0ff47a225)

10. In the Graph Node Properties, and with this last Texture node selected, select the skin color bar.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bdd6e9e0-7e32-4938-8258-1eb85fbac721)

In this example, the" SkinTone_ColorBar" texture is used.

11. Now, the only remaining node is the one that allows selecting a color value and creates a slider after compiling. Click and drag from the "X" connection of the Sample Texture node to create a [Float Parameter](https://github.com/anticto/Mutable-Documentation/nodes/float-parameter/index.html) node. The "X" connection is chosen because the horizontal values of the color bar texture are the ones that contain the gradient color information.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/aad9f8f3-f010-4f55-8269-a7322944973a)

12. Select the Float Parameter node and name it in the Graph Node Properties tab. This name is appearing as a title next to the "skin color bar" when compiling.
Change the Default Value if wanted to change the color displayed as default after compiling the first time.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7a0658bb-1339-45e3-b974-25da170d272a)

In the example, the Parameter Name used is "Skin Tone" and the Default Value is changed to "0.0" to take the first color of the "skin color bar" as default.

13. Before compiling, check that the **Source Graph** looks similar to the example below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/fa738067-855f-495f-b1b6-cafc3a11a098)

14. Compile. The result in the Preview Instance Properties tab should look similar to the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/cd7522e8-22d7-4d5e-a8ab-547e03c33ea8)

Try to move the "selector slider" and select a color. It must be immediately visible on the character's skin.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5cea16d6-f36e-469a-9383-9729c0207baa)
