## Disambiguation of terms used in the Node Reference Docs
The node documentation follows a strict nomenclature, to distinguish between Unreal Engine concepts and Mutable specific nodes and concepts that sound alike but are not exactly the same.

#### Material
Mutable **Material**, represented by a [[mutable/unreal-engine-4/user-documentation/nodes/material/|Material Node]] in the source graph editor. It contains a **Section / Material Slot**, a **Material Asset** and any amount of **Material Parameters**

#### Material Asset
Unreal Engine asset that stores the information of an Unreal Engine material. It can contain one or multiple **Material Asset Parameters**.

#### Section / Material Slot
Faces of a skeletal mesh asset that share a single **Material Asset**.

#### Texture / Image
Basically color information linked to positions in a two-dimensional array. Can represent albedo, a mask, normals, metallicity, roughness, emissivity, etc. The one in the right example is layed out to be used on top of a mesh, but flat images are also included in this definition.

#### Material Asset Parameter {F106269, layout=right, float} 
Texture, Color or Scalar parameters from an Unreal Engine material. Mostly used to refer to the texture asset parameter, as **Material Asset Texture Parameter**.

#### Material Parameter
Texture, Color or Float parameters of a [[mutable/unreal-engine-4/user-documentation/nodes/material/|Material Node]] that Mutable uses to modify a Material Asset Parameter at runtime. Mostly used to refer to the texture parameter, as **Material Texture Parameter**.

#### Customizable Object Parameter
One of the multiple variable types that a Customizable Object can define with parameter nodes to allow external modification of the Customizable Object Instance through mutable The exposed parameters can then be modified either by code or unreal blueprints, ultimately by the game or the players themselves. Customizable Object Parameters can be directly connected to a **Material Parameter**, or pass through other nodes documented below to add more sophisticated behavior. [[mutable/unreal-engine-4/user-documentation/nodes/object-group/|Object Group Nodes]] are also parameters.


## Node Reference: List of Nodes

#### Generic Nodes
- [[ Data Switch | Node-Switch ]]
- [[ Export Data | Node-Export ]]
- [[ Import Data | Node-Import ]]
- [[ Data Variation | Node-Variation ]]

#### Customizable Objects
- [[ Base Object | Node-Base-Object ]]
- [[ Child Object | Node-Child-Object ]]
- [[ Object Group | Node-Object-Group ]]

#### Meshes
- [[ Skeletal Mesh | Node-Skeletal-Mesh ]]
- [[ Remove Mesh | Node-Remove-Mesh ]]
- [[ Remove Mesh Blocks | Remove-Mesh-Blocks ]]
- [[ Mesh Morph | Node-Mesh-Morph ]]
- [[ Clip Mesh With Mesh | Node-Clip-Mesh-With-Mesh ]]
- [[ Clip Morph Mesh | Node-Clip-Morph-Mesh ]]
- [[ Mesh Layout | Node-Mesh-Layout ]]
- [[ Mesh Morph Stack Definition | Node-Mesh-Morph-Stack-Definition ]]
- [[ Mesh Morph Stack Application | Node-Mesh-Morph-Stack-Application ]]

#### Materials
- [[ Material | Node-Material ]]
- [[ Copy Material | Node-Copy-Material ]]
- [[ Edit Material | Node-Edit-Material ]]
- [[ Extend Material | Node-Extend-Material ]]
- [[ Morph Material | Node-Morph-Material ]]

#### Textures
- [[ Texture | Node-Texture ]]
- [[ Texture Binarise | Node-Texture-Binarise ]]
- [[ Texture Parameter | Node-Texture-Parameter ]]
- [[ Texture To Channels | Node-Texture-To-Channels ]]
- [[ Texture From Channels | Node-Texture-From-Channels ]]
- [[ Texture From Color | Node-Texture-From-Color ]]
- [[ Texture Interpolate | Node-Texture-Interpolate ]]
- [[ Texture Invert | Node-Texture-Invert ]]
- [[ Texture Layer | Node-Texture-Layer ]]
- [[ Texture Project | Node-Texture-Project ]]
- [[ Texture Color Map | Node-Texture-Color-Map ]]
- [[ Texture Transform | Node-Texture-Transform ]]

#### Projectors
- [[ Projector Constant | Node-Projector-Constant ]]
- [[ Projector Parameter | Node-Projector-Parameter ]]
- [[ Group Projector Parameter | Node-Group-Projector-Parameter ]]

#### Colors
- [[ Color Constant | Node-Color-Constant ]]
- [[ Color Parameter | Node-Color-Parameter ]]
- [[ Color Arithmetic Operation | Node-Color-Arithmetic-Operation ]]
- [[ Color From Floats | Node-Color-From-Floats ]]
- [[ Sample Texture | Node-Sample-Texture ]]

#### Floats
- [[ Float Constant | Node-Float-Constant ]]
- [[ Float Parameter | Node-Float-Parameter ]]
- [[ Curve | Node-Curve ]]

#### Enums
- [[ Enum Parameter | Node-Enum-Parameter ]]
