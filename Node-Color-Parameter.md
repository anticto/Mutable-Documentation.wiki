![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b04133e4-48c7-409d-a8db-37052005f42a)

***

## Function

Expose a runtime modifiable color parameter from the Customizable Object.

***

## Use Cases
[[/w/mutable/unreal-engine-4/user-documentation/create-projected-tattos-stickers#rhttpcp|Allow complete freedom when choosing the tatoo color.]]

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/60144393-d0d5-4c35-aba7-005241030f54">

(color picker) **Default Value:** Visual representation of the currently defined default color. It's a color picker that allows choosing a color directly on the RGB wheel. Defaults to opaque white. This will be the default, used only when the parameter has yet to be modified.

**R:** Default value for the red channel, ranging from 0.0 to 1.0. Defaults to 1.0, full red.

**G:** Default value for the green channel from 0.0 to 1.0. Defaults to 1.0, full green.

**B:** Default value for the blue channel from 0.0 to 1.0. Defaults to 1.0, full blue.

**A:** Default value for the alpha channel from 0.0 to 1.0. Defaults to 1.0, opaque.

**Parameter Name:** Name of the color parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Parameter UI Metadata:** [[/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to the color parameter.

***

## Output Pins

**Value:** Current color of the parameter. Runtime modifiable.