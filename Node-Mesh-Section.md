![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a8612499-d2d5-4a16-a8b3-6a391b24ef1e)

***

## Function

Defines a Mesh Section than can be part of instances of the Customizable Object. It contains a mesh, a material asset to render it and the runtime modifiable inputs to the material asset parameters.

***

## Use Cases

Modify texture parameters of a material of the base object skeletal mesh, like mixing in a new normal map to enhance the appearance of an applied morph, or change the color of the skin of the character.
Modify texture parameters of a material of one of the child objects, like switching the albedo, normals, metallicity and roughness of a jacket to offer the option of leather or denim.
Modify scalar or vector parameters of a material, like globally increasing the specular levels of a wet character.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/bdb4242d-680f-4ab9-8ad7-31a8e769532e">

**Material:** Material asset to be applied to the mesh section. It's parameters will be offered as input pins to allow customization.

**Texture Parameters Mode:** How to consider the disconnected pins: **Passthrough** leaves the texture parameter as it's in the skeletal mesh slot, it won't receive UV modifications or be affected in any way by mutable. **Mutable** the equivalent to connecting manually the texture from the skeletal mesh node, so it goes through mutable and adapts to UV changes and other changes that mutable may do to the textures for this material.
**Tags **(array)**:** These tags allow the current mesh section to activate other modifiers and variations.

**Pin viewer:** Section that allows modifying configurations that are unique to each material input and changing the visibility of pins in the node to ease the management of materials with large amount of parameters.
The search box allows filtering parameters by name. The "Show All" and "Hide All" buttons toggle all the Visibility checkboxes of all the parameters in this material.

**Visibility **(toggle in Pin Viewer array item)**:** Toggle to allow this material parameter to show up as an input pin of the node.

**Mode **(Pin Viewer array texture dropdown)**:** Texture Parameter Mode override for this input individually. Can be set to be the same as the Node, or be set specifically as Passthrough or Mutable.

**UV Layout Mode **(Pin Viewer array texture dropdown)**:** The mode "From Material" indicates that the UV will be same as the one defined in the "UVs" input pin on the node "Param2D" on the material graph. The mode Index allows defining from mutable which UV index will be used, without the need of altering the material graph. In **Ignore** mode indicates that the texture should not be transformed by any layout; these textures will not be reduced automatically for LODs.

**UV Layout Index** : The index of the UV layout to use with the textures connected to this pin. This decides what layout settings are properties from the different [[UV Layouts Properties | UV-Layouts-Properties]] are applied to this textures. If set to **-1** no layout transformation is applied to this texture.

**Reference Texture **(Pin Viewer array texture asset)**:** Optional texture that defines the final texture configuration. If it's not set, it's considered to be the texture that is in the skeletal mesh of the same name and slot. Is not printed or projected in any way, its only purpose is as source of [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/#rmntp|some texture configuration properties]]: LOD Bias, Texture Group, Mip Generation Settings, Max Texture Size, sRGB, Filter, Compression Settings, Dither Mip Map Alpha and others.

***

## Input Pins

**Mesh:** Mesh section that this material will be used on.

**Table Material:** Connection to the material table node, to use tables as data sources instead of nodes.

**(texture parameter name):**. Optional, when disconnected leaves this material texture parameter unaltered if the Texture Parameters mode is **Passthrough**, or considers it connected directly to the same texture on the same skeletal mesh slot if the Texture Parameters mode is **Mutable**. The pin is hidden by default, visibility can be individually toggled in the Pin Viewer.

**(vector parameter name):**. Optional, when disconnected leaves this material vector parameter unaltered. The pin is hidden by default, visibility can be individually toggled in the Pin Viewer.

**(scalar parameter name):**. Optional, when disconnected leaves this material texture parameter unaltered. The pin is hidden by default, visibility can be individually toggled in the Pin Viewer.

(WARNING)It's not efficient to connect the output of an unaltered [[/w/mutable/unreal-engine-4/user-documentation/nodes/skeletal-mesh/|Skeletal Mesh Node]] texture **directly into the same texture parameter input pin** in a **Material Node** when it's not altered in any way in any other edit or extend material node. It only forces the texture to go through Mutable without modifying anything, using unnecessary memory and slowing down the operations on the other parameters that do actually change.
This is ok, but wasteful:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/6e091797-d1ef-4486-a4ba-7605062f3419)

Doing it like this is more efficient:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/36dd07b6-97d4-4938-9274-ab3dca090924)

***

## Output Pins

**Material:** Result material, with all the provided input parameters modified when connected, at runtime if appliable. Disconnected input texture pins when the **Texture Parameters Mode** is **Passthrough** leave the parameters out of Mutable, with their values untouched.

***

## Final texture properties taken from the reference texture

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/c8b2127c-7475-4d38-b017-f5caad6e5d8e)
