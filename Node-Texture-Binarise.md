(![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/31be946b-b8fa-40d2-980b-b9c8672dce05)

***

## Function

Turns a base texture into black and white using a threshold.

***

## Use Cases

With a greyscale texture, mask part of a mesh by adjusting a float parameter. This could be used to increase or decrease the amount of dirt in a mesh.

***

## Input Pins

**Base Texture:** Base texture to multiply.

**Threshold:** Greyscale color, with 0 as white and 1 as black.

***

## Output Pins

**Texture:** Base texture with the colors multiplied, channel by channel, by a greyscale Color.
