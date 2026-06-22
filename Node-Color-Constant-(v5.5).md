> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Color).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/4842ba02-6db7-4e5d-912f-766589493d6b.png)

***

## Function

Define a constant color value.

***

## Use Cases

Define constant color inputs to use on other operations, like defining the red and blue used as input for a color switch node that will paint the armor details of the ally and enemy characters.

***

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/9c01ff67-60c7-441b-8c15-1ae16540fd24.png)

**Value:** Visual representation of the currently defined color. It's a color picker that allows choosing a color directly on the RGB wheel.

**R:** Value for the red channel from 0.0 to 1.0. Defaults to 1.0, full red.

**G:** Value for the green channel from 0.0 to 1.0. Defaults to 1.0, full green.

**B:** Value for the blue channel from 0.0 to 1.0. Defaults to 1.0, full blue.

**A:** Value for the alpha channel from 0.0 to 1.0. Defaults to 1.0, opaque.

***

## Output Pins

**Value:** Resulting constant color from combining the current channels.