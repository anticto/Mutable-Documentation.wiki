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

2. Click and drag from the “Unnamed Material Mesh” connection of the Skeletal Mesh node to create a [Mesh Morph](Node-Mesh-Morph) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81907719-9261-4c12-9869-540b2d6b456b)

3. With the Mesh Morph node selected, click the “Morph Target” sub tab’s drop-down menu in the Graph Node Properties tab. It opens a list of all the mesh morphs available for this skeletal mesh. Select one.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7846bc24-9c33-4fd9-96c4-3c6a5b9b345e)

In this example, the “Ear_rotation” is the chosen morph.

4. As the objective is to variate a part of the mesh directly and without intermediate results, the "Factor" needed to be applied is a constant value. From the "Factor” connection of the Mesh Morph node create a [Float Constant](Node-Float-Constant) node.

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

1. Create a [Group](Node-Object-Group) node from the “Children” connection of the Base Object node. The Group node allows the end-user to enable or disable the morph through a toggle button or a drop-down menu of options after compiling.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b69f4ca1-66ea-40c9-99b6-2d15b7c70ba3)

2. Name the Group node at the Graph Node Properties tab and select a type of choice menu in the “Group Type” sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/63250a36-e032-4c47-a193-a7548aff00e5)

In this example, the Group’s name is “Nose Variations” and the Group Type is “Toggle”.

3. Drag and drop from the “Objects” connection of the Group node to create a [Child Object](Node-Child-Object) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e3262c89-406c-4974-b17a-ccd020f967ae)

4. Name the Child Object node in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/45328419-2207-464e-a356-0c5a58b9316b)

In this example, the Child Object is called “Nose Pepper”.

5. Create a [Morph Material](Node-Morph-Material) node. Link its “Material” connection to the “LOD 0” one of the Child Object node. This node permits choosing the parent's material and accessing the mesh morphs of the skeletal mesh that has this material assigned.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b5ca3db8-a034-4024-855b-89ca7a45b402)

6. At the Graph Node Properties, and with the Morph Material node selected, choose the parent’s material in the Parent sub-tab. Then, in the Morph Target sub-tab, click in the drop-down menu and choose the morph preferred.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f16e8d6d-b55a-4a86-952b-06b4c03855c2)

In this example, the Parent’s material is “ShapeVariations_M” and the Morph Target selected is “Nose_pepper”.

7. Compile. In the Preview Instance Properties tab, the toggle menu of the Child Object should be displayed like in the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a5c68db5-b367-4cbd-a5ee-6680a26104a7)

Then, check the Preview Instance Viewport tab that no morph is already displayed. The character shouldn’t have changed before enabling the toggle button:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5e343af7-102b-4846-94a0-6c4917fce524)

Now, click on the toggle button and the morph should be applied:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/742abb61-755e-480f-92d6-3391d672233c)

The first constant example can also be done by following this second example's steps disregarding the Group node step.

## Control the amount of a morph with a slider

In this example, the mesh morph is used as the final shape of a gradual modification of the mesh. The variation between this morph and the default mesh offers a great number of modifications. The same exercise of the ears’ rotation is proposed but with all the intermediate shapes available by moving a slider.

### Steps

This example begins where the previous one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a647d274-7a85-4493-b3c6-456fe4d4aee9)

Create Comment boxes if wanted to arrange and organize the nodes in the Source Graph tab.

2. As in the first example, create a Mesh Morph node from the “Unnamed Material mesh” connection of the Skeletal Mesh node. Then, at the Graph Node Properties tab select the preferred morph in the Morph Target sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/073d7bd8-8e8d-42a9-8a73-b884df6309d8)

In this example the morph selected is “Ear_rotation” again.

3. The objective is to have a slider to control the intermediate values of the Mesh Morph node. In this case the Float Parameter is the required node. Create a [Float Parameter](Node-Float-Parameter) node dragging from the “Factor” connection of the Mesh Morph node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a8c6e64d-6915-49d4-812d-7fa23bd04e46)

4. Select the Float Parameter node and change the Default Value number if wanted in the Graph Node Properties tab. Write a name in the Parameter Name sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/cfa38a3c-f33f-41f5-aa7b-0caaa40ca8af)

In this example, the Default Value is 0, so by default the morph is not applied at all. The Parameter Name is “Ear Rotation”.

5. Link the “Mesh” connection of the Mesh Morph node to the “Mesh” one of the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ad7215d5-1e29-489e-8859-efe16d194ec3)

6. Compile. In the Preview Instance Properties tab, a new slider must appear next to the Float Parameter’s name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1111151b-a699-445b-abaf-f4358d9ae225)

Check that the ears rotate when moving the slider.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0c28674d-b74b-4c63-9e71-30872f390d0c)

## Mix two morph targets with a curve-based slider

