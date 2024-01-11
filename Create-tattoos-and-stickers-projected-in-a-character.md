The same procedure explained in this article can be applied to create stickers projected on a different surface (for example cloth).

## Overview

This article explains different ways to project an image on a character's skin using  **Mutable** for Unreal Engine. The first two examples consist of constant projections of images, no adjustable by the end-user. The first example is the most basic one with just one image and the second one is an extension that allows switching between two tattoos. The third and fourth examples are more complex, not only because the projection can be controlled by the end-user but also they feature a planar and a cylindrical projection, each one in its related example.

We recommend visiting the [Basic Concepts](Basic-Concepts) page before start creating any Customizable Object.

## Constant Projection

This case explains how to project an image on a character's skin by using adjustable parameters of a projector to edit its size, rotation and placement. This example is the most basic one because it allows the artist to control the projector and, once compiled, the end-user cannot modify anything but the activation or deactivation of the tattoo itself.

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/Tattoo named "Tattoo"

### Assets required

* One material asset or material instance of a base character with two parameters (color and normal)
* One skeletal mesh of the character with the previous material applied (one material, two parameters)
* One texture with color and alpha channels (the image to project)
The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/Tattoo

### Steps

1. The first step is to create a basic [Customizable Object](Create-a-basic-Customizable-Object) asset with the Base Object, the Material and the Skeletal Mesh. Connect all the parameters with the same name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e9b7a9ed-a2b0-48de-b1ec-0a496d1f4ed1)

In this example, the Customizable Object asset is named "Tattoo", the Reference Skeletal is "Tattoo_BaseBody", the Material is called “Tattoo_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. As the objective is to project a tattoo on the character’s skin, it is necessary to have the character’s mesh layout divided into blocks so the ones affected can be selected afterward. Create a [Mesh Layout](https://github.com/anticto/Mutable-Documentation/nodes/mesh-layout/index.html) node and link it to the “Tattoo_M Layout” of the Skeletal Mesh node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/becaf973-8bc7-4a89-9475-6a433b9a81a5)

3. In the Node Properties tab, select the Mesh Layout node and create the number of blocks needed to enclose each body part of the character’s mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c68fdbd6-97e9-4541-a03a-fd9ca81dbac4)

In this example, the grid proportion required is 16x16.

4. Then, as the projection is a visual option that can be enabled or disabled a Group node is needed. This group is containing all the nodes related to the projection and permits it to become a toggle choice if wanted.
Create a [Group](Node-Object-Group) node from the “Children” connection of the Base Object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2bdcba6f-25ec-42a3-b802-a94130cba3e2)

5. In the Node Properties tab, write a name in the Group Name sub-tab and choose the Group Type preferred. Remember that the Group Name is the title of the button or drop-down menu displayed after compiling.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4ecd13bf-9c44-48e6-8e78-e1844c9bdcf1)

In this example, the name is “Tattoo” and the type of group is “Toggle”.

6. From this Group node, one child object has to be created because it is just one image to be projected. From the “Objects” connection of the Group node create a [Child object](Node-Child-Object) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/478629ad-74de-4c64-8d17-7a9792b23d37)

7. In the Node Properties tab, write a name for this object in the Object Name sub-tab. This name is to be displayed as the projected image toggle button’s title.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/28205823-769c-4512-9739-383b71fb69af)

In this case, the children object’s name is “Blood Drops”.

8. Drag and drop from the “LOD 0” connection of the Child Object node to create an [Edit Material](https://github.com/anticto/Mutable-Documentation/nodes/edit-material/index.html) node. This node permits editing somehow the parent’s material parameters by inheriting them and adding one mask slot for each.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f6afe882-a476-40b1-be7b-aa7563bfe412)

9. With the Edit Material node selected, in the Node Properties’ Parent sub-tab, choose the parent’s material. Afterward, the Edit Material node should have been updated integrating the inherited slots and two masks connections. In this case, to apply the projected tattoo, the “Base Color” parameter and its related mask are the ones needed.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ba732c80-924f-4478-8864-faae683a1521)

In this example, the selected material is “Tattoo_M”

Below the Parent sub-tab, the parent’s mesh layout with the blocks created should appear. The projection can be applied on any part of the character’s skin except the eyes.
Click on the “Select All” button and deselect the eyes’ block.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d8a89e61-7d70-46b7-a0fd-c79182c96fc8)

In this example, all blocks are selected but the eyes’ one.

