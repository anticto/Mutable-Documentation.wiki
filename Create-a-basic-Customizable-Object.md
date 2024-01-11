## Overview

This page features the creation of the most basic examples of a [[ Customizable Object | Basic-Concepts#customizable-object ]]. These examples consist in the set up of a base character, with its skeletal mesh and material.

The following examples don’t have customizable elements but are the base structure for more complex examples explained in other pages.

The resulting Customizable Objects of this page will be ready to create [[ Customizable Object Instances | Basic-Concepts#customizable-object-instance ]] from them.

We recommend visiting the [[ Basic Concepts | Basic-Concepts ]] page before start creating any Customizable Object

## Basic Object

In this example, a [[ Skeletal Mesh | Node-Skeletal-Mesh ]] and its [[ Material | Node-Material ]] are set up.

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/BasicObject named "BaseObject"

### Assets required

One material asset or material instance without any parameter (it can have textures but not converted to parameters)
One skeletal mesh with only one material Slot
The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/BasicObject

### Steps

1. The first step for this example is to create a Customizable Object asset inside Unreal Engine. You can check the [[ Basic Concepts | Basic-Concepts ]] page on how to do this.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2ce72ea6-8944-4247-8e68-24db85121744)

The Customizable Object asset in the Unreal Engine Content Browser. In this example, the Customizable Object asset is named "TestMarc_Basic_Object"

2. Double-click the Customizable Object asset to open the [[ Customizable Object Editor | basic-concepts#customizable-object-editor ]].

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8854879c-bc2c-4def-a3fb-481d810eac56)

3. Inside the Customizable Object, a [[ Reference Skeletal Mesh | basic-concepts#reference-skeletal-mesh ]] must be set. You can set it in the Object Properties tab, under Customizable Object. This mesh will be used as reference for Unreal Engine settings (such as skeleton, volumes, shadow properties, etc).

Every Customizable Object must have a Reference Skeletal Mesh or it won’t work.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ef692ac8-9aaf-4a43-9a55-d57ad1b47083)

In this example, the Reference Skeletal Mesh used is "BaseObject_SingleMaterial"

4. Name the [[ Base Object | Node-Base-Object ]] node in the [[ Graph Node Properties | basic-concepts#editors ]] tab. Leave the rest of the parameters as default.

Every Customizable Object has one Base Object node that is the root of the Object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5e5cc00d-a54f-4994-8e81-a9a8ea265b9b)

In this example, the node is named "Base Object"

5. Create a [[ Material | Node-Material ]] node. To do it you can click and drag the "LOD 0" connection from the Base Object node to any empty space in the graph and then writing "Material" in the contextual menu.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/df30acb3-37dd-40ae-98f4-eebba160b854)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/45d32b8d-e58d-4923-84d7-d938910bc34b)

The Material node is now connected to the Base Object node

You can also create any node by right-clicking in the background of the graph and typing or searching the node

6. Set a material asset or a material instance to the Material node. To do this, select the Material node and set the material in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d55926fb-0c13-4e4e-a622-da5496bcd6ba)

In this example, "BaseObject_NoParam" has been used

7. Create a [[ Skeletal Mesh | Node-Skeletal-Mesh ]] node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/08abcf65-d313-4494-ae29-ffafe5849d9d)

8. With the Skeletal Mesh node selected, set a skeletal mesh in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3fc19e0b-8c0c-4fb8-8cb9-e12fcf96cfed)

In this example, "BaseObject_SingleMaterial" has been used

9. The Skeletal Mesh node should have been updated and now it incorporates two slots. Link the "Unnamed Material Mesh" to the "Mesh" connection of the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5ab90a58-6c0f-40ef-8c1c-81a79dc973f2)

10. Compile the Customizable Object by clicking on the Compile button in the top bar of Mutable Editor.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/59cc49e8-1426-4e19-a32b-bfbc0dbbe490)

### Result

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c94dde07-f30f-47fe-96a7-1fde0357a386)

