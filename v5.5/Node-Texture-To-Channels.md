> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](../v5.8/Node-Texture-To-Channels).

---

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0216fe0f-6534-4ec8-b1a5-e616f759e822)

***

## Function

Get the red, green, blue and alpha channels of a Mutable texture as four separate grayscale textures.

***

## Use Cases

Separate a texture into its color components to modify each channel separately.

***

## Input Pins

**Texture:** Texture from which the channels are separated.

***

## Output Pins

**R:** Grayscale texture that represents the red value of the input texture. White for maximum red, black for no red value, grayscale for middle values.

**G:** Grayscale texture that represents the green value of the input texture. White for maximum green, black for no green value, grayscale for middle values.

**B:** Grayscale texture that represents the blue value of the input texture. White for maximum blue, black for no blue value, grayscale for middle values.

**A:** Grayscale texture that represents the alpha value of the input texture. White for fully opaque, black for fully transparent, grayscale to represent middle values.
