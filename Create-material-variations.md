## Overview

This article explains how to trigger the activation of a mesh variation when a certain object is enabled by setting up a tag in its Material node and using it as well in a Material Variation node. In this case, the mesh switch is between the original hair of a character and a variation of it that fits properly when wearing a handkerchief.

The Material Variation node allows showing different meshes, morphs, materials or textures when a certain object is active.
We recommend visiting the [Basic Concepts](Basic-Concepts) page before start creating any Customizable Object

## Hair’s mesh variation when a handkerchief is on

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/Examples/HowTo/Material Variations named "Material Variations"

### Assets required

* One material asset or material instance of the character without parameters (textures included)
* One skeletal mesh of the character with the previous material applied (one material, no parameters)
* One hair mesh
* A head’s handkerchief
* A variation of the previous hair mesh adapted to the handkerchief
The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/MaterialVariations named "MaterialVariations"

### Steps

1. The first step is to create a basic [Customizable Object](Create-a-basic-Customizable-Object) asset with the Base Object, the Material and the Skeletal Mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/68b36970-0515-4c38-9c80-45eab9179ccb)

In this example, the Customizable Object asset is named "Material Variations", the Reference Skeletal is "MaterialVariations_BaseBody", the Material is called “MaterialVariations_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. To begin with, the default hair mesh has to be added to the character. To do so, create a [Child Object](https://github.com/anticto/nodes/child-object/index.html) node and connect it to the “Children” connection of the Base Object node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c42fd69f-26ca-452f-97c6-f56b89352e5b)

3. In the Node Properties name this first object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/13f50278-62f2-4811-8d46-da20434426c5)

In this case, the child object’s name is "Hair".

4. From the “LOD 0” connection of the Child Object node create a [Material](Node-Material) node for this “hair” object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/195701db-26be-45ee-8c9e-41441c637c56)

With this last node selected go to the Node Properties tab and set the hair’s material.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0b921de0-f16f-4fa7-9575-77c6e361d0b2)

In this example, the material selected is “MaterialVariations_Hair_M”.

5. Create a [Skeletal Mesh](Node-Skeletal-Mesh) node to add the hair’s mesh. In the Node Properties tab, select the default hair’s mesh from the Skeletal Mesh sub-tab drop-down menu.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/70298d1b-b204-418c-9fc3-b4fe77c0d03a)

In this case, the “MaterialVartiations_Hair” is chosen.

Afterward, link both “Mesh” connections of the Skeletal Mesh and the Material nodes.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/04a14b5b-da01-46f3-9c65-7a1846bb98f3)

6. Now, the hair is created as a constant resulting object, but in the case of the handkerchief, it is more effective to have the option to enable and disable it to see how the switch between the two hair’s meshes works.

Create a [Group](Node-Object-Group) node from the “Children” connection of the Base Object node to add the “handkerchief” object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/865e4bf9-ea81-4c03-96a4-32327c12cc5d)

In the Node Properties tab, write a name for this group and choose the group type preferred.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/009a55c9-9cc9-4961-b99b-fea487dbfce5)

In this example, the group’s name is “Handkerchief” and the type is “Toggle”.

7. Now, create a Child Object node and link its “Object” connection to the “Objects” one of the Group node created previously.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b257bacd-e361-4519-98a8-d083813c4342)

Name this object in the Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7ffdcb79-01c6-472c-b774-d527e94b694d)

In this case, the group’s name is “Handkerchief” again.

8. From the “LOD 0” connection of the Child Object node drag and drop to create a Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3a4bda7c-77ad-46f5-92d7-0bc0d47863af)

Set the handkerchief’s material in the Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/de9f1e40-6f6b-42c6-ad54-a4bb01a1b250)

In this example, the material selected is “MaterialVariations_Handkerchief_M”.

9. Finally, create a Skeletal Mesh node to add the handkerchief’s mesh. In the Node Properties tab, set the corresponding handkerchief’s mesh.

imagen.png (179×430 px, 20 KB)

In this case, the mesh selected is “MaterialVariations_Handkerchief”.

Link the "Mesh" connections of both Skeletal Mesh and Material nodes.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/af2e861f-ba5e-4126-b8fe-5cdef5bb3db0)

10. Currently, both objects are already set, but if enabled at the same time, they don’t match each other. Compile if wanted to check it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2c9d9449-7fcc-4fdf-bb42-9fc145a49b2e)

To fix this, a Material Variation node has to come into play. First of all, a tag to identify which is the object's material that triggers the switch between the default and the varied mesh is needed.

Select the **Material** node of the “handkerchief” object and in the Node Properties tab, click the "+" button on the Tags sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/393c9920-cc79-4e4f-b826-a8e6f46d0348)

Create a name for this tag.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6ca8c94a-10e4-4362-946b-caa15081b5d1)

In this example, the tag is called “Handkerchief”

11. Afterward, go to the “Hair” Child Object node and disconnect it from its Material node making some room between them. Drag and drop from the “LOD 0” to create a [Material Variation](Node-Variation) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/cb1cee53-b9ab-49ed-926e-44e798299e42)

12. With the Material Variation node selected, go to the Node Properties tab and add a new variation by clicking the “+” button.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b09a1db4-44a7-4b09-aaf8-34bc6739eaa9)

Unfold the “0” layer sub-tab under Variations and write the same name written on the handkerchief material’s tag previously.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6357700c-e423-44cb-8c8a-ba8e2c3ad948)

In this case, the tag is also called “Handkerchief”

The name of the tag must be exactly the same, if not, the activation of the object whose material has a tag won’t trigger the modified mesh.

13. Connect the previously disconnected hair’s material and skeletal mesh to the “Default” connection of the Material Variation node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a51dff4b-7051-44c0-ae36-788f9e31b3c9)

This is the mesh that will be displayed as default if the handkerchief is not enabled.

14. Finally, it is time to add the modified hair mesh. From the “Variation 0” connection of the Material Variation node create a Material and a Skeletal Mesh nodes (the same structure as the Default’s one) or just duplicate the “Default” ones.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/aebcca11-bcc3-43ae-9cc9-22c04251f7ad)

15. The Material node should be the same as the default hair’s one, but the mesh is different.
Select the varied hair mesh's Skeletal Mesh node and set the corresponding mesh in the Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/dfccaafd-4b35-487a-9d1a-62a594d136bc)

In this example, the mesh chosen is “MaterialVariations_HairHandkerchief”

16. Finally, the nodes’ structure is finished. Verify that the Source Graph tab looks like the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bb48ec7f-c42e-4c60-91a9-85453900669e)

17. Compile. Compare how the hair looks without the handkerchief and then enabled it. Notice the differences between the meshes.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/962b8d50-6849-4415-9b76-46113d2b151b)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/115570d7-9b20-4b83-b509-0132d3b97059)
