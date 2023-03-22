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

Boolean Parameter

Int Parameter:
It's important to make sure that the desired option actually exists within the instance. Search existing parameters using the FindParameter node and then get the available option with GetIntParameterAvailableOption. Both nodes have the CustomizableObject as target, which can be accessed through the CustomizableObjectInstance.

Float Parameter

Color Parameter

Projector Parameter
![image](https://user-images.githubusercontent.com/7405808/226898959-d2f86fc4-59ac-4e50-b9a8-bbc667084829.png)

