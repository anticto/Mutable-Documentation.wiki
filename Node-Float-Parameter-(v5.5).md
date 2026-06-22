> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Float-Parameter).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/798ecfa7-40ed-4157-878c-ac7ffaa762bc.png)

## Function
Expose a floating point parameter that can be modified at runtime.

## Use Cases

Let the user modify a morph allowing for arbitrary intermediate values.

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/62166d61-e4ab-476b-866b-d415879c4ac8.png)

**Default Value:** Default value that the parameter takes before being modified.

**Parameter Name:** Name of the float parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Parameter UI Metadata:** [UI metadata](UI-Metadata-(v5.5)) associated to the float parameter.

## Output Pins

**Value:** Floating point number currently set in the parameter. Runtime modifiable.
