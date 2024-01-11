## Overview

This article explains how to add texture-based variations to a base character. Two examples of bandages applied to the character's right hand show different ways to add them as options. The first example uses a toggle button to enable or disable a long bandage whereas the second one has a selectable drop-down menu with a long-sized bandage, a short-sized one, and a no bandage option. Each bandage's size is a different Child Object of the character's body.

We recommend visiting the [[ Basic Concepts | Basic-Concepts ]] page before start creating any Customizable Object.

## Apply a toggleable bandage on a hand

This case explains how to create a toggleable option of a character's texture-based bandage on its right hand by editing its parent's material parameters and using the new corresponding textures and masks. Moreover, this texture variation is enclosed in a child's group to allow its activation or deactivation by the end-user.

The resulting Customizable Objects of these examples can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/Examples/HowTo/TextureBandage named "TextureBandage_Example1" and "TextureBandage_Example2"

## Assets required

* One material asset or material instance of a base character with two parameters (color and normal)
* One skeletal mesh of the character with the previous material applied (one material, two parameters)
* One color texture of the character with long bandages applied on both hands and arms
* One normal map of the long bandages texture
* One mask of the long bandages

The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/TextureBandage

### Steps

1. The first step is to create a basic [Customizable Object](Basic-Concepts#customizable-object) asset with the **Base Object**, the **Material**, and the **Skeletal Mesh**. Link all the connections with the same name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1296d5a4-f4cb-4cf5-95a3-b195ddba7271)

In this example, the Customizable Object asset is named "Texture Bandage", the Reference Skeletal is "TextureBandage_BaseBody", the Material is called “TextureBandage_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. As the objective is to place a bandage on a part of the character’s body, the way of accomplishing it is by applying a texture-based bandage just to the affected area. To choose these involved body parts it is necessary to divide the mesh layout into blocks so the ones wanted can be selected. Create a [Mesh Layout](Node-Mesh-Layout) node and link it to the “TextureBandage_M Layout” of the Skeletal Mesh node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/764686d6-09c1-4018-883a-46cce731c843)

3. Select the Mesh Layout node and create the number of blocks needed to enclose all the parts of the character’s mesh layout in the Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1c0c2274-6116-458f-baed-3ff3c74811b6)

In this example, the grid proportion required is 16x16.

4. In this first example, the objective is to add a bandage to the base character’s right hand through a toggleable choice, so it can be enabled or disabled when required. To create this possibility, a [Group](Node-Object-Group) node is needed. Create a **Group** node from the “Children” connection of the **Base Object**.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/80f2afb8-65b2-4a24-86fb-ffc465cd1b7e)

5. In the **Node Properties** tab, write a name in the **Group Name** sub-tab and choose the **Group Type** preferred.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3bc9442c-e3bb-4cbb-9d67-44afdaa7db13)

In this example, the name is “Bandage” and the type of group is “Toggle”.

6. From this **Group** node, one bandage option is to be created. From the “Objects” connection of the **Group** node create a [Child object](Node-Child-Object) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/76be8a0e-1d4c-412c-a717-ab42cd36e910)

7. At the **Node Properties** tab, write a name for this object in the Object Name sub-tab. This name is to be displayed as the title of the toggle button.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/00620c70-924b-4a30-8cf0-55ddcf0801ae)

In this case, the children object’s name is “Right Hand Bandage”.

8. Drag and drop from the “LOD 0” connection of the Child Object node to create an [Edit Material](Node-Edit-Material) node. This node is used to modify the parent’s material parameters by inheriting them and editing the layout block's selection and/or adding masks.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3e4b2d07-91ae-486e-adef-88b23b7fc03d)

9. With the Edit Material node selected, in the Node Properties’ Parent sub-tab, choose the parent’s material. Afterward, the Edit Material node should have been updated integrating the inherited slots and two masks connections.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/eabee5c7-6eda-41f7-9df5-a0ba6b0ebae7)

In this example, the selected material is “TextureBandage_M”

Below the Parent sub-tab, the parent’s mesh layout with the blocks already created should appear.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ed596ee0-66e5-4f4c-97c3-3acb698db223)

Now, select the body parts’ blocks corresponding to the character's right hand and the long bandage.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5f694cbd-c82d-4cee-adb7-4e6462ba0e19)

In this example, the blocks related to the right hand and forearm are selected because of the long-bandaged texture's size. (Four blocks selected)

As the bandages are applied on both hands in the Textures assets (both color and mask), by selecting the layout's blocks is how it is defined which hand has a bandage on, even both hands could be selected if wanted. This system allows for multiple options with no additional work.
At least one block from the layout must be selected to apply any texture variation.

10. After that, the long bandage modified textures should be applied to this previous Edit Material node. To begin with, create a Texture node from the “Base Color” connection of the Edit Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/98013f09-2c49-48bb-bfc7-0a44152da68f)

11. In the Node Properties tab, set a color texture of the character with the long bandage applied.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4688745b-f6d5-4b0b-8113-7f269acecf2e)

In this case, the Texture chosen is “TextureBandage_BandageLong_D”.

12. Create another **Texture** node from the “Normal” connection of the **Edit Material** node. The corresponding long-bandaged normal map texture is needed as well.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/29702b76-88c8-49f7-bb1d-6f2676caeefb)

13. With the previous **Texture** node selected, apply the normal map including the long bandage in the Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1beb1197-1819-4e1b-9e04-7e91a04dcca7)

