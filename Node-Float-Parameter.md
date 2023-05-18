![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/08c0634e-f67f-4b46-8c24-7edc10382fa7)

## Function
Expose a numeric parameter from the Customizable Object that can be modified at runtime.

## Use Cases

Let the user modify the morph applied allowing for intermediate values.
[[/w/mutable/unreal-engine-4/user-documentation/change-skin-tone/ | Let the user change a color from a range defined by a color bar texture.]]

## Node Properties

<image align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/03b90b6f-59a6-4d46-87e6-d503096af06a">

**Default Value:** Default value that the number takes before modification.

**Parameter Name:** Name of the float parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Parameter UI Metadata:** [[/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to the float parameter.

## Input Pins

**(description image name):** One appears for each Description Image array item created with its defined name. This parameter description can be used from code and from blueprints to setup the UI slider defined by this number. Mostly useful when the number is associated to a color bar.

## Output Pins

**Value:** Rational number currently set as parameter. Runtime modifiable.
