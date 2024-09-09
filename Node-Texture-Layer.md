![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/f185668c-563c-4c00-ae5e-6275db1b7ed3)

***

## Function

Combine multiple textures into one.

***

## Use Cases

[[/w/mutable/unreal-engine-4/user-documentation/create-color-patterns-masks/|Create a cloth pattern with independently modifiable colors mixed]]

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/6325ddcc-b06a-416a-94d1-56c213d8b6b9">

**Layers **(array)**:** Add one for each texture to blend to the base texture.

**Effect **(array element blend mode dropdown)**:** Blend mode that is used to mix this layer with the rest. It's applied to the result of blending the previous layers with the base texture. Layers with smaller indexes are blended first.

(WARNING)If the blend mode is "Modulate", and no mask is provided, this layer completely overrides the base texture and any layer with a lower index, so it's not recommended.

(NOTE)To apply an effect to a single channel, use the [[https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/nodes/texture-to-channels/ | Texture To Channels ]] and [[ https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/nodes/texture-from-channels/ | Texture From Channels ]] nodes as seen in the following example:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/ef8b4af8-c101-48cf-8598-7f277ac52062)

***

## Input Pins

**Layer (index):** Texture **or color** that is blended with the effect chosen at the node property with the same index. One appears for each element in the Layers array node property.

(WARNING)**This texture pin is special, it can also take Color input directly.** If the input of this pin is the result of a [[/w/mutable/unreal-engine-4/user-documentation/nodes/texture-from-color/|texture from color node]], passing the color directly improves performance!
This is okay:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7e227e5d-9a2c-43b1-b205-f30cac446a8a)

But this is perfect, as it gives more performance:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7fec2982-9d77-4d2f-bdcd-62cbb7680ac2)

**Mask (index):** This texture controls the zones that are affected by the layer with the same index. White means full effect, black means no effect, grayscale partially applies the layer. One appears for each element in the Layers array node property.

**Base:** Base texture upon which all layers are applied, from lower index to higher index.

***

## Output Pins

**Texture:** Texture resulting from the blending all layers, from low index to high index, applying the corresponding effects to each layer limited by the corresponding mask.

***

## Blending Effects

The texture blending effects are similar to some layer effects used in common image editing programs like Gimp or Photoshop.
