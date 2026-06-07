<img width="100%" alt="image" src="https://github.com/user-attachments/assets/9f1c6eef-e554-4686-bb27-40324432641d" />

Expose a texture parameter from the Customizable Object. This allows to use any existing project textures without having to declare them at compile time. Also, it is possible to directly provide a texture from a buffer. Both features requires specific coding on the game side. See:
   
    UCustomizableSystemImageProvider

IMPORTANT: This feature has a higher performance cost than compile time textures. 


## Properties

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/265766f9-9f19-4ca2-9d78-0400d9845add" />

* **Default Value:** Texture that is used while there's none explicitly set.

* **Reference Texture:** Texture which properties are obtained from during compilation time (e.g: size, LODBias...).

* **Parameter Name:** Name of the texture parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

* **Texture Size X:** If no Reference Texture is provided, the size X of the texture.

* **Texture Size Y:** If no Reference Texture is provided, the size Y of the texture.

* **Parameter UI Metadata:** See [UI Metadata](UI-Metadata) section.

## Additional Notes

In the editor, you can specify texture options values by using the Texture Parameter Declaration. Once declared you will see them in the usual Instance Parameters.

<img width="100%" alt="image" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/5b7cd856-8ed8-492a-aa7e-60d66d59315f" />