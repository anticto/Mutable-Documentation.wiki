> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Static-Mesh).

---


<img width="157" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/f72ebb58-2fec-477c-aed6-fadb9ec16a8b.png">


## Function
Get access to the mesh sections (also known as material slots) of a static mesh asset.

## Use Cases

Despite Mutable doesn't build static meshes, they can be used for some operations like mesh clipping.

## Node Properties

<img width="393" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a83151d9-83c4-4cf1-9569-d8f458facbab.png">

**Static Mesh:** Static mesh asset to expose to the graph.

**Pins**: Control what output pins are shown in the graph node. This is necessary to prevent big assets with lots of sections and LODs from creating unmanageable nodes.

## Output Pins

**(material name) Mesh:** The mesh section of the chosen skeletal mesh. One pin appears for each mesh section in the mesh for each LOD in which it is active.
