<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/603507474-7d919944-78a5-4bbe-896e-a930c281467a.png" />

Defines a constant Skeletal Mesh.

## Properties

* **Skeletal Mesh:** Skeletal Mesh asset to expose to the graph. Some pins may be hidden by default.
* **Anim Instance:** Metadata that will be attached to the genearted geometry of this node. If a generated Skeletal Mesh ends up using this geometry, it will also inject this metadata. You will find this metadata in the Skeletal Mesh Asset User Data. 
* **Anim Blueprint Slot Name:** Similar to _Anim Instance_, metadata attached to the geometry. Key of the **Anim Instance**.
* **Animation Gameplay Tags:**  Similar to _Anim Instance_, metadata attached to the geometry.
* **Real Time Morph Targets:** Which real time morph to enable. If not specified, no real time morph will be available. See [Real Time Morphs](Real‐Time-Morphs) for details.
* **Layout Editor:** Manage how UV Layouts are packed. See the section [UV Layouts Properties](Texture-Packing#uv-layout-properties) for details.