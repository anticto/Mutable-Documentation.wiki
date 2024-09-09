Several nodes in the Mutable graph handle the management of texture UV layouts. See the [[ Texture Layout | Texture-Layouts ]] examples for more information. Each Mesh Section may have several UV channels used in the materials, usually for texturing. In Mutable you can specify how each of this should be managed. 

* Try to **optimize the layout automatically**. This is the default.
* **Manually optimize** the texture layout blocks. The user will define the texture blocks in the properties of each relevant node.
* **Don't manage the layout** and leave the mesh data unmodified. This is necessary if the channel is used for special purposes in the material, or if none the textures sampled with this UVs is managed by Mutable (Pass-through textures).

== Layout Properties

These properties appear in the [[ Skeletal Mesh Node | Node-Skeletal-Mesh ]] and the [[ Table Node | Node-Table ]] for each available layout in each mesh section represented by the nodes.

