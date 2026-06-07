<img width="963" height="488" alt="image" src="https://github.com/user-attachments/assets/1a41ad81-2e97-497b-a130-b4e24d0af001" />

Combine multiple Mutable textures into a single texture, layer by layer using a merging function and a mask.


## Properties

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2c08fce0-64d4-446a-afdb-0a1eeec5402f" />

* **Layers (array):** Add one for each texture to blend to the base texture.

* **Effect (array element blend mode dropdown):** Blend mode that is used to mix this layer with the rest. It's applied to the result of blending the previous layers with the base texture. Layers with smaller indexes are blended first.

(WARNING)If the blend mode is "Modulate" and no mask is provided, this layer completely overrides the base texture and any layer with a lower index, so it's not recommended.

(NOTE)To apply an effect to a single channel, use the [Texture Break](Node-Texture-Break) and [Texture From Channels](Node-Texture-From-Channels) nodes as seen in the following example:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/536ae14d-7222-47a1-b5c9-b73bb73b778c" />

The **Layer** pin can also take a **Color** input directly. If the input would come from a [Texture From Color](Node-Texture-From-Color) node, connecting the color directly instead improves performance:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/5a64df99-9de6-4698-891a-353a8f520896" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/4939ff1c-d428-4762-a234-7cbcb9c80b71" />


## Blending Effects

The texture blending effects are similar to some layer effects used in common image editing programs like Gimp or Photoshop.
