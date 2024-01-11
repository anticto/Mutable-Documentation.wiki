## Overview

This article explains how to create four examples of Customizable Objects involving morph targets, from the simplest to the most complex one using **Mutable** for Unreal Engine. The first one consists in applying a permanent mesh variation (protruding ears) without any parameter, the second example uses a **Child Object** to modify the nose and creates a toggle to enable or disable the morph, the third one recovers the ear morph but controlling the grade of rotation through a slider and the last example mixes two head morphs applied on the same character’s mesh using graph curves to control their gradual values.

We recommend visiting the [Basic Concepts](Basic-Concepts) page before start creating any Customizable Object.

## Add a simple shape variation

This is the simplest example of a mesh morph in a Customizable Object. An “ear rotated” morph is proposed as a single and constant result.

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/Examples/HowTo/ShapeVariations named "ShapeVariations"

### Assets required

One material asset or material instance of a character without parameters (textures included)
One skeletal mesh of the character that has mesh morphs and with the previous material applied (one material, no parameters)
The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/ShapeVariations

### Steps

1. The first step is to create a basic [Customizable Object](Basic-Concepts#customizable-object) asset with a Base Object, a Material, and a Skeletal Mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/59aae256-f967-4b00-a443-ace117142e67)

In this example, the Customizable Object asset is named "Shape Variations", the Reference Skeletal is "ShapeVariations_BaseBody", the Material is called “ShapeVariations_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. Click and drag from the “Unnamed Material Mesh” connection of the Skeletal Mesh node to create a [Mesh Morph](https://github.com/anticto/Mutable-Documentation/nodes/mesh-morph/index.html) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81907719-9261-4c12-9869-540b2d6b456b)

3. With the Mesh Morph node selected, click the “Morph Target” sub tab’s drop-down menu in the Graph Node Properties tab. It opens a list of all the mesh morphs available for this skeletal mesh. Select one.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7846bc24-9c33-4fd9-96c4-3c6a5b9b345e)

In this example, the “Ear_rotation” is the chosen morph.

4. As the objective is to variate a part of the mesh directly and without intermediate results, the "Factor" needed to be applied is a constant value. From the "Factor” connection of the Mesh Morph node create a [Float Constant](https://github.com/anticto/Mutable-Documentation/nodes/float-constant/index.html) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c57546e0-33e5-4aae-8e48-9a3db1884214)

5. With this last node selected, change or maintain the “Value” sub-tab to “1,0” in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/af81a662-fb05-4f1c-93f6-103d8b0a329e)

The “Value” ranges from 0 to 1. In this example “1” is set to have the full morph modification.

6. Link the “Mesh” connection of the **Mesh Morph** node to the “Mesh” one of the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/35c11129-8cce-46c7-91cf-b5d233a9503a)

7. Compile. The character must look like this in the Preview Instance Properties tab:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1626507f-0d30-48eb-b78a-fd68082c83a7)

Before compiling

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3d4e4482-042a-4502-99b7-19f3a83650b5)

After compiling

## Child Object morph variation

The result is similar to the “Add a simple shape variation” example but, in this case, the objective is to add a morph using a Child Object and enclose it in a group to enable or disable it through a toggle button. For creating this example, a prominent nose is proposed as a morph.

### Steps

