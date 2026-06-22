> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Remove-Mesh-Blocks).

---


<img width="143" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/38bcd5f5-4946-4681-b153-c1b56d65c65a.png">

## Function
Remove all the geometry in the chosen UV layout blocks from a mesh section.

## Use Cases

Avoid clipping problems with hidden geometry in assets that have been designed for UV-space clipping.

## Node Properties

This node is a modifier and has all the [standard modifier properties](Node-Modifier-Properties-(v5.5)). In addition to that, this node has the following properties:

<img width="395" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/0cd18ced-12ca-454a-91cd-0c66717a7cee.png">

**Edit UV Channel:** UV Channel to use to create the blocks to remove mesh.

**Grid Size** : Size of the grid where blocks will be defined.

**Layout** : Blocks defined in the UV layout containing the mesh to be removed.

## Output Pins

**Modifier:** Modifier that will perform the mesh removal.