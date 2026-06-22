> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Curve).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e4d3200b-eb94-49d2-89fd-2bfe458573f4.png)

## Function

Sample a curve asset's channels at the input value.

## Use Cases

Control several morphs from a single float parameter at the same time with an arbitrary non-linear dependency between them. Ex: when increasing the float parameter by 0.5, the head morph increases by 0.1, but the body morph increases by 4.9 because of its much steeper curve.

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/0630b8ca-4d80-41b0-8551-5eb4315ccd5c.png)

**Curve Asset:** Curve asset from which the values are sampled. There will be one output per curve in this asset.

## Input Pins

**Input:** Value that defines the point where the curve values are sampled.

## Output Pins

**Curve (name of channel):** Numeric value for the current input point of the curve //name of channel// in the curve asset.
