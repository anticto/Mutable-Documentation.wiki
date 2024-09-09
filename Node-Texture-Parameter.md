⚠️**EXPERIMENTAL**⚠️

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/e572df2e-4cf9-4c1e-9e88-5139c00cb5c7)

***

## Function

Expose a texture parameter from the Customizable Object. This allows to use any existing project textures without having to declare them at compile time. Also, it is possible to directly provide a texture from a buffer. Both features requires specific coding on the game side. See:
   
    UCustomizableSystemImageProvider

IMPORTANT: This feature has a higher performance cost than compile time textures. See more [/w/mutable/image-parameters/](https://github.com/anticto/Mutable-Documentation/wiki/here).

***

## Use Cases

Allow the character to use game-created textures as custom clan emblem in relevant clothing, like a tabard, cape or shoulder.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/9c245093-18df-4f4e-ac6b-c0c8acae0757">

**Default Value:** Texture that is used while there's none explicitly set.

**Parameter Name:** Name of the texture parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

**Parameter UI Metadata:** [[/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to this texture parameter.

***

## Output Pins

**Value:** Current texture set as parameter. Runtime modifiable. Returns the default value texture while not modified.

***

## Additional Notes

In the editor, there is no way for the final game to plug in its custom textures. For this reason the preview window will provide an additional User Interface to let you specify Unreal Engine textures to simulate the ones that your game would generate.

For an example like this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/614d9cbc-b461-4cfa-8cce-352956eabf4d)

The Texture Parameter will show in the Preview Instance parameters like this:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5b7cd856-8ed8-492a-aa7e-60d66d59315f)

For the preview, the bottom part textures (`Preview Texture Parameter Options`) will be selectable for all the Texture Parameters in the object. In this case only `ColourMap Param`. 
