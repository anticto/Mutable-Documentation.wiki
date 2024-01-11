## Overview
This page features the creation of a [Customizable Object](Create-a-basic-Customizable-Object) with two child objects (two pieces of cloth) enclosed by a Group node that allows choosing the way of enabling or disabling each one of them. Each child asset exemplifies a different way to create objects’ hierarchies: the first one is a child that uses the same parent’s material through nodes that permits the modification of some textures, and the second one, uses its own independent material. In both examples, the pieces of clothes are two different types of trousers.

We recommend visiting the [[ Basic Concepts | Basic-Concepts ]] page before start creating any Customizable Object.

## Add a child object using its parent’s material

In this first example, the cloth piece proposed is a pair of officer trousers. This child object is sharing the same material as the parent’s through an Extend Material node which allows the modification of the parent material’s parameters by connecting its slots to new textures.

The resulting Customizable Object of this example can be found in the [Legacy Village Demo](https://github.com/anticto/UnrealEngine-Backports/releases/tag/5.2-MutableBackport-2023-09-a) in Content/Examples/HowTo/ClothPieces named "ClothPieces"

### Assets required

* One material asset or material instance of a character with two parameters (color and normal)
* One skeletal mesh of the character with the previous material applied (two parameters)
* One skeletal mesh of a pair of trousers (that fits the character) without any material applied (Piece 1)
* One color and one normal texture asset of the Piece 1

The assets used in this example can be found in the [Village Demo](https://github.com/anticto/examples/index.html#village-demo) in Content/HowTo/ClothPieces

A parent material's number of parameters define the number of modifiable slots that a child object, sharing the same material, would inherit.

### Steps

1. The first step is to create a basic [Customizable Object](https://github.com/anticto/Mutable-Documentation/create-a-basic-customizable-object/index.html) asset with a Base Object, a Material, and a Skeletal Mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/06f51109-773f-45bf-837e-468761e8d4be)

In this example, the Customizable Object asset is named "Cloth Pieces", the Reference Skeletal is "ClothPieces_BaseBody", the Material is called “ClothPieces_M” and the Skeletal Mesh is the same as the Reference Skeletal’s one.

2. From the Base Object's "Children" connection, drag and drop to create a [Group](https://github.com/anticto/Mutable-Documentation/nodes/object-group/index.html) node. This node is created to enclose one or more child assets.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/56941cb5-4279-4097-bb16-8b38945bd58b)

3. In the Group Name sub-tab of the Graph Node Properties tab, write a name for the node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ac3f14ff-f0ea-459a-b954-c74bcd6f5321)

In this case, the Group is named “Trousers”.

Choose the type of group preferred in the Group Type sub-tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/eae22713-939e-498e-9182-00f12f4f7510)

In this example, the type selected is “At least one Option”, which creates a drop-down menu of choices in which, at least, one option must be enabled.

4. In this step, the first Child Object (Piece 1) is created. Click and drag from the “Objects” connection of the Group node to create a [Child Object](https://github.com/anticto/Mutable-Documentation/nodes/child-object/index.html) node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/feb312bb-2860-4faf-b678-354f16be61fa)

5. At the Graph Node Properties tab, write a name in the Object Name sub-tab. Leave the other sub-tabs as default.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9ca2d915-0cc6-4271-bc46-a0c24de8ee27)

In this example, the first Child Object node is named “Officer”.

6. As the objective of this example is to create a child object that shares the same material as the parent, the node [Extend Material](https://github.com/anticto/Mutable-Documentation/nodes/extend-material/index.html) is the one needed. From the “Lod 0” connection of the Child Object node create an Extend Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/dbfbfc38-46ac-4310-b247-16de9809e96a)

7. With the Extend Material node selected, in the Graph Node Properties tab, set the parent’s material on the Parent sub-tab. Now, the parent’s material is applied to the Child Object as well, so the same slots should have appeared on this node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b1d4ea82-8f86-4cf5-b8d7-99a443dc8176)

8. Create a [Skeletal Mesh](https://github.com/anticto/Mutable-Documentation/nodes/skeletal-mesh/index.html) node. On this node, the trousers mesh asset has to be set up.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/936d46c1-bbaa-4e1e-acc8-4a3b5445b58f)

9. Select the trousers' mesh at the Skeletal Mesh sub-tab of the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/30e4bcf5-c59f-4c30-9d80-729409c162bf)

Link the “Unnamed Material Mesh” connection of the new Skeletal Mesh node to the “Add Mesh” one of the Extend Material node, at the Source Graph tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8464fe75-c020-4d36-bb75-950eac27f017)

10. As this child object’s mesh has its own color and normal texture, both textures should be connected to the slots that the Extend Material node has inherited from its parent. Here, the base diffuse texture of the trousers should be connected. Add a Texture node and link its connection “Image” to the “Base Color” one of the Extend Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b5569523-7edc-4a77-88fc-18b11adf6b76)

