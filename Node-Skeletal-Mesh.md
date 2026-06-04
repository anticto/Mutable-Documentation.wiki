
<img width="281" alt="image" src="https://github.com/user-attachments/assets/24a8d8d0-b627-4dd3-886b-dff4458283e8">

Defines a constant Skeletal Mesh.

## Properties

**Skeletal Mesh:** Skeletal Mesh asset to expose to the graph. Some pins may be hidden by default.

**Anim Instance** : This is metadata that will be attached to the genearted geometry by this Skeletal Mesh. If a generated Skeletal Mesh ends up using this geometry, it will also have metadata. It is possible to query the present Anim Instances using the Customizable Object Instance API.

**Anim Blueprint Slot Name** : Similar to _Anim Instance_, metadata attached to the geometry. Key of the **Anim Instance**.

**Animation Gameplay Tags** :  Similar to _Anim Instance_, metadata attached to the geometry.

**Real Time Morph Targets** : Which real time morph to enable. If not specified, no real time morph will be available. See [this section](Real‐Time-Morphs) for details.

**Layout Editor**: Provides all the properties to manage the UV layouts used for textures. See the section [UV Layouts Properties](Texture-Layouts#uv-layout-properties) for details.