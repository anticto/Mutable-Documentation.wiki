![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2101253e-de74-49a8-9cca-85aa3762620f)

{F105142, size=full}

---
==Function==
Define a constant color value.

***

## Use Cases

Define constant inputs to use on other operations, like defining the red and blue used as input for a color switch node that will paint the armor details of the ally and enemy characters.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/1089f1fa-dbff-4ef0-86ce-dbca704d85d6">

(color picker) 

**Value:** Visual representation of the currently defined color. It's a color picker that allows choosing a color directly on the RGB wheel.
**R:** Value for the red channel from 0.0 to 1.0. Defaults to 1.0, full red.
**G:** Value for the green channel from 0.0 to 1.0. Defaults to 1.0, full green.
**B:** Value for the blue channel from 0.0 to 1.0. Defaults to 1.0, full blue.
**A:** Value for the alpha channel from 0.0 to 1.0. Defaults to 1.0, opaque.

***

## Output Pins

**Value:** Resulting constant color from combining the current channels.