> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Texture-Layer).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6687a29b-bf8c-499e-bcbe-fad26cb04184.png)

***

## Function

Combine multiple Mutable textures into a single texture, layer by layer using a merging function and a mask.

***

## Use Cases

Create a shirt design with several independently modifiable patterns and colors.

***

## Node Properties

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2c08fce0-64d4-446a-afdb-0a1eeec5402f.png)

**Layers **(array)**:** Add one for each texture to blend to the base texture.

**Effect **(array element blend mode dropdown)**:** Blend mode that is used to mix this layer with the rest. It's applied to the result of blending the previous layers with the base texture. Layers with smaller indexes are blended first.

(WARNING)If the blend mode is "Modulate" and no mask is provided, this layer completely overrides the base texture and any layer with a lower index, so it's not recommended.

(NOTE)To apply an effect to a single channel, use the [Texture To Channels](Node-Texture-To-Channels-(v5.5)) and [Texture From Channels](Node-Texture-From-Channels-(v5.5)) nodes as seen in the following example:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/536ae14d-7222-47a1-b5c9-b73bb73b778c.png)

***

## Input Pins

**Layer (index):** Texture **or color** that is blended with the effect chosen at the node property with the same index. One appears for each element in the Layers array node property.

(WARNING)**This texture pin is special, it can also take Color input directly.** If the input of this pin is the result of a [Texture From Color node](Node-Texture-From-Color-(v5.5)), passing the color directly improves performance!
This is okay:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/5a64df99-9de6-4698-891a-353a8f520896.png)

But this is perfect, as it gives more performance:

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/4939ff1c-d428-4762-a234-7cbcb9c80b71.png)

**Mask (index):** This texture controls the zones that are affected by the layer with the same index. White means full effect, black means no effect, grayscale partially applies the layer. One appears for each element in the Layers array node property.

**Base:** Base texture upon which all layers are applied, from lower index to higher index.

***

## Output Pins

**Texture:** Texture resulting from the blending all layers, from low index to high index, applying the corresponding effects to each layer limited by the corresponding mask.

***

## Blending Effects

The texture blending effects are similar to some layer effects used in common image editing programs like Gimp or Photoshop.
