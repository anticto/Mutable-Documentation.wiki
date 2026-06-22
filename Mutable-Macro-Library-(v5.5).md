> [!WARNING]
> This page is for Mutable **v5.5**.

---

⚠️**EXPERIMENTAL**⚠️

# Overview
Mutable Macros are small graphs that support Mutable nodes. These graphs can be instantiated in any Customizable Object graph. The purpose of this new type of graph is to reduce the amount of repeated node patterns.

This feature is currently experimental, so expect limitations, bugs, and future API breakage.

## How to Use
There is a new asset in the Mutable section of the asset creator of the content browser, the **Customizable Object Macro Library**. A Macro Library is an asset that allows users to create, edit and organize Macros. In order to create a Mutable Macro, users will need to create an instance of this asset.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e41eb06c-9f6f-42e5-a578-8a789676e19a.png)

A Mutable Macro Library can be opened by double clicking the asset from the content browser. By doing so the Customizable Object Macro Library Editor will open.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/357bf39d-5ea1-4eb8-987a-c837288693fb.png)

1. Macro Creator (+): By clicking on this button a new macro will be created.
2. Macro Name: Determines the name of the Macro.
3. Macro Description: Allows the user to describe the macro functionality. This description will appear on hover a node that instantiates the macro.
4. Inputs (+): This section allows users to create the inputs of the macro.
5. Outputs (+):  This section allows users to create the outputs of the macro.

>[!NOTE]
>Inputs and Outputs are represented with pins. By clicking on the + button users will create new i/o variables. Once a variable has been created, users can set the name and the type of the variable.
>
><img width="700" alt="image" align="center" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/030bd3f1-2e63-4f9e-a751-844486a0978f.png">

6. Input Node: This node will show the pins of the input variables.
7. Output Node: This node will show the pins of the output variables

    <img width="400" alt="image" align="center" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/1d302e25-b307-4bd7-b9ee-4b3b2e1b71f2.png">

Users can instantiate a Mutable Macro in a Customizable Object graph using the new node Mutable Macro Instance. Users can specify a Macro Library asset and the Macro to instantiate in the Node’s details panel.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/7771ad9d-a7e0-4afb-bb2a-526563fd11f4.png)

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/0e1b5d8c-27ea-411f-89e1-4a86e4b84a96.png)

## What is supported
* Create Component Nodes.
* Create Child Object Nodes.
* Create Group Object Nodes.
* Create Mesh Section Nodes.
* Create Parameter Nodes.
* Usage of Modifier Nodes.
* Texture Operations.
* Nested Macros (Macros inside other Macros).



