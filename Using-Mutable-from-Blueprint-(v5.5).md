> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Using-Mutable-from-Blueprints).

---

## Creating a Customizable Character

Create a new blueprint with "actor" as parent class and open it. Alternatively, you can use a class/BP that has a skeletal mesh component.

<img width="450" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/836f67bd-1493-429b-84f4-f35ea3e1dbc3.png">

In the blueprint editor, select the Skeletal Mesh component and add a Customizable Skeletal component as a child. Name the Skeletal Mesh and the Customizable Skeletal components "Body" and "Body_CO" respectively.

<img width="450" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/b82c90ba-fb52-4b61-81e9-2acd240f9db9.png">
<img width="475" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6b898ecb-e9c7-416c-a30d-01364e684782.png">

Having selected the newly created component, go to the details panel and chose the instance to be used.

<img width="467" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/bbb8842d-35ad-407a-aff7-f2802f88cae7.png">

Set the component name of the Body. By doing this you will already see the body of the character in the BP's viewport.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e80c212a-99bb-4217-b78f-e1ba27cdd9b7.png)

To add another component for the head, add a new Skeletal Mesh component. It should be a child of the Body Skeletal Mesh component. Name it "Head".

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/c9a06592-40e2-4c5b-8c8c-102f666f6c82.png)

Create a new Customizable Skeletal component as child of the "Head" Skeletal Mesh component. Name it "Head_CO"

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/22a1107a-3079-40f2-90b5-206272b28147.png)

Select the "Head_CO" component and add the same instance that we added to the body component. Select the component name "Head".

<img width="650" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6d1d6ce8-8467-445a-b1bb-62f64290af69.png">

Now, you should be able to see your character completed:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6c5a2065-1cc6-4982-bb58-f04302d02e4d.png)

## Changing Parameters

Parameters are stored by instances and can be accessed or modified using the API nodes. Here are examples on how to set parameter values based on their type:

* Boolean Parameter:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265721-eef21473-6e6f-45ed-a41c-7b0995b6135a.png)


* Int Parameter:
It's important to make sure that the desired option actually exists within the instance. Search existing parameters using the FindParameter node and then get the available option with GetIntParameterAvailableOption. Both nodes have the CustomizableObject as target, which can be accessed through the CustomizableObjectInstance.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265767-af06ec05-a551-4ec4-8b6c-b8ce1ae5db8d.png)

* Float Parameter

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265800-53c9478d-80fc-4000-89b7-66c8ab13e379.png)

* Color Parameter

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265903-757fdbcb-b5dd-4f36-a497-a3a442e7b4f3.png)

* Projector Parameter

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/226898959-d2f86fc4-59ac-4e50-b9a8-bbc667084829.png)

## Update Instances
To apply recent changes in parameters, the instance needs to be updated. This can be achieved by adding an UpdateSkeletalMeshAsync node after one or more changes.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266144-70a6a47d-a91a-4e63-858c-ad043c863f15.png)

## Updated Delegate
Events can be registered to this delegate. The broadcasting will take place after the completion of the skeletal mesh update.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266371-fc4325a7-0c98-4823-8a36-36a578e72f0a.png)
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266406-06a96365-6781-44f2-8f84-4fbc63f9a61c.png)

## Parameter Information
Sometimes, additional information like the amount of parameters within an instance, their type or the name of an int parameter's option might come in handy. This information is kept in the source CustomizableObject, accessible through the instance, and can be retrieved using the following nodes:


* Get Parameter Count 
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266681-94d93812-856f-4c38-9242-8a80ca0b1d77.png)

* Get Parameter Name
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266720-3343edca-c868-4eca-90ec-9b0fd98bf603.png)

* Get Parameter Type by Name 
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266770-e1160e26-c52b-4e49-969b-ca5fa51fbfbf.png)

* Find Parameter
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266813-39533927-d4d1-40c3-a941-5a78fede9b73.png)

* Get Int Parameter Num Options 
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266870-c27b80d1-fb64-4c4f-95ed-c1e39ad69503.png)

* Get Int Parameter Available Option
<br>

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266921-4d1d84da-6928-49aa-845d-fe4070f3dcde.png)

## Changing States
States can also be queried and changed using the node API:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267119-7f3d618c-9b36-4be5-9c09-31b9d1cf18bb.png)
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267023-cf2c0dbc-311f-47d2-b8e5-c6c8014af130.png)

As when changing parameters, the instance needs to be updated with a UpdateSkeletalMeshAsync node after a State change.

## State Information
Information about the number and name of States a CustomizableObject has and the number and names of parameters in a State can be useful. This information is stored per CustomizableObject, accessible through a CustomizableObjectInstance and can be retrieved using the following nodes:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267235-ea5f0dfc-b1ab-4707-9299-4ca6934ac245.png)

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267316-251f8a6b-d6be-43f1-b036-7b48d3141a16.png)

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267269-4593f815-a185-4cc0-b91f-f3ff05ccc655.png)

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267354-36426846-52ae-4774-b7d1-e2c45825f8ae.png)

## Compiling a Customizable Object from a Blueprint or Code
<img width="450" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a7ff2e08-5797-4f7e-814f-e67f42d4aaa8.png">

A Customizable Object can be compiled from a Blueprint or Code using the function Compile. The parameters of this function are:
* **Customizable Object:** The customizable Object that is going to be compiled.
* **Compilation Parameters:** This is a structure that allows users define some parameters of the compilation.
    * **Skip if Compiled:** If this bool is set to true, the compilation will not occur if the Customizable Object is already compiled.
    * **Skip if Out of Date:** If this bool is set to true, the compilation will not occur if the Customizable Object or its contents are out of date (child Customizable Objects, Data Tables, referenced Materials...).
    * **Gather References:** If this bool is set to true, all asset references used in this Customizable Object will be stored in the object. Marks the Customizable Object as modified.
    * **Async:** If this bool is set to true, the Customizable Object will be compiled asynchronously. If is compiled synchronously and the Customizable Object is not ready the compilation will fail.
    * **Compile Only Selected Instance:** This is a pointer to a Customizable Object Instance asset. If this pointer is not null, only the options selected in the Customizable Object Instance will be compiled. This is useful because it will reduce the compilation time.
    * **Optimization Level:** This option determines if the Customizable Object will be compiled with optimizations or not. If the Optimization Level is set to "None" the compilation will be faster. However, the update of the skeletal mesh will be slower since the compilation will skip all the optimizations. If the Optimization Level is set to "Maximum" the compilation will take longer. However, the update of the skeletal mesh will be much more faster.
    * **Texture Compression:** There are three options:

      * **None:** The compilation will not use texture compression.
      * **Fast:** Use Mutable's fast low-quality compression.
      * **High Quality:** Use Unreal's highest quality compression which is 100x slower to compress.

    * **Callbacks:** Functions that will be called once the compilation has finished.