10. In this step, the node in charge of projecting an image has to be created. From the “Base Color” connection of the Edit Material node create a [Texture Project](Node-Texture-Project) node. This node allows projecting an image on a mesh providing multiple adjustable options to achieve the most suitable result.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/dedddc37-78ce-4a80-8c55-bae937ff2b79)

11. From the “Image” connection of the Texture Project node create a [Texture](Node-Texture) node. This node has to enclose the Tattoo’s image.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/11706a12-2c12-4c26-9023-12b09903bf81)

12. In the Node Properties, set the Tattoo’s texture preferred.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/483b19fa-ec76-4332-8464-91b1244db622)

In this case, the Texture selected is “Tattoo_BloodDrops”.

13. This last image has an alpha channel responsible for outlining the tattoo’s silhouette with a transparent background. Enable this alpha channel for the projection by creating a [Texture To Channels](Node-Texture-To-Channels) node. Link its “Image” connection to the “Image 0” one of the Texture Project node and its “A” connection, the alpha channel, to the "Base Color Mask" connection of the Edit Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bb5921b4-a9af-42e3-af7c-713ffac9af78)

This way of getting the alpha channel from the image itself is highly recommended when the tattoo or sticker has multiple colors. The main reason is that with just one image both color and alpha channels can be obtained. For tattoos with a simple customizable color, an alpha image could be enough. More information in the Extra Step 10 of the Projector Parameter (Planar) example.

14. To complete the projection’s nodes, it only remains the Projection Constant node. This node creates a projector and a projection area in the Preview Instance Viewport tab that can be moved, rotated and scaled by an axis controller but only when the node is selected. After compiling, the image will be displayed and the end-user won’t be able to change it.

Create a [Projector Constant](Node-Projector-Constant) node from the “Projector” connection of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c0a0b1af-b422-4d5d-878c-ea8f8d9358b9)

Move the projector keeping in mind that the projection area must always cross the mesh where the image has to be projected. Choose its placement.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d6e44a80-eb3a-4b94-bdca-5818c67e9d60)

15. Finally, to finish this example, the Texture Project node must be connected to the mesh on which the image has to be projected. Link the “Mesh” connection of the Texture Project node to the “Tattoo_M Mesh” of the character base’s Skeletal Mesh node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/faffd588-ce6e-443d-8c84-d06a22c87eda)

16. Compile. In the Preview Instance Properties, a toggle button should appear with the Tattoo’s name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1f8e0da5-970b-4fd3-9d4d-01c044eb5c16)

Enable it. The tattoo should appear where the projection area crosses the skin’s mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bd375166-dc2c-4f6d-8eda-7ce144193504)

## Selectable Projection

This example is an extension of the previous one. In this case, the nodes that allow switching between two or more images to project are explained in more detail. In the end, the result is similar to the previous one but with a drop-down menu of tattoo's images.

### Assets required

The same assets used in the previous example as well.
A second texture with color and alpha channels (an image to project)

### Steps

This example starts where the previous one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7d40fa39-7cc7-4728-9d97-73382377d029)

2. Change the name of the Child Object node. It is no longer useful to have the name of a specific tattoo but rather a generic one that includes multiple tattoo images.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b7b1f28b-5352-4647-acd7-f05a5ff949c6)

In this case, the Object Name is “Tattoo”.

3. Disconnect the Texture node of the image projected from the “Image 0” connection of the Texture Project node. Keep it aside for later.
Now, as the objective is to select among multiple tattoos, it is needed a node that allows switching between different textures. Create a [Texture Switch](https://github.com/anticto/Mutable-Documentation/nodes/switch/index.html) node and link its “Image” connection to the “Image 0” one of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/444fd4ad-1eb0-445a-a7b0-f013074cd861)

4. From the “Switch Parameter” connection of the Texture Switch node create an [Enum Parameter](https://github.com/anticto/Mutable-Documentation/nodes/enum/index.html) node. This node allows adding multiple values grouped by the parameter name in the Texture Switch node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/74b67ae3-506b-42b9-9d8e-d3676219c6be)

5. In the Node Properties tab, name the parameter in the Parameter Name sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2209da0c-4a85-4c26-a638-9d969c0366a3)

In this example, the Parameter Name is “Tattoo Types”.

Then, click the “+” button to add a new value layer. Write a name related to the first image to project.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/767b4dc0-8a5d-424a-817a-0163c61de9b4)

In this example, the name is “Blood Drops”.

