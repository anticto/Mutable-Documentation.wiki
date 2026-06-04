Defines a Skeletal Mesh Mesh Section: Geometry + Material. A Material can be set using the input pin or directly in the Details panel. When using Material Parameter pins, this node acts as a [Material Modify](Node-Material-Modify) node.

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/bdb4242d-680f-4ab9-8ad7-31a8e769532e">

* **Material:** Material asset to be applied to the mesh section. It can also be set as a pin.

* **Texture Parameters Mode:** Default mode of texture parameters. It has two modes
	* **Object**: The original Texture Parameter is used.
	* **Mutable** A new texture will be generated, modifying it and the Skeletal Mesh UVs if necessary. It will only modifyies UVs associated to that Texture Parameter.

* **Tags:** These tags allow the current mesh section to activate other [Modifiers](Modifiers) and [Variation](Node-Variations) nodes.

* **Texture Parameter**: Righ clicking a Texture Parameter Pin give you more options:
	* **Mode:** Override Texture Parameter Mode.
	* **UV Layout Mode:** UV associated to that Textue Parameter. Allows to detect it automatically or set i manually using the _UV Layout Index_.
	* **UV Layout Index:** User defined UV associated ot this Texture Parameter. If set to **-1** no layout transformation is applied to this texture. See [UV Layouts Properties](Texture-Layouts#uv-layout-properties) for more infomratoin.
	* **Reference Texture:** Texture that defines the output texture settings. If it's not set, setting will be taken from the Default Texture in _Material_. See [Material Modify](Node-Material-Modify) node.