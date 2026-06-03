
<img width="157" alt="image" src="https://github.com/user-attachments/assets/f72ebb58-2fec-477c-aed6-fadb9ec16a8b">


Get access to the mesh sections (also known as material slots) of a static mesh asset. Each mesh section is exposed as an output pin — one per section for each LOD in which it is active. Although Mutable does not build static meshes, they can still be used for some operations, such as mesh clipping.

## Node Properties

<img width="393" alt="image" src="https://github.com/user-attachments/assets/a83151d9-83c4-4cf1-9569-d8f458facbab">

**Static Mesh:** Static mesh asset to expose to the graph.

**Pins**: Control what output pins are shown in the graph node. This is necessary to prevent big assets with lots of sections and LODs from creating unmanageable nodes.
