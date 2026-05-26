> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](../v5.8/Node-Color-From-Floats).

---

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a3686489-6e8e-4dcb-b5de-3de812e1cad1)

***

## Function

Defines a color from its four RGBA components.

***

## Use Cases

Have a color that can be modified by specific channels, like progressively reducing the red channel to make a submerged looking tint.

***

## Input Pins

**R:** Optional value for the red channel from 0.0 to 1.0. Defaults to 1.0, full red.

**G:** Optional value for the green channel from 0.0 to 1.0. Defaults to 1.0, full green.

**B:** Optional value for the blue channel from 0.0 to 1.0. Defaults to 1.0, full blue.

**A:** Optional value for the alpha channel from 0.0 to 1.0. Defaults to 1.0, opaque.

***

## Output Pins

**Color:** Resulting color from combining the current values of the four input channels.
