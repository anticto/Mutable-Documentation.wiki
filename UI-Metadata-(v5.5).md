> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](UI-Metadata).

---

# UI Metadata
All parameter nodes and states have a section in common, the UI section. In this section, users can specify extra information for each parameter and parameter option. This information is available in-game. UI metadata is commonly used to help generate the in-game UI.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/27ea3f04-75de-409b-aa2d-02fe33d1f830.png)

* **Minimum & Maximum Values:** This two numerical options can store scalar values.

* **Editor Gameplay Tags:** This is an **Editor Only** variable, which means that it is no available in-game. It allows to add tags to parameters and parameter options. Then, from the **Preview Instance** tab, we can filter parameter options that contains any or all the specified tags.

  <img width="571" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/3c327ead-a1e2-4f4e-9279-2dba16713e15.png">

* **Object Friendly & UI Section Names:** These two options can store string values.

* **UI Order:** This option can store an integer value.

* **UI Thumbnail:** This option can store a UTexture2D

* **Editor UIThumbnail Object:** This is also an **Editor Only** variable. It is used to set a thumbnail to a parameter option in the **Instance Properties** tab when **UI Thumbnails* option is checked. This can be any type of asset that has a UE thumbnail. 

  <img width="571" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/22b6cf59-ba41-4445-b19e-a4b63e4bdb7e.png">

* **Extra Information:** This option is a Map that allows to add extra String information with a specifier.

  ![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/d0a54f1e-d579-485e-ad22-e0fd8b937337.png)

* **Extra Assets:** This option is similar to the previous one but, it allows to add extra asset information with a specifier.

  ![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6f49f86f-334b-4b4a-870e-77df9282e23d.png)

## UI Metadata API
The UI Metadata is stored inside the CO. Users can access it using the following methods:
* _GetParameterUIMetadata:_ This method returns the UI Metadata of the specified parameter.
* _GetIntParameterOptionUIMetadata:_ This method returns the UI Metadata of the specified parameter option.
* _GetStateUIMetadata:_ This method returns the UI Metadata of the specified state.

  <img width="700" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/dab8f698-5180-4a30-b763-412340627cd6.png">

## UI Metadata with Table Nodes
Parameters generated through a Table Node can have metadata too. This can be done by adding a new variable to the Data Table Structure of type **Mutable Param UI Metadata**. Then, from the Table Node Properties tab, we can specify which column of the Data Table will be used as UI Metadata for each parameter option.

<img width="550" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/7cd6e40a-ba43-4d44-94fd-6f9cca9aaff3.png">

## Example of Usage
The perfect example to see how the UI Metadata works is the "Preview Instance" tab of the Customizable Object and Customizable Object Instance Editors.

In the editor, users can set the **Maximum Value** and **Minimum Value** options to determine the boundaries of the float parameters. In the following example, the value of the middle point changes depending on the Maximum and Minimum values.

<img width="1000" alt="FloatValue" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8ea9c5a8-3bed-42c9-8682-a6e2216e3232.png"> 

Users can organize the parameters of the **Preview Instance** tab specify a _UI Section_ for each parameter. After recompile the Customizable Object and  checking the **UI Sections** option of the **Preview Instance** all the parameters will be organized in their corresponding sections. Parameters that do not have a section specified will go to a section called "Miscellaneous".

<img width="550" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/47523efd-6737-4451-82bb-a22b1876f19c.png">

Another way to organize the parameter of the **Preview Instance** is setting a value to the _UI Order_ option. This setting organizes parameters by this value from low to high. 

As we have seen, if users specify a Texture to the _UI Thumbnail_ option or an UAsset to the _UI Thumbnail Editor_ option, each parameter option will have a thumbnail next to the option name.
> If there is a value in both options, the thumbnail that is shown is the Texture2D set to the _UI Thumbnail_ option.

Finally, the Editor UI also have an example of how to use the _Extra Assets_ map. If users add a new map entrance to a float parameter with the **Key** _"SliderImage"_ and a UTexture2D asset, the slider of the float parameter will set that texture as the widget's background.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e7d760e9-3bf4-49ce-8028-46fa7bd4979e.png) 
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/7454cdc9-65e9-45e4-aa05-712ca35a2526.png)

  