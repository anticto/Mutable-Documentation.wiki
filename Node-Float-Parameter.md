![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/08c0634e-f67f-4b46-8c24-7edc10382fa7)

## Function
Expose a floating point parameter that can be modified at runtime.

## Use Cases

Let the user modify a morph allowing for arbitrary intermediate values.

## Node Properties

<image align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/03b90b6f-59a6-4d46-87e6-d503096af06a">

**Default Value:** Default value that the parameter takes before being modified.

**Parameter Name:** Name of the float parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Parameter UI Metadata:** [UI metadata](https://github.com/anticto/Mutable-Documentation/wiki/UI-Metadata) associated to the float parameter.

## Output Pins

**Value:** Floating point number currently set in the parameter. Runtime modifiable.
