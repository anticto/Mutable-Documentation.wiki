## Creating a Customizable Object Instance

As seen in [Basic Concepts](Basic-Concepts), a Customizable Object Instance references a Customizable Object plus a set of parameter values. To create one, right click on an already existing Customizable Object and select Create New Instance.

![img](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/af4df69a-abd7-4c3e-8d97-62e451c6be4d.png)


## Creating a Customizable Actor

Once you have a Customizable Object Instance, create a new Actor Blueprint open it.

<img width="450" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/836f67bd-1493-429b-84f4-f35ea3e1dbc3.png">

In the Blueprint Editor, create a Skeletal Component and add a Customizable Skeletal Component as a child.

<img width="450" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/b82c90ba-fb52-4b61-81e9-2acd240f9db9.png">
<img width="475" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6b898ecb-e9c7-416c-a30d-01364e684782.png">

Once created, select the Cusotmizable Skeletal Component, go to the details panel and chose the Customizable Object Instance to be used.

<img width="467" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/bbb8842d-35ad-407a-aff7-f2802f88cae7.png">

Also specify, with the Component Name, which [Skeletal Mesh Component](Skeletal-Mesh-Component) to use.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e80c212a-99bb-4217-b78f-e1ba27cdd9b7.png)

Add as many Skeletal Mesh Components as customization will require.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/22a1107a-3079-40f2-90b5-206272b28147.png)

If setup correctly, in the Viewport you will se an already customized Actor.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6c5a2065-1cc6-4982-bb58-f04302d02e4d.png)


## Changing Parameters

At any time, you can change the parameters of a Customizable Object Instance. This change will not take effect until an Update is requested.

Boolean Parameter:
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265721-eef21473-6e6f-45ed-a41c-7b0995b6135a.png)

Enum Parameter:
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265767-af06ec05-a551-4ec4-8b6c-b8ce1ae5db8d.png)

Float Parameter:
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265800-53c9478d-80fc-4000-89b7-66c8ab13e379.png)

Color Parameter:
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227265903-757fdbcb-b5dd-4f36-a497-a3a442e7b4f3.png)


## Changing State

In addition to changing parameters, you can also change the [State](States).

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227267023-cf2c0dbc-311f-47d2-b8e5-c6c8014af130.png)


## Updating an Instance
Once all parameters are set, to apply them you need to request an Update. Updates are always asynchronous, so expect some delay before seeing the resulting customizations.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266144-70a6a47d-a91a-4e63-858c-ad043c863f15.png)


## Updated Delegate
Since the Updates are asynchronous, Mutable provides two ways to know when an update has finished.

By calling specialized Update with a delegate:
![img](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/604089717-25f6a3f6-258f-48ca-9969-6cd3c904980a.png")

Or by using existing delegates in the Instance or Usage:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/227266371-fc4325a7-0c98-4823-8a36-36a578e72f0a.png)