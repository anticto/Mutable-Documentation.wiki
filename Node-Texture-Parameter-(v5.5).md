> **Note:** This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Node-Texture-Parameter-(v5.8)).

---

⚠️**EXPERIMENTAL**⚠️

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e572df2e-4cf9-4c1e-9e88-5139c00cb5c7)

***

## Function

Expose a texture parameter from the Customizable Object. This allows to use any existing project textures without having to declare them at compile time. Also, it is possible to directly provide a texture from a buffer. Both features requires specific coding on the game side. See:
   
    UCustomizableSystemImageProvider

IMPORTANT: This feature has a higher performance cost than compile time textures. 

***

## Use Cases

Allow the character to use game-created textures as custom clan emblem in relevant clothing, like a tabard, cape or shoulder.

***

## Node Properties

<img width="398" alt="image" src="https://github.com/user-attachments/assets/265766f9-9f19-4ca2-9d78-0400d9845add">

* **Default Value:** Texture that is used while there's none explicitly set.

* **Reference Texture:** Texture which properties are obtained from during compilation time (e.g: size, LODBias...).

* **Parameter Name:** Name of the texture parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

* **Texture Size X:** If no Reference Texture is provided, the size X of the texture.

* **Texture Size Y:** If no Reference Texture is provided, the size Y of the texture.

* **Parameter UI Metadata:** See [UI Metadata](UI-Metadata-(v5.5)) section.

***

## Output Pins

**Value:** Current texture set as parameter. Runtime modifiable. Returns the default value texture while not modified.

***

## Additional Notes

In the editor, you can specify texture options values by using the Texture Parameter Declaration. Once declared you will see them in the usual Instance Parameters.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5b7cd856-8ed8-492a-aa7e-60d66d59315f)