The resulting mesh in the [[ Preview Instance Viewport | basic-concepts#customizable-object-editor ]] tab

The result of this example is a Customizable Object ready to have its own [Instances](basic-concepts#customizable-object-instance). As there are no customizations or parameters created, the object has the same visual result as the source skeletal mesh with the assigned material asset.

## Materials with parameters

When working with material assets or material Instances which have parameters, the parameters are shown in the Material nodes. In this example, a Material node is set with a material instance with a base color texture parameter.

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/BasicObject named "BaseObject_MatParam_2"

### Assets required

* One material asset or material instance with a texture parameter
* One skeletal mesh (in this case, it has assigned the material instance used in the example)

### Steps

1. Create a new Customizable Object.

2. Inside Mutable Editor, set a Reference Skeletal Mesh in the Object Properties tab.
In this example the mesh is "BaseObject_SingleMaterial_Param".

3. Name the Base Object node.

In this example it is called "Material with parameter".

4. Create a Material node and connect it to the Base Object node.

5. Set the material asset with the parameter in the Material node in the Graph Node Properties tab. The parameter should now appear as a new soft blue connection in the Material node.

[imagen.png (276×927 px, 64 KB)](https://work.anticto.com/file/data/djju2mhbdx55sfet57te/PHID-FILE-v7wlvyftkzjrmis4pgds/imagen.png)

In this example, the material asset used is "BaseObject_Param". This material has a parameter called "Base Color" which appears in the Material node.

6. Create a Skeletal Mesh node.

7. Set a skeletal mesh in the Skeletal Mesh node in the Graph Node Properties tab. If the source skeletal mesh set has a material asset with a parameter assigned, Mutable detects it and shows its parameter as a new connection in the Skeletal Mesh node. This connection can be used to get the parameter value from the assigned material from the source skeletal mesh. Link its mesh connection to the Material node's one.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bffc3a58-aafa-4fd7-89c5-3e6c31913eb6)

In this example, the skeletal mesh is "BaseObject_SingleMaterial_Param".

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a617138e-c598-48e1-9f9f-53d6b1ee8661)

The source skeletal mesh has a material asset assigned. The material has one parameter called "Base Color".

8. Connect the "Base Color" connection of the Skeletal Mesh node to the "Base Color" connection of the Material node. Compile the Customizable Object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a69737cb-a108-4984-9bfd-00abdb9f1b00)

This example gets the value for the "Base Color" parameter from the value in the source skeletal mesh material.

### Setting the value of the parameter

As the *Material* node has a connection from the parameter of the set material, it can be now connected to other nodes to change its value. In this bonus example, another texture is set as "Base Color".

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/BasicObject named "BaseObject_MatParam_3"

1. From the "Base Color" connection in the Material node, create a [Texture](Node-Texture) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c96430d3-a5c8-4c29-8f93-101180d244a6)

2. With the *Texture* node selected, set a texture value in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/610e313c-b0ac-44d9-99cd-ef07da6d7264)

In this example, the texture selected is a color bar called "BaseObject_Colorful".

3.Compile the Customizable Object.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8fd4044c-e45f-4d6c-9042-27b46146fb48)

The resulting mesh with the new texture value.

## Objects with more than one material

The Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/BasicObject named "BaseObject_MoreMaterials"

In case a skeletal mesh used in a Customizable Object has more than one material, the Skeletal Mesh node will detect it and set its inner connections with its values. In this case, there must be one Material node for each material used. Any number of Material nodes can be connected from the Base Object node.

The following image shows the most basic example of this. A Customizable Object with a skeletal mesh with two materials.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/aad40d72-b8c3-44ef-bf23-af290d42a739)

Once the skeletal mesh is set in the Skeletal Mesh node, the node is updated with its material connections. In this case, there are two materials without any parameters

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/eaa44a31-ec5b-43e4-8839-3e0c0931263c)

The resulting mesh. Notice that the character now have eyelashes.