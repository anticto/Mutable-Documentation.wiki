![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9e6066a5-8000-4703-9ac6-0d8c30ee81d8)

***

## Function

Allows the user to modify the texture's transform by changing its offset, scale and also rotation:

  - **Offset (X and Y) :** Applies a delta over the image's pixel positions. It displaces their position over the texture space.  Each unit means a full texture offset so -1 would produce the exact same output as 0 or 1 or 2. Then 0.5 would displace the image half its size to X or/and Y, depending on the axis updated.

  - **Scale (X and Y) :** Scales the whole texture linearly. A value of 0.5 produces an image half the size of the original one filled with tiled data over it's periphery. An image with scale 1 is visually identical to the provided image. And an image with scale -1 produces the mirrored original image.

  - **Rotation :** Rotates the image clockwise using the center as origin for the rotation. A value of 0 returns the same image while a value of 0.5 rotates the image half the way (180º). Each rotation unit represents a full image rotation (360º).


(NOTE) The** order in witch the transforms get applied** is first **offset**, then **scale **and last **rotation**.

***

## Use Cases

  - You want to provide the user the capacity of scaling down and rotating a pattern you have provided for your character creation system. You also want it to automatically tile over itself.

Bellow is presented a simple example where all three types of values are changed on an example texture. It may help you to get a practical understanding about how the node works and how to interact with it: 

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f287d6fd-7da9-4cbd-9c8f-c3d270951bd0)

(NOTE) Missing pixel data due to scaling, offsetting or rotating the image is **automatically filled with tiled data** from the texture being worked on. Shown on the image above on point 2 and 3.

(NOTE) Something to remark is that **the resolution of the image does not get modified but the contents of it do**. So, the output texture will have the same resolution of the original image if, for example, we scale it.

---
==Input Pins==

**Base Texture : ** Input texture used as base for the transformation operation.

**Offset X : ** Offset value to be set on the image's X axis. 

**Offset Y : ** Offset value to be set on the image's Y axis. 

**Scale X : ** Scale value to be applied over the X axis of the image. 

**Scale Y : ** Scale value to be applied over the Y axis of the image.

**Rotation : ** Value used to set the rotation of the output image.

***

## Output Pins

**Texture : ** Output texture that satisfies the requirements set over the input side of the node. It will be representative of the base texture but with the offsets, scale adjustments and also rotation applied in it.