Add another layer. Write a name related to the second image to project.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5d751128-0d04-46b6-bc8f-1eabdf3f62cc)

In this case, the name is “Fleur de Lys”.

Finally, if the node has not been updated automatically, refresh the Texture Switch. The layers created should appear as in the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bccd457d-d5cc-403a-a0c2-683f92f55f8e)

6. Re-approach the first projected texture kept aside and connect it to the first layer of the Texture Switch node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2cdb4da2-a678-4428-af11-690dcb564938)

In this example, the texture is “Tattoo_BloodDrops” and the connection on the Texture Switch node is “Blood Drops”.

7. Create a Texture node to set the second image to project. Link it to the second layer of the Texture Switch node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4b6175c2-a633-4667-8408-c42ce6f8c0b1)

8. In the Node Properties tab, and with the last Texture node selected, choose the second image to project in the texture sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2762d68f-8a92-45f3-a232-d7326c7e684b)

In this case, the second texture to project is “Tattoo_FleurDeLys”.

9. Check that the Source Graph tab looks similar to the image below. All the “projection” connections are already solved in the previous example, so verify that the “Switch” connections are correct.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/805996f7-c613-48b4-b656-df019bcadaa3)

10. Compile. In the Preview Instance Properties tab, enable the toggle button “Tattoo”. Then, the “Tattoo Types” title of a drop-down menu should appear.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/62b36382-4269-406f-a520-26574874e2ad)

Check that both tattoo options work well on the character.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b8972e82-7f92-45d7-8aa9-05f6c010714d)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1bbe487a-12de-4ed3-a571-4be487470c38)

## Projector Parameter (Planar)

This case introduces the Projector Parameter node that allows the end-user to control the projector while seeing the image projected in real-time. This node provides some adjustable features like the fading angles, explained in an extra step, and also the possibility to copy and paste the transformations from the instance projector (the end-user one) to the default one (the node one) and vice versa. Moreover, another way to create tattoos by using a mask texture and a color parameter is explained as additional information.

### Assets required

The same assets used in the first example as well.
One texture only with an alpha channel (a mask texture)

### Steps

This example starts where the first one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/029c196a-d8c3-4140-bd98-9988b62a43bc)

2. Remove all the nodes connected to the Texture Project node. In this example, the projector has to be different to allow the end-user to move, rotate and scale the projection area while it is projecting an image over a surface in real-time and without compiling.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/be3e2c09-b24a-4048-abce-a2ba724af60f)

3. Change the name of the Child Object node if wanted.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/96a411a0-5f0b-4c85-9646-d0c95acac4ab)

In this case, the Object Name is “Santiago”, because the image projected is Santiago’s cross.

4. As the objective is to create a projector that can be controlled and modified directly by the end-user, a Projector Parameter node is needed. Create a [Projector Parameter](https://github.com/url/index.html) and link it to the “Projector” connection of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9dd95f2b-9b56-4c75-9191-6d4ba3f98803)

5. In the Node Properties tab, write a name in the Parameter Name sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2128290a-bb2e-4f67-b7de-e2e7c099275d)

In this example, the Parameter Name is “Tattoo Position”.

With the Projector Parameter node selected, move and place the projector in the Preview Instance Viewport tab, keeping in mind that the projection area must always cross the mesh on which the image has to be projected. Finally, choose its default placement, but remember that this can be changed afterward by the end-user after compiling.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/93570166-24ff-4229-86f6-296e853b61e3)

6. Drag and drop from the “Image 0” connection of the Texture Project node to create a Texture node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/aca970f1-d6b0-4620-9a16-3d1b270b1975)

7. In the Node Properties tab, set an image to be projected. This image must have an alpha channel.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3aa52b81-6c36-4f9c-9ce8-184ca26739f2)

In this case, the texture applied is “Tattoo_Santiago”.

8. Compile. A toggle button of the tattoo should appear. Enable it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2369dea4-0baf-4bc8-9309-d23654293af1)

In this case, the button is called “Santiago”.

By default, the projection appears where the Projector Parameter node is placed.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2c68b04c-5433-4c0f-9ee0-0d43e5d9e4b4)

After enabling the toggle button, some other buttons should appear next to the Project Parameter’s name. Click the “Select Projector” button. Now, the red default projector should be hidden and instead of it, a green one should appear. This green projector is the instance one, which allows displaying automatically the result when moving, rotating or scaling it without losing the default position.

#### Extra Step: Fading angles