11. With the Texture node selected, choose the piece of cloth's color texture in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/42654c11-14d9-4a12-b8ff-26d058c63ae0)

In this example, the texture used is “ClothPieces_TrousersOfficier_D”.

12. Add a new Texture node from the “Normal” connection of the Extend Material node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/33d16ed1-5d5d-4455-8126-83588f1de776)

13. Select the trousers' corresponding normal map texture in the Graph Node Properties tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f95cea2c-ead4-48f0-825b-e92e6a58f519)

In this example, the texture used is “ClothPieces_TrousersOfficier_N”.

14. The first child object (Piece 1) is already created. Check if the Source Graph looks similar to this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/fdee001b-5f74-4f3c-bfde-6e35f6cee7db)

15. Compile. In the Preview Instance Properties tab, a drop-down menu called “Trousers” should appear with only one choice, the first pair of trousers.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0f2d5b47-58ec-4fdd-82c1-67e636a32456)

At the Preview Instance Viewport tab, the character should look similar to the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/accc3537-5552-4cb3-84a1-8a915e71374a)

## Add a child object using its own material

This second and last example is an evolution of the first one in which another child object is added, but, in this case, the material used is a different and independent one that includes its own color and normal texture.

### Assets required

* A different skeletal mesh of a pair of trousers (that fits de character) without any material applied (Piece 2)

One material asset or material instance for Piece 2 without any parameters but that includes color and normal textures

### Steps

1. In this step, the second child object (Piece 2) is to be created. This object is not using its parent’s material but its own one. From the Group node’s connection “Objects”, create a second Child Object node.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/06d76333-0b48-493c-85cc-e6db64a490e4)

2. Select the new Child Object and name it on the Graph Node Properties.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/1e050305-a674-4523-9dec-745e72b9c64e)

In this example, the second Child Object node is named “Pirate”.

3. From the “LOD 0” connection of the second Child Object node, create a Material node. This node is used to add a new material.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a18f9be2-c6fe-4dea-8cdd-42ea43332dcd)

4. Select the new Material node and, at the Graph Node Properties tab, select the second pair of trousers corresponding material in the Material sub-tab. This material is the one prepared beforehand which already includes the textures of color and normal map for this second child object but without any parameter slot.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5c0edd11-e3bd-4e27-ac3d-66f37e9258e8)

In this example, the material used is “ClothPieces_TrousersPirate_M”.

5. Then, create a Skeletal Mesh node. In the Graph Node Properties tab, select the second trousers' mesh.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a9174073-3a5a-484c-9f5a-6e17dfbef3ae)

In this example, the mesh used is “ClothPieces_TrousersPirate”.

Link the two purple “Mesh” connections of the Skeletal Mesh node and the Material one at the Source Graph tab.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/14f5787c-914e-4b1a-8d0d-f49d2e8648d7)

6. Verify that the nodes’ connections at the Source Graph tab are similar to the image below.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ce841d73-28af-44b7-98f3-ac3708d20a8a)

7. Compile. Check that when unfolding the drop-down menu, two choices appear. Select each choice and verify that they are displayed on the character. The result should be like this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/41e366e6-a7dd-4b05-86f1-9ebb4715d85e)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c8e07512-92dd-426a-9279-9ae4a873942d)
