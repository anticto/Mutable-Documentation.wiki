# UI Metadata
All parameter nodes and states have a section in common, the UI section. In this section users can specify extra information for each parameter and parameter option. This information is available In-Game using the Mutable API.

![image](https://github.com/user-attachments/assets/27ea3f04-75de-409b-aa2d-02fe33d1f830)

**Minimum & Maximum Values:** This two numerical options which allow to set a minimum and a maximum value to, for example, a scalar parameter.

**Editor Gameplay Tags:** This is an **Editor Only** variable, which means that it is no available in-game. It allows to add tags to parameters and parameter options. Then, from the **Preview Instance** tab, we can filter parameter options that contains any or all the specified tags.

<img width="571" alt="image" src="https://github.com/user-attachments/assets/3c327ead-a1e2-4f4e-9279-2dba16713e15">

**Object Friendly Name:**

**UI Section Name:**

**UI Order:**

**UI Thumbnail:**

**Editor UIThumbnail Object:**

**Extra Information:**

**Extra Assets:**

## UI Metadata API
![image](https://github.com/user-attachments/assets/dab8f698-5180-4a30-b763-412340627cd6)

## UI Metadata with Table Nodes
Parameters generated through a Table Node can have metadata too. This can be done by adding a new variable to the Data Table Structure of type **Mutable Param UI Metadata**. Then, from the Table Node Properties tab, we can specify which column of the Data Table will be used as UI Metadata for each parameter option.

<img width="473" alt="image" src="https://github.com/user-attachments/assets/7cd6e40a-ba43-4d44-94fd-6f9cca9aaff3">

## Example of Usage
