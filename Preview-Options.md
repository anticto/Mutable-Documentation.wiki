The topic of this document is to detail the features that can be found in the viewport of the Customizable Object Editor.

## Display UV's

The UV's Button is located in the toolbar of the Preview Instance Viewport. This button toggles the display of a given StaticMesh's UV's.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8233c65f-1add-4f72-bc52-6b2f28e10dbc)

It's possible to change the static mesh's UV's beeing shown by clicking on the dropdown button and selecting another option. If the Customizable Object has multiple LODs, option names will specify the LOD they belong to.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/8233c65f-1add-4f72-bc52-6b2f28e10dbc)

## Bake Instance

The Bake Instance Button converts the preview instance to Unreal Engine Assets, creating SkeletalMeshes, Materials and Textures. For more information on how to Bake Instances and why it can be usefull check the [Baking Instances](baking-instances) page.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a9002f18-54d6-47e5-899a-4293cbc4f342)

## State Test

Make a State-Change performance test, iterating through all possible states and runtime parameters for this instance. The result of the test can be displayed in the viewport by enabling the toggle button in the State Test dropdown. Showing information about the instance's geometry is also a toggleable option from this feature.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3b637a1c-7263-45af-bf4e-6c1c6a4e129c)

State test diplay will be changed in future versions.

## High Resolution Screenshot

Available from the Preview Options menu. Clicking this option will open a pop up menu to configure the settings used to create the screenshot.

image.png (92×314 px, 43 KB)

## Advanced Preview Settings

### Adjust Lighting

It is possible to add a new In-Game Light Settings Profile from an existing Unreal Engine ULevel Asset. By clicking on the Add New Profile Button, in the lower part of the Preview Scene Settings, an Asset Browser will show up. After selecting a level a new window will appear and ask which lights will be used to make the profile. The new profile is added to the Scene Profiles and can be selected from the profiles dropdown.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9ca023c7-0a6a-4101-93a2-b0c200c794c6)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/863e655d-d83a-4757-8708-99a12f154f7f)

The selected ULevel must have at least one DirectionalLight, one SkyLight and one PostProcessVolume actors. The information in those actors will be used to make the new profile. If such a ULevel Asset does not exist, a new one must be created by clicking on "File/New Level" (at the main page, outside the Customizable Object's tab) and at least those three actors named above are to be dragged and dropped into it. Then this level must be named and saved in order to appear on the Asset Browser's list.

### Add Multiple Lights

Additionally, multiple lights can be added to the viewport using the Lighting options in the Custom Settings section. This feature allows users to create, edit, save and load sets of lights to further improve the lighting from the preview scene.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b2e4c41b-b2ae-4bc6-8918-64b6915b7013)
