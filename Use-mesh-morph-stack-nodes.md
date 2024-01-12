## Overview

This article shows two examples of how to use properly the mesh morph stack nodes and avoid a source graph with unwieldy amounts of Mesh Morph nodes. The first example explains how to set a mesh morph stack definition and how to apply it to a skeletal node using a mesh morph stack application. The second example explains how a mesh morph stack definition can be applied to more than one mesh using export and import nodes.

## Define and apply a mesh morph stack node

This example explains how to apply more than one morph target to the skeletal mesh of our character.

### Assets required

* One skeletal mesh of the character with more than one morph target.
* One material asset or material instance of a base character.
The assets used in this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/HowTo/MeshMorphStackNodes

### Steps

1. The first step is to create a basic [Customizable Object](Create-a-basic-Customizable-Object) asset with the Base Object, the Material, and the Skeletal Mesh. Link all the connections.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f71475e1-9664-43ff-9eae-3c99e4e66335)

In this example, the Customizable Object asset is named "CustomizableObject_MorphStackNodes", the Reference Skeletal is "BaseObject_MorphStackNodes", the Material is called “BaseMaterial_MorphStackNodes” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. Now that the customizable object has been set up, remove the link between the Skeletal Mesh and the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/4a30cd24-9397-46e2-b3c6-b658101a735f)

3. Create a Mesh Morph Stack Definition node and link the Skeletal Mesh node to it. All the morph targets of the Skeletal Mesh should appear in the Mesh Morph Stack Definition node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81c0e338-b1ef-4d6b-af81-1c9b1cb15cbc)

4. Create and link a Float Node for each morph target that needs to be modified. The morph target without a float node linked to them will remain unaltered in the final mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e085c897-8e99-4513-bb41-d4677e662386)

In this example a float parameter with the parameter name "Fat" will be created and linked to the "fat" morph target. Another float parameter with the parameter name "Jowl" will be created and linked to the "jowl" morph target. And finally, a float constant with value 0.5 will be created and linked to the "Head_eggShape" morph target.

5. Create a Mesh Morph Stack Application node and link the Skeletal Mesh and the Mesh Morph Stack Definition nodes to it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/81cd8fc3-ac99-4521-bde5-5262e29882ba)

6. Link the Mesh Morph Stack Application node to the Material node. Check that the source Source Graph looks like the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d3a722a0-90d3-4957-9e62-073d5eb51476)

7. Compile. Two sliders with the morph targe names should appear in the Preview Instance Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a43584f1-f22b-40a7-8821-0d98408242c0)

Move the slider and get different combinations of the body or jowl shape.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/754c2fc0-c056-4bcf-94bf-1e957111155e)

## Using the stack definition of a skeletal mesh into another skeletal mesh

In this example, a jacket will be applied to the customizable object of the last example.

### Assets required

* One skeletal mesh of a jacket with morph targets. These morph targets should be present in the skeletal mesh of the character.
* One material asset or material instance for the jacket.

### Steps

1. Create an *Export Stack Pin* node and link the Mesh Morph Stack Definition node to it.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5c535e3c-5e27-458e-a5f5-b77422e39321)

Set the name of the Export Stack Pin.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0273f6ac-72fc-4c11-ae1d-88616044df57)

In this example the name will be "CharacterMorphs"

2. Create one Skeletal Mesh node and one Material node and link them together. Then link the Material it to the Base Object node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d1e591f9-b041-4307-98dc-d731e9e782b6)

The skeletal mesh used is "ShirtObject_MorphStackNodes" and the material used "ShirtMaterial_MorphStackNodes"

3. Create and link a Mesh Morph Stack Application node between the Skeletal Mesh node and the Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ed3fffd6-bd81-4878-9cf3-26f0f47fc50c)

4. Create an Import Stack Pin node and link it to the Mesh Morph Stack Application node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/d85d6df5-1867-4db7-9830-6e34b209ebd4)

Select the needed Customizable Object in the first combo box of the Import Stack Pin node. The Customizable Object is the one where the Export Stack Pin has been created.
Once the Customizable Object has been selected, a new combobox will appear. Select the needed Export Stack Pin.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/53dcd1e4-ebe0-4999-b398-24f9ca432942)

The name of the Customizable Object is "CustomizableObject_MorphStackNodes". The name of the Export Stack Pin in "CharacterMorphs"

The Mesh Morph Stack Application node will only modify morphs of the shirt that have the same name as one of the character's morph.

5. Compile. Move the slider with name fat. The shirt and the body should change their shapes.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a6228663-f258-47d9-b37b-4102c6880c99)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9e71e7ec-c7d2-4b37-8371-8dba08a78ac2)




























