9. The “projection” nodes are already functional, but this tool permits adding some new nodes to adjust the implementation over tricky parts. The fading angles values help avoiding deformations of the projected images on different surfaces’ reliefs setting a range of suitable angles’ values.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ad2043ae-3439-4a09-a486-2d7456b6b41e)

Projection without fading angles’ value.

In the Texture Projector node, there are two connections related to the fading angles’ issue. Create two [Float Constant](https://github.com/url/index.html) nodes to set values to the “Fade Start Angle” and “Fade End Angle”.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/03f8abd0-526c-44be-870e-8dc2464aec7f)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/78a56e06-653b-45ec-9869-79d246dc2219)

In this example, the Fade Start Angle has a value of 25º and the Fade End Angle of 45º

Compile and check that even in the tricky surfaces, the projection looks good.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a67e217c-a379-4c7b-9181-c271692d6d9d)

#### Extra Steps: Use a mask to create a tattoo

10. Another simple way to create a single-color image projected is by using a mask texture (only with alpha channel) and a Color Parameter node to pick the preferred color.
To do so, select the Texture node of the image projected and, in the Node Properties tab, choose a mask texture.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4a64959b-d713-4253-aa29-e16aba089aae)

The texture applied is “Tattoo_santiago_mask”.

11. Then, as the mask texture only has the alpha channel, the color one has to be created. To do so, select the Texture Project node and, in the Node Properties tab, add another texture in the Texture sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1a477d27-09f2-4aee-8549-e06cf426b1b6)

The node should have been updated and now should integrate another connection. Leave the mask Texture node connected to “Image 1”.

12. Remove the Texture To Channels node. It is no longer necessary to extract the alpha channel from the Texture node because the new texture is already a mask. Link the “Image 1” connection of the Texture Project node to the “Base Color Mask” one of the Edit Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ef83b994-f996-45d8-b8ac-010a4ef9e998)

Now, the alpha channel of the image projected is already set.

13. Now, it only remains the color information of the image. Create a [Color Parameter](https://github.com/anticto/Mutable-Documentation/nodes/color-parameter/index.html) node and, in the Node Properties tab, pick a color in the Default Value panel and write a name in the Parameter Name box.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8b46c738-e2bc-468e-a9cf-ee21ccd32229)

In this example, a shade of red is picked and the Parameter Names is "Tattoo Color".

14. To link the Color Parameter node to an image connection, it is necessary to add an intermediary node. In this case, the most suitable one is the Texture From Color node. Create a [Texture From Color](https://github.com/url/index.html) and link its “Color” connection to the Color Parameter node and its “Image” one to the “Image 0” of the Texture Project. This node allows using a color type of node as a texture.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/de107e9c-d0a6-4193-8330-da98edfed211)

15. Check that the modified nodes look like the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/64e51544-4330-458c-8a60-bce4f7837b57)

Add the nodes created in the “Fading Angles” extra step if wanted to have a more complete result.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/32969012-b52b-4919-a10c-870b20e1301c)

Compile. In the Preview Instance Properties tab, the color-picker should appear altogether with the projector buttons.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e8eea46b-c1d0-4f3f-b567-382555c57aef)

Try picking a different color, moving the projector, or resetting its position.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/fb8a9e39-ffa4-4dfc-a706-dc283b4f1b4c)

## Projector Parameter (Cylindrical)

This case explains how to create a cylindrical projection around a character's left arm by attaching the projection area to a bone or simply by controlling it through a gizmo, like in the previous examples. Moreover, some parameters permit adjusting the angular range of the image projected to get a proper result.

This type of projection is only recommended for cylindrical body parts or surfaces.

### Steps

This example starts where the first one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/88e8a2b0-f7fd-45f2-9566-43518530b7fb)

2. Remove all the nodes connected to the Texture Project node. In this example the projector is similar to the one in the third example, the Projector parameter (Planar), but instead of a planar projection, the image is to be wrapped around a cylindrical surface.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9b695fc8-ce9e-49eb-a65e-b2e7bf586b7f)

3. Change the name of the Child Object node if wanted.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4e3f365a-f558-4f67-aef1-843f012d0d93)

In this case, the Object Name is “Santiago”, because the image projected is Santiago’s cross.

And the name of the Group node as well.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/53d4351c-193f-49d0-8593-ee3169ab3ce6)

4. Create a Texture node from the “Image 0” connection of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3b629126-74aa-4ffa-a824-3454ad567133)