In this example, the Texture selected is “TextureBandage_BandageLong_N”.

14. Finally, in this **Edit Material** node, a mask is needed to restrict the modification of the color and normal texture to the affected area of the character’s body. Create a **Texture** node from the “Base Color Mask” connection of the **Edit Material**.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3f129134-687d-4226-ab48-65774f276c77)

15. In the **Node Properties** tab, set a mask texture of the character’s body parts that are affected by the long-bandaged textures.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1fc0f92e-067e-458d-ac22-fb4b5edb7fdc)

In this example, the **Texture** selected is “TextureBandage_MaskBandageLong”.

16. As the mask limits the modifications just for a specific area of the body texture, the previous mask texture must be used on the normal channel as well.

Link the mask **Texture** node to the “Normal Mask” connection of the **Edit Material** node. Now, both “masks” connections should be linked to this Texture node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4e06361b-8fa7-4f86-8c4f-661121ec093a)

17. Check that the nodes in the **Source Graph** tab look similar to the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7eaf175a-7cca-477c-8465-47e7c53d52b6)

18. Compile. In the **Preview Instance Properties** tab, a toggle button should appear headed by the **Child Object**’s name. By default, the toggle group type is disabled.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e9e29322-9a46-41ff-a287-f0d9f2e5aa45)

Enable the bandage option. In the **Preview Instance Viewport** tab, the character should look like this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/626dd189-1aaf-4864-a73b-014ee493938f)

## Create a drop-down menu with two different bandage options and a no-bandage one

This case is an extension of the previous one. This example explains how to create a drop-down menu with two texture variations of bandages (a long and a short one) for a character's right hand and a no-bandage option.

### Assets required

* One color texture of the character with short bandages applied on both hands
* One normal map of the short bandages texture
* One mask of the short bandage affected area

The same assets used in the previous example as well.

### Steps

This exercise starts where the other one finished, but it is created in a new Customizable Object example.

1. The objective of this second example is to add a shorter bandage option on the previous example and turn the toggle button to a drop-down menu with multiple options. In this case, both examples are focused on just one hand of the character. To create these possibilities, the Group node must be modified.

Select the Group node and change the name if wanted, keeping in mind that two bandage options are to be enclosed inside it. Change the type of group to “one or none” to convert it into a drop-down menu after compiling.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4d57a2af-7622-451c-bb73-2dda95475a82)

In this example, the Group name has been changed from ”Bandage” to “Bandage Right Hand” and, the Group Type, from “Toggle” to “One or none”.

2. After that, as two child objects instead of one are to be enclosed in this previous group, the Child Object node created for the last example should be modified. Select the Child Object and modify its name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/273191eb-72cc-451d-90f1-d8d73ece531a)

In this case, the child object’s name is “Long”, as the bandage’s textures used in the previous example were the long ones.

3. To create another bandage option, a new Child Object is needed. Create another Child Object node from the “Objects” connection of the “Bandage Right Hand” Group node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/fcf14e22-1188-4174-818b-deb8dd4c7b83)

In this case, the children object’s name is “Short”.

Repeat some steps, from Step 8 to Step 16, used in the first example to create this short-bandaged child asset, but applying its respective short bandage variation textures. Keep in mind some small differences explained in the following steps.

4. Create all the nodes needed for this second child asset. Remember to select the parent’s material in the Edit Material's Node Properties. It should look similar to the image below:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6a1acf78-eb2e-4bcf-bce2-ce5afae09d47)

Now, in the Node Properties tab, select only the blocks related to the character's right hand and short bandage.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e8db3e07-51d6-41a2-a82c-be01b5746394)

In this example, the blocks related to the right hand are selected. (Three blocks selected)

5. Then, this last Edit Material node must be connected to the proper short bandage texture in each parameter.
Create the first Texture node, connected to the “Base Texture”. In its Node Properties tab, apply the color texture of the base character with short bandages on it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3fa4de2e-165a-4b20-9646-3ecea86cdc86)

In this example, the texture selected is “TextureBandage_BandageShort_D”.

Create a second Texture node, linked to the “Normal” connection of the Edit Material node and load the normal texture of the base character with short bandages on it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/77498eee-1a41-466f-82f8-d7e4d1b185c7)

In this example, the texture selected is “TextureBandage_BandageShort_N”.

Finally, create a third Texture node, linked to both “Mask” connections of the Edit Material node. Set a mask texture of the character’s body parts that are affected by the short-bandage textures in its Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7ecac4bf-055e-445c-bc77-046f0ce3578d)

In this example, the texture selected is “TextureBandage_MaskBandageShort”.

6. Frame each child asset using a Comment if wanted. Verify that the Source Graph tab looks similar to the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/23bf9efa-a0e6-4799-a928-b54fb214ebd1)

7. Compile. In the Preview Instance Properties, a drop-down menu should appear headed by the Group node’s name.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d1f3f33e-6e7a-4591-8f15-e889be56311f)

Unfold the drop-down menu and check that three options are available.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/21b84252-3012-4a5b-8a97-678d7eacb4a8)

In this case, the three options should be “Long”, “Short” and “None”.

Check that all the choices work well on the character.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ce6467b8-ee5f-47d5-841d-0348742da9ba)

Long option

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/20be5afc-9515-4d3f-aa3c-72157bd5507d)

Short option

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/61b4096b-5060-466f-b696-d872a7efe4c8)

None option