In this last example, a Curve asset is used to mix two head morphs (an elongated and a blunt one) with the base shape. This asset permits combining multiple morphs through curves that can be reshaped, if wanted, to avoid its linearity. Moreover, a slider takes part in this case to control the Curve asset's horizontal axis: the graduation starting from the first morph, passing through the base mesh and arriving at the other morph.

### Assets required

* One curve asset

### Steps

This example begins where the previous one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b49d8e4c-e59f-4680-8fc1-1a1457720bb4)

2. Create a new Mesh Morph node from the “Mesh” connection of the previous Mesh Morph node (Ear Rotation Example). Unlink the “Mesh” connection of the Mesh Morph node and the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/935a64da-afd1-4794-98e6-2024c3d2886d)

To accumulate morphs, the Mesh Morph nodes must be serially connected to each other between the Skeletal Mesh node and the Material one.

3. At the Graph Node Properties, select a morph in the Morph Target sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2f6b51af-ef47-409c-8ea1-f38b360fb055)

In this example, the Morph Target applied is “Head_crushed”.

4. From the previous Mesh Morph node’s “Mesh” connection, create another Mesh Morph node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8939e8a8-6384-42af-b553-341e59cdb9b3)

5. At the Graph Node Properties, select another morph in the Morph Target sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5bcaf8cf-b09d-42b8-b976-6f8d315a4ecd)

In this example, the Morph Target applied is “Head_eggShaped”.

6. As the Mesh Morph’s transformation must be based on curves’ values to control the variations, a Curve node is required. Create a [Curve node](Node-Curve).

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3acdd215-8326-4280-8f07-f5c5c67ada47)

7. At the Graph Node Properties, select a curve in the Curve Asset sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/de33a117-c542-4750-b4e2-5e748a53b4b9)

In this example, the Curve Asset selected is “ShapeVariations_Curve”.

Click the Curve Asset thumbnail to get inside the asset and modify its curves or other properties if wanted.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b836f10d-14d6-4996-bf12-f64822a534fe)

In this example, two curve's channels are used: “R” linked to the “Head Crushed” morph and “G”, to the “Head Egg Shape” one. These curves begin with the first morph at 100% (the other one at 0%), pass through a 0% of both morphs in which the base mesh is shown and, finally, end with the last morph at 100% (the first one at 0%). The horizontal axis's values are the ones that gradually go from one morph to another passing through the base mesh in the middle. Moreover, the shape of the curves describes the behavior of the progression, so in this example, the variation is slightly more abrupt in the middle of the graph than in the two ends.

8. Link the “Curve 0” connection of the Curve node to the “Factor” one of the first Mesh Morph node (Head_crushed) created in this example. Do the same with the “Curve 1” connection and the second Mesh Morph node (Head_eggShape).
When linking a connection of a Curve node to a Mesh Morph node, the curve's channel that represents it gets related to the morph. The first connection is equivalent to the first channel in the Curve Asset and it proceeds equally with the following ones.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f25bc7cc-8843-4a7d-b490-d5df41161576)

In this example, only two channels are used.

9. Create a Float Parameter node from the “Input” connection of the Curve node. This node creates the controller slider based on the horizontal axis's values of the Curve asset.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/03121319-ab52-45ba-b55c-028e6e6b7b96)

10. At the Graph Node Properties, and with the Float Parameter node selected, write a name in the Parameter Name sub-tab and change the Default Value if wanted.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ca72c78c-f584-4feb-9f7e-7991ad0267a5)

In this example, the Parameter Name is “Head Shape” and the Default Value is “0.5” since it is the value in which the influence of the two morphs is zero.

11. Finally, link the “Mesh” connection of the last Mesh Morph node to the “Mesh” one of the Material node. Now, all the Mesh Morphs are connected to the default mesh and the shape variation can be controlled by sliders.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e9071f69-deb4-401f-937c-c444f6d60202)

12. Compile. The new "Head Shape" slider has been added. The Preview Instance Properties should look similar to this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/32d6a0fa-62d1-414e-b61f-4f321eb97105)

13. After compiling, the character shouldn’t have changed at all (the Float Parameter's default value is 0.5, in which both morphs are at 0%). When moving the slider to each end, the head’s shape should variate. In the in-between values of the parameter, intermediate morph values should be obtained as well.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2ece88c3-3d97-4ec8-a621-a972150ac45a)

In this picture, the “Head Shape” slider is set by default at 0.5, so the mesh is the base one.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/467937f4-7ef7-4958-a60b-4ba1723d7dc7)

In this picture, the “Head Shape” slider is set at 0, so the “Head_Crushed” morph has been fully applied.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b9003264-66a5-4a70-9d5c-61909c8ca960)

In this picture, the “Head Shape” slider is set at 1, so the “Head_EggShape” morph has been fully applied.