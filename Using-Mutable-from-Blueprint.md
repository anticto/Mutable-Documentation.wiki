## Creating a Customizable Character

Create a new blueprint with "character" as parent class and open it. Alternatively, you can use a class/BP that has a skeletal mesh component.

![image](https://user-images.githubusercontent.com/7405808/226898621-f1670d71-6090-4d30-adcc-a3db6d93f84e.png)

In the blueprint editor, select the Mesh component and add a CustomizableSkeletal component as a child.

![image](https://user-images.githubusercontent.com/7405808/226898663-a41f5e86-70ea-438c-85b0-f19a1812b01f.png)

Having selected the newly created component, go to the details panel and chose the instance to be used.

![image](https://user-images.githubusercontent.com/7405808/226898712-ad07442f-ecb7-4b3f-a1a0-65350ac80daa.png)

The reference mesh or the custom mesh, if generated, will show up in the viewport.

![image](https://user-images.githubusercontent.com/7405808/226898768-0cce45be-83b5-4979-8895-a2e82f96857c.png)

## Changing Parameters

Parameters are stored by instances and can be accessed or modified using the API nodes. Here are examples on how to set parameter values based on their type:

* Boolean Parameter:

![image](https://user-images.githubusercontent.com/7405808/227265721-eef21473-6e6f-45ed-a41c-7b0995b6135a.png)


* Int Parameter:
It's important to make sure that the desired option actually exists within the instance. Search existing parameters using the FindParameter node and then get the available option with GetIntParameterAvailableOption. Both nodes have the CustomizableObject as target, which can be accessed through the CustomizableObjectInstance.

![image](https://user-images.githubusercontent.com/7405808/227265767-af06ec05-a551-4ec4-8b6c-b8ce1ae5db8d.png)

* Float Parameter

![image](https://user-images.githubusercontent.com/7405808/227265800-53c9478d-80fc-4000-89b7-66c8ab13e379.png)

* Color Parameter

![image](https://user-images.githubusercontent.com/7405808/227265903-757fdbcb-b5dd-4f36-a497-a3a442e7b4f3.png)

* Projector Parameter

![image](https://user-images.githubusercontent.com/7405808/226898959-d2f86fc4-59ac-4e50-b9a8-bbc667084829.png)

## Update Instances
To apply recent changes in parameters, the instance needs to be updated. This can be achieved by adding an UpdateSkeletalMeshAsync node after one or more changes.

![image](https://user-images.githubusercontent.com/7405808/227266144-70a6a47d-a91a-4e63-858c-ad043c863f15.png)

## Updated Delegate
Events can be registered to this delegate. The broadcasting will take place after the completion of the skeletal mesh update.

![image](https://user-images.githubusercontent.com/7405808/227266371-fc4325a7-0c98-4823-8a36-36a578e72f0a.png)
![image](https://user-images.githubusercontent.com/7405808/227266406-06a96365-6781-44f2-8f84-4fbc63f9a61c.png)

## Parameter Information
Sometimes, additional information like the amount of parameters within an instance, their type or the name of an int parameter's option might come in handy. This information is kept in the source CustomizableObject, accessible through the instance, and can be retrieved using the following nodes:


* Get Parameter Count 
![image](https://user-images.githubusercontent.com/7405808/227266681-94d93812-856f-4c38-9242-8a80ca0b1d77.png)

* Get Parameter Name
![image](https://user-images.githubusercontent.com/7405808/227266720-3343edca-c868-4eca-90ec-9b0fd98bf603.png)

* Get Parameter Type by Name 
![image](https://user-images.githubusercontent.com/7405808/227266770-e1160e26-c52b-4e49-969b-ca5fa51fbfbf.png)

* Find Parameter
![image](https://user-images.githubusercontent.com/7405808/227266813-39533927-d4d1-40c3-a941-5a78fede9b73.png)

* Get Int Parameter Num Options 
![image](https://user-images.githubusercontent.com/7405808/227266870-c27b80d1-fb64-4c4f-95ed-c1e39ad69503.png)

* Get Int Parameter Available Option
![image](https://user-images.githubusercontent.com/7405808/227266921-4d1d84da-6928-49aa-845d-fe4070f3dcde.png)

## Changing States
[States](https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/states/) can also be queried and changed using the node API:

![image](https://user-images.githubusercontent.com/7405808/227267119-7f3d618c-9b36-4be5-9c09-31b9d1cf18bb.png)
![image](https://user-images.githubusercontent.com/7405808/227267023-cf2c0dbc-311f-47d2-b8e5-c6c8014af130.png)

As when changing parameters, the instance needs to be updated with a UpdateSkeletalMeshAsync node after a State change.

## State Information
Information about the number and name of States a CustomizableObject has and the number and names of parameters in a State can be useful. This information is stored per CustomizableObject, accessible through a CustomizableObjectInstance and can be retrieved using the following nodes:
![image](https://user-images.githubusercontent.com/7405808/227267235-ea5f0dfc-b1ab-4707-9299-4ca6934ac245.png)
![image](https://user-images.githubusercontent.com/7405808/227267316-251f8a6b-d6be-43f1-b036-7b48d3141a16.png)
![image](https://user-images.githubusercontent.com/7405808/227267269-4593f815-a185-4cc0-b91f-f3ff05ccc655.png)
![image](https://user-images.githubusercontent.com/7405808/227267354-36426846-52ae-4774-b7d1-e2c45825f8ae.png)
