> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Texture-Binarise).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2337bf8f-d6ea-4621-a8fc-4716f0f6face.png)

***

## Function

Turns a Mutable base texture into a black and white one by using a threshold.

***

## Use Cases

Using a grayscale texture as input, mask part of a mesh by adjusting a float parameter. This could be used to increase or decrease the amount of dirt in a mesh.

***

## Input Pins

**Base Texture:** Base texture to binarise.

**Threshold:** Grayscale value from 0 to 1 at which the base texture will be binarised.

***

## Output Pins

**Texture:** The binarized texture.