5. In the Node Properties tab, set an image to be projected. This image must have an alpha channel.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d5778779-f3af-4e0b-a395-53e3274f1461)

In this case, the texture applied is “Tattoo_Santiago”.

6. As the objective is to create a projector that can be controlled and modified directly by the end-user, a Projector Parameter node is needed. Create a [Projector Parameter](https://github.com/url/index.html) and link it to the “Projector” connection of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bb54c7ea-d435-4b85-b3f0-59eca2b4f9dd)

7. In the Node Properties tab, write a name in the Parameter Name sub-tab. In the Projection Type's drop-down menu select “Cylindrical projection” and, for the moment, leave the Projection Angle value by default.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/04e351e1-6f1f-4b58-a3e1-9b0eaf468ea3)

In this case, the Parameter Name is “Tattoo Position”

For placing the projected image on a “cylindrical” body part there are two options, using the gizmo to control the projector (as in the previous example) or using the “snap to bone” option.
Inside the Projector Parameter node properties, there is a drop-down menu of all the character’s bones named Projector Bone. Unfold it and select the bone in which the origin of the cylindrical projection is to be placed.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bfbeee19-683b-41c5-bb8d-108b983d5cb4)

Automatically, in the Preview Instance Viewport tab, the cylindrical projector should appear surrounding the left arm. Now, adjust it with the gizmo if necessary and be sure the projection area exceeds the wrapped mesh’s volume.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/862b4274-691a-4b2d-9e3e-429df52082d5)

8. In the Node Properties tab, change the Projection Angle's value to reduce the angular range of the projected image if wanted. This range is defined by the yellow lines of the projection area displayed in the Preview Instance Viewport.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9aa91cf0-dbfc-48bf-b7d9-288a531e5de2)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/508c3b85-fa60-4f52-a4f7-616071bac19d)

In this example, the Projection Angle's value is 180

9. Compile.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/064c022c-5cac-4ebf-a155-d95b2e0be773)

## Projector Parameter (Wrapping)

This last case shows how to project an image on a side of the character’s trunk by enveloping it and acting as a second skin. This type of projection is recommended for organic surfaces with slight angle variation.

### Steps

This example starts where the first one finished.

1. Check that the Source Graph tab is similar to this image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ae23dc49-2fe3-41b7-a7fd-c7ca1924c85c)

2. Remove just the Projector Parameter node connected to the Texture Project one. A new node is to be used with the default parameter’s details.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9e018adb-f5d4-42b1-8eda-dcde65c8c9eb)

You can change the name of the Group node as well for better organisation.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8724a5aa-937b-4bbf-be15-dc12d4a3c781)

In this case, the name is changed into “Tattoo Wrapping”.

3. Create a new Project Parameter node and link it to the “Projector” connection of the Texture Project node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c8c8af51-60c2-463a-a0e2-de5c3efe8de4)

4. With the Project Parameter node selected, name this parameter at the Node Properties tab. In the Projection Type's drop-down menu select “Wrapping projection”.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f8c2c916-3de3-4643-972a-7a3b228f8545)

In this example, the Parameter Name is “Tattoo Position”.

5. In the Preview Instance Viewport, place the projector aiming at an “organically irregular” body part of the character by using the gizmo to control it. Note that the red arrow of the gizmo (x-axis) points at the projection’s direction.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/28c64b43-1a02-4412-a560-fbc6dc9a7f43)

In this example, the projection area is placed over the left side of the character’s trunk.

6. Compile. Enable the "Santiago" toggle button in the Preview Instance Properties tab. Check that the image is well displayed over the character’s surface.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/73d15ff9-59e1-480e-80c8-f2a597131796)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7a276ce8-2828-4dc5-95cf-b697ba23677e)

7. Play around with the end-user projector buttons that should appear on the Preview Instance Properties tab. Click on the «Select Projector» button and enlarge the projected image in order to maximize the «wrapping effect» around the surface if desired.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3a562839-2d1b-43de-805b-b32130d258e6)

Final result:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9cdbd9bf-6dbb-41eb-a3bd-e4bdc59ff054)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9125afd0-079c-4f79-b6ec-c06b86186b10)

Copy the new placement created with the end-user button by selecting «Copy Transform» and clicking on «Paste» once inside the Projector Parameter node’s properties. This allows saving the final position as default.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2a265291-4170-4a60-9f42-09298d64ca8b)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2e550be1-18bb-4d97-93ac-efa162a5eb01)