1. Create a [Group](https://github.com/anticto/Mutable-Documentation/nodes/object-group/index.html) node from the “Children” connection of the Base Object node. The Group node allows the end-user to enable or disable the morph through a toggle button or a drop-down menu of options after compiling.

Step1_ObjectGroup.png (248×768 px, 57 KB)

2. Name the Group node at the Graph Node Properties tab and select a type of choice menu in the “Group Type” sub-tab.

Step2_NameObjectGroup.png (165×332 px, 28 KB)

In this example, the Group’s name is “Nose Variations” and the Group Type is “Toggle”.

3. Drag and drop from the “Objects” connection of the Group node to create a [Child Object](https://github.com/anticto/Mutable-Documentation/nodes/child-object/index.html) node.

Step3_ChildObject.png (136×416 px, 37 KB)

Name the Child Object node in the Graph Node Properties tab.
Step4_NameChildObject.png (203×331 px, 31 KB)
In this example, the Child Object is called “Nose Pepper”.

Create a [Morph Material](https://github.com/anticto/Mutable-Documentation/nodes/morph-material/index.html) node. Link its “Material” connection to the “LOD 0” one of the Child Object node. This node permits choosing the parent's material and accessing the mesh morphs of the skeletal mesh that has this material assigned.

Step5_MorphMaterial.png (120×609 px, 43 KB)

At the Graph Node Properties, and with the Morph Material node selected, choose the parent’s material in the Parent sub-tab. Then, in the Morph Target sub-tab, click in the drop-down menu and choose the morph preferred.

Step6_NameMorphMaterial.png (191×354 px, 28 KB)

In this example, the Parent’s material is “ShapeVariations_M” and the Morph Target selected is “Nose_pepper”.

Compile. In the Preview Instance Properties tab, the toggle menu of the Child Object should be displayed like in the image below.

Step7A_ResultPreviewProperties.png (227×369 px, 30 KB)

Then, check the Preview Instance Viewport tab that no morph is already displayed. The character shouldn’t have changed before enabling the toggle button:

Step7B_ImageBeforeActivation.png (554×443 px, 164 KB)

Now, click on the toggle button and the morph should be applied:

Step7C_ImageAfterActivation.png (554×443 px, 164 KB)

The first constant example can also be done by following this second example's steps disregarding the Group node step.

## Control the amount of a morph with a slider

In this example, the mesh morph is used as the final shape of a gradual modification of the mesh. The variation between this morph and the default mesh offers a great number of modifications. The same exercise of the ears’ rotation is proposed but with all the intermediate shapes available by moving a slider.

### Steps

This example begins where the previous one finished.
Check that the Source Graph tab is similar to this image below.

imagen.png (347×977 px, 103 KB)

Create Comment boxes if wanted to arrange and organize the nodes in the Source Graph tab.
As in the first example, create a Mesh Morph node from the “Unnamed Material mesh” connection of the Skeletal Mesh node. Then, at the Graph Node Properties tab select the preferred morph in the Morph Target sub-tab.

Step2_MeshMorph_Select.png (258×1 px, 61 KB)

In this example the morph selected is “Ear_rotation” again.

The objective is to have a slider to control the intermediate values of the Mesh Morph node. In this case the Float Parameter is the required node. Create a [Float Parameter](https://github.com/anticto/Mutable-Documentation/nodes/float-parameter/index.html) node dragging from the “Factor” connection of the Mesh Morph node.

Step3_FloatParameter.png (111×418 px, 34 KB)

Select the Float Parameter node and change the Default Value number if wanted in the Graph Node Properties tab. Write a name in the Parameter Name sub-tab.

Step4_FloatParameterEdit.png (180×354 px, 29 KB)

In this example, the Default Value is 0, so by default the morph is not applied at all. The Parameter Name is “Ear Rotation”.

Link the “Mesh” connection of the Mesh Morph node to the “Mesh” one of the Material node.

Step5_SourceGraphSlider.png (197×826 px, 55 KB)

Compile. In the Preview Instance Properties tab, a new slider must appear next to the Float Parameter’s name.

Step6_CheckPreviewProperties.png (245×450 px, 31 KB)

Check that the ears rotate when moving the slider.

Step7_CheckPreviewViewport.png (530×446 px, 158 KB)

## Mix two morph targets with a curve-based slider

In this last example, a Curve asset is used to mix two head morphs (an elongated and a blunt one) with the base shape. This asset permits combining multiple morphs through curves that can be reshaped, if wanted, to avoid its linearity. Moreover, a slider takes part in this case to control the Curve asset's horizontal axis: the graduation starting from the first morph, passing through the base mesh and arriving at the other morph.

### Assets required

* One curve asset

### Steps

This example begins where the previous one finished.
Check that the Source Graph tab is similar to this image below.

imagen.png (460×1 px, 136 KB)

Create a new Mesh Morph node from the “Mesh” connection of the previous Mesh Morph node (Ear Rotation Example). Unlink the “Mesh” connection of the Mesh Morph node and the Material node.

imagen.png (291×727 px, 51 KB)

To accumulate morphs, the Mesh Morph nodes must be serially connected to each other between the Skeletal Mesh node and the Material one.
At the Graph Node Properties, select a morph in the Morph Target sub-tab.

Step3_MorphTarget1.png (146×271 px, 25 KB)

In this example, the Morph Target applied is “Head_crushed”.

From the previous Mesh Morph node’s “Mesh” connection, create another Mesh Morph node.

imagen.png (389×904 px, 69 KB)

At the Graph Node Properties, select another morph in the Morph Target sub-tab.

Step5_MorphTarget2.png (137×275 px, 25 KB)

In this example, the Morph Target applied is “Head_eggShaped”.

As the Mesh Morph’s transformation must be based on curves’ values to control the variations, a Curve node is required. Create a [Curve node](https://github.com/anticto/Mutable-Documentation/nodes/curve/index.html).

Step6_CurveNode.png (233×392 px, 39 KB)

At the Graph Node Properties, select a curve in the Curve Asset sub-tab.

Step7A_CurveAsset.png (185×273 px, 26 KB)

In this example, the Curve Asset selected is “ShapeVariations_Curve”.

Click the Curve Asset thumbnail to get inside the asset and modify its curves or other properties if wanted.

Step7B_CurvePerformance.png (938×1 px, 48 KB)

In this example, two curve's channels are used: “R” linked to the “Head Crushed” morph and “G”, to the “Head Egg Shape” one. These curves begin with the first morph at 100% (the other one at 0%), pass through a 0% of both morphs in which the base mesh is shown and, finally, end with the last morph at 100% (the first one at 0%). The horizontal axis's values are the ones that gradually go from one morph to another passing through the base mesh in the middle. Moreover, the shape of the curves describes the behavior of the progression, so in this example, the variation is slightly more abrupt in the middle of the graph than in the two ends.

Link the “Curve 0” connection of the Curve node to the “Factor” one of the first Mesh Morph node (Head_crushed) created in this example. Do the same with the “Curve 1” connection and the second Mesh Morph node (Head_eggShape).
When linking a connection of a Curve node to a Mesh Morph node, the curve's channel that represents it gets related to the morph. The first connection is equivalent to the first channel in the Curve Asset and it proceeds equally with the following ones.

Step8_CurveConnections.png (286×516 px, 48 KB)

In this example, only two channels are used.

Create a Float Parameter node from the “Input” connection of the Curve node. This node creates the controller slider based on the horizontal axis's values of the Curve asset.

Step9_FloatParameter.png (162×375 px, 34 KB)

At the Graph Node Properties, and with the Float Parameter node selected, write a name in the Parameter Name sub-tab and change the Default Value if wanted.

Step10_FloatParameterProperties.png (178×273 px, 29 KB)

In this example, the Parameter Name is “Head Shape” and the Default Value is “0.5” since it is the value in which the influence of the two morphs is zero.

Finally, link the “Mesh” connection of the last Mesh Morph node to the “Mesh” one of the Material node. Now, all the Mesh Morphs are connected to the default mesh and the shape variation can be controlled by sliders.

imagen.png (444×1 px, 122 KB)

Compile. The new "Head Shape" slider has been added. The Preview Instance Properties should look similar to this:

Step12_PreviewInstProperties.png (264×462 px, 32 KB)

After compiling, the character shouldn’t have changed at all (the Float Parameter's default value is 0.5, in which both morphs are at 0%). When moving the slider to each end, the head’s shape should variate. In the in-between values of the parameter, intermediate morph values should be obtained as well.

Step13A_PreviewInstViewportDefault.png (562×443 px, 156 KB)

In this picture, the “Head Shape” slider is set by default at 0.5, so the mesh is the base one.

Step13B_PreviewInstViewport.png (562×443 px, 157 KB)

In this picture, the “Head Shape” slider is set at 0, so the “Head_Crushed” morph has been fully applied.

Step13C_PreviewInstViewportMorph.png (562×443 px, 156 KB)

In this picture, the “Head Shape” slider is set at 1, so the “Head_EggShape” morph has been fully applied.