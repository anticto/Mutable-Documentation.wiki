## Overview

This article explains the steps to go from an existing Customizable Object to a playing character that can be modified with an interface automatically generated from the object data. The article covers the following chapters:

* **[[#create-states|Create States:]]:** Create an configure the multiple States.
* **[[#create-data|Set UI data:]]** Add metadata to Customizable Objects to automatically create an UI.
* **[[#access-data|Access the UI data:]]** Read the UI metadata of a Customizable Object to adapt widgets to the character parameters.

(WARNING) We recommend visiting the [[mutable/unreal-engine-4/user-documentation/basic-concepts/ | Basic Concepts ]] and [[mutable/unreal-engine-4/user-documentation/states/ | States]] pages before start creating any State.

# Create States{anchor #create-states}
This chapter covers the creation and configuration of two States: one in-game State and one edition State.

(NOTE) The resulting Customizable Object of this example can be found in the [[mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/DataDrivenUI// named "DataDrivenUICharacter".

## Assets required
* A Customizable Object with at least one **Group Object Node** in the hierarchy

(NOTE) The asset used in this step can be found in the [[ mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/RemoveUnseen// named "RemoveUnseen" together with the assets that create it.

## Steps
1) The first step is to create the States at the Customizable Object where they are most relevant. Add two States for the Base Object, at the **node properties States** array.

![image](https://user-images.githubusercontent.com/7405808/227285591-73eba5e5-0a44-4d55-83b0-96014bff9e99.png)

>In this example, the **Customizable Object** has been renamed "Data Driven UI Character"

---
2) The second step is to create an in-game state to use in situations where there's no plan on changing properties fast. Name the first state created, and make sure the options "Don not compress Runtime Textures" and "Build Only First LOD" are **off**.

![image](https://user-images.githubusercontent.com/7405808/227285655-54549710-da74-4c6c-8f38-b8c3e65b624d.png)

>In this example, the **State** has been named "InGame"

---
3) The third step is to create a state to use in a character edition lobby, where many parameter changes are expected. Name the second state created, and make sure the options "Don't compress Runtime Textures" and "Build Only First LOD" are **on**.

![image](https://user-images.githubusercontent.com/7405808/227285730-be921ac7-5ec1-4c30-b786-e16189cede9b.png)

>In this example, the **State** has been named "Clothing"

---
4) To finish the edition State, add the parameters which are important to this State. To do so, add as many properties as needed in the **Runtime Parameters** array. For this guide we are going to add all the clothing parameters.

![image](https://user-images.githubusercontent.com/7405808/227285753-eca102b8-fb0c-4e36-9460-4d55a912e07d.png)

>In this example, we need three parameters, named "Boots", "Trousers" and "Shirt". Because the Group Type is of type **Toggle**, it defines an independent parameter for each of its child objects. In the example, as we want to use all of the objects, we add all three parameters (one from each child). ![image](https://user-images.githubusercontent.com/7405808/227285833-971adcca-6deb-4285-bcb0-d2a732e1d972.png)![image](https://user-images.githubusercontent.com/7405808/227285869-3ad4ef40-f307-4520-9654-c8a686bb0ae1.png)

(WARNING) When the parameter comes from a Group Object with the Group Type of types **Toggle**, the parameter name is the Object Name of each Child Object. ![image](https://user-images.githubusercontent.com/7405808/227285900-b46fae82-c262-4cf1-a0c8-d8196e41f8d6.png)

(WARNING) When the parameter comes from a Group Object with the Group Type of types **At least one Option** or **One or None**, the name of this parameter is the **Group Name** of that Group Object. ![image](https://user-images.githubusercontent.com/7405808/227285944-b9a9c995-8b70-4122-80d2-54cb7d1be542.png)

(WARNING) When the parameter comes from a Parameter Node, the parameter name is the **Parameter Name** from that Parameter Node. ![image](https://user-images.githubusercontent.com/7405808/227285985-ace7d61f-cf57-4f6c-b868-a64027fcd0df.png)

---
## Result
This is now a Customizable Object with correctly set States, ready to use under two different conditions by enabling one of its States. It is ready for a game, but contains no interface information to automatically generate one.

# Set UI data{anchor #create-data}
This chapter covers the addition of metadata to Customizable Objects to automatically create an UI.

(NOTE) The resulting Customizable Object of this example can be found in the [[mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/DataDrivenUI// named "DataDrivenUICharacter".

## Assets required
*  One icon image asset for every toggle parameter.

(NOTE) The assets used in this step can be found in the [[ mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/DataDrivenUI//.

---
## Steps
1) Choose a thumbnail image for each toggle parameter. In each **Child Object Node** of the group, inside the **Parameter UI Metadata** node property, set each chosen image asset as the **UIThumbnail** property.
![image](https://user-images.githubusercontent.com/7405808/227286049-cb7f3d1d-8a43-4121-bba8-8960345582c7.png)

> In this example, the "Shirt" child object is given the "DDUI_Shirt" image.
![image](https://user-images.githubusercontent.com/7405808/227286102-7615e0f4-033c-441f-ba24-1be30cfa8065.png)

> In this example, the "Trousers" child object is given the "DDUI_Trousers" image.
![image](https://user-images.githubusercontent.com/7405808/227286142-cc1e6beb-a6f2-472f-a98a-6a5e5d740d4a.png)


> In this example, the "Boots" child object is given the "DDUI_Boots" image.

---
## Result
This is now a Customizable Object with UI metadata set, ready to be used by the game in any way it sees fit when generating the UI.

= Access UI data{anchor #access-data}
This chapter covers how to read the UI metadata of a Customizable Object to adapt widgets to the character parameters. It includes the usage of the Customizable Object UI metadata to automatically generate an interface that allows the modification of the character and reads the character State to determine what are the parameter values when it's created.

(WARNING) This tutorial does not cover how to create a playable character, a level or how to setup a basic widget. Those are, however, provided, as mentioned at the Assets Required section. How to create a character from a [[mutable/unreal-engine-4/user-documentation/basic-concepts/#customizable-object-instance|Customizable Object Instance]] of the Customizable Object that has been made in the previous steps can be done following [[mutable/unreal-engine-4/technical/#create-character| these steps]].

(NOTE) The resulting widgets of this example can be found in the [[mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/DataDrivenUI//. The widgets final configurations are "DDUI_Container_Final" and "DDUI_Toggle_Final", and the level final configuration is "DataDrivenUI_Level".


## Assets required
* A level to play in
* A Customizable Object Instance as playing character
* A user interface container widget
* A user interface toggle button widget

(NOTE) The assets used in this step can be found in the [[ mutable/unreal-engine-4/examples/#village-demo | Village Demo ]] in //Content/HowTo/DataDrivenUI//. The widgets initial configurations are "DDUI_Container_Initial" and "DDUI_Toggle_Initial", and are referred to as **container widget** and **button widget** respectively in the following steps. The level initial configuration is "DataDrivenUI_Level_Initial", and is referred to as **level**.

---
## Steps
1) The first step is to prepare the container widget to know what instance is it working with. To do so, go to the container widget graph and add a variable of the type **Customizable Object Instance reference**.

![image](https://user-images.githubusercontent.com/7405808/227286191-38220d88-19b7-4f59-89b9-aa2ccd51f3d5.png)

>In this example, the variable name is "CustomizableObjectInstance"

2) Then, expose that variable on spawn, as it is going to be used when constructing the widget. To do so, make sure the toggle buttons **Instance Editable** and **Expose on Spawn** of the instance variable are set to **on**.

![image](https://user-images.githubusercontent.com/7405808/227286230-1c254097-0b13-49f4-916e-0cb8a8ce8cd4.png)

3) Now, when the container widget is constructed, get all the parameters for the current State. To do so, access the current State and get its parameter count.

![image](https://user-images.githubusercontent.com/7405808/227286285-8d82e186-b0bb-4bfb-986a-5a8cfcbc5a46.png)

4) For each parameter, get its name, and from the name, the parameter data.

![image](https://user-images.githubusercontent.com/7405808/227286352-5863994b-3c0b-4eb3-afd4-5f6430c05def.png)

5) From the parameter data, get access to the name, type and the UI metadata.

![image](https://user-images.githubusercontent.com/7405808/227286470-b0a37835-c4ce-466e-998e-85ad5339f1e7.png)

6) From the type of parameter, decide what to do. In this case boolean parameters are going to create button widgets

![image](https://user-images.githubusercontent.com/7405808/227286544-2f82683e-24cc-46b8-b354-5a2f6ba3f2ca.png)

7) To give the button some content, it needs to know what it represents. To do so, the first step is to store that information, so go to the button widget graph and add one variable of type **string** for the parameter name and another of type **Customizable Object Instance reference**.

![image](https://user-images.githubusercontent.com/7405808/227286672-9b3475c2-da3c-4d5f-8079-e356ec3402e5.png)

> In this example, the parameter name is stored in a string variable named "Parmeter", and the instance in a variable named "CustomizableObjectInstance".

8) Then, expose both variables on spawn, as they are going to be used when constructing the widget. To do so, make sure the toggle buttons **Instance Editable** and **Expose on Spawn** of the instance variables are set to **on**.

![image](https://user-images.githubusercontent.com/7405808/227286733-2fd07146-c5d8-42d2-9229-0f692da66c6c.png)

9) To create the widget in a configuration consistent with the current value of the parameter, we have to read its current value. As it's a boolean parameter, use the bool value to set the button State.

![image](https://user-images.githubusercontent.com/7405808/227286790-ad5f1a70-67ea-42fb-9cde-30d60f375605.png)

10) To make the widget use the icon provided, read its value from the UI metadata, then load the resource and set the button icon to that texture.

![image](https://user-images.githubusercontent.com/7405808/227286844-1b99759d-c18b-4ef1-a1bf-043e6418acfa.png)

11) And to complete the button widget, give it functionality. First, go to the button widget designer and enable the "On Check State Changed" event.

![image](https://user-images.githubusercontent.com/7405808/227286882-3d85dfe3-0868-46be-83d5-96f72596070d.png)

12) Then, back to the button widget graph, set the parameter to the value of the button, and update the instance to reflect the changes.

![image](https://user-images.githubusercontent.com/7405808/227286911-77d96e39-b4d6-430b-9116-66001fd50119.png)

13) The button has to know what is modifying to actually work, so go back to the container widget blueprint, refresh the button widget spawn node, and connect the new input pins to the relevant data.

![image](https://user-images.githubusercontent.com/7405808/227286946-59b4e90f-a21d-4b46-bf78-a6d12d90a70e.png)

14) Now, to be able to give the actual instance reference to the container widget, go to the level blueprint and refresh the node "Create DDUI Container Initial Widget".

![image](https://user-images.githubusercontent.com/7405808/227287003-a917672a-7f21-4964-8446-603c52dd9bbb.png)

15) With the constructor input pin exposed, it's time to connect to it the Customizable Object Instance reference that the menu is going to modify.

![image](https://user-images.githubusercontent.com/7405808/227287072-c27767c2-cfd9-48a9-a868-0fd7b6780a0f.png)

>In this simple example, we are interested in modifying the player character, so we first get the Customizable Skeletal Component of the player and then retrieve the Customizable Object Instance reference from it.
(WARNING) You can have the Customizable Object instance reference stored in a more direct or more sophisticated way in your game, it's not necessary to extract it every time from a customizable skeletal component. For example, it can exist before a skeletal component and be used to construct both the customizable skeletal component and the menu that modifies it.

16) When the container widget, we also want to set the instance to a State in which it will update the relevant parameters faster. In this example, do so by setting its State from the level.

![image](https://user-images.githubusercontent.com/7405808/227287153-011f487b-77c1-42fa-8488-635bb3097ae6.png)

>In this example, the "Clothing" State is the most appropriate, as it's what the widget spawned after it will modify. The State name is verbatim the defined in the States property of the base object node of the modified customizable instance. We have changed the State before the widget is created so the widget can use the node "Get Current State" to know what it's modifying, but you could organize it however fits your project.

17) And when the container widget is destroyed, re-set the State to the playing mode.

![image](https://user-images.githubusercontent.com/7405808/227287222-549cc54c-995b-4de5-a399-ed2af6affba6.png)

>In this example, the playing State name is "InGame".

---
## Result
This is now a playable Customizable Object character in a level with an automatically generated UI that allows to change its parameters at runtime.

---
# Permission to use the DemoUI in your game

(NOTE) The fully fledged UI widgets and blueprints provided as example with the demos is free for you to copy and use for any purpose, including commercial purposes and/or further customize it to fit your needs. This applies to all the widgets and assets found inside the mutable plugin content path: //Content/UI/DynamicallyGeneratedGUI_DGGUI//.