![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e4d3200b-eb94-49d2-89fd-2bfe458573f4)

## Function

Sample a curve asset's channels at the input value.

## Use Cases

Control several morphs from a single float parameter at the same time with an arbitrary non-linear dependency between them. Ex: when increasing the float parameter by 0.5, the head morph increases by 0.1, but the body morph increases by 4.9 because of its much steeper curve.

## Node Properties

<image align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/3396f433-7712-44ef-b48c-802366671db8">

**Curve Asset:** Curve asset from where the values are sampled. There will be one output per curve in this asset.

## Input Pins

**Input:** Value that defines the point where the curve values are sampled.

## Output Pins

**Curve (name of channel):** Numeric value for the current input point of the curve //name of channel// in the curve asset.
