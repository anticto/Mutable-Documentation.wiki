<img width="105" alt="image" src="https://github.com/user-attachments/assets/1205f4ba-e2ce-4297-9bec-f91dae507520">

## Function

This node defines the root of the customizable object asset. It contains its basic properties and its relationship with descendant Customizable Objects. It also gathers some of the [[components|Basic-Concepts#components]] that will form this object (together with the ones in child objects). It also defines [[states|States]], allowing to prepare parameter modification and LOD related settings for different situations.

The root of the asset can be the root of the entire object, or it can be linked to another asset through the **Attached to External Object** property.

## Node Properties

<img width="392" alt="image" src="https://github.com/user-attachments/assets/5bd54134-bcce-4688-b65f-7c998aa1c0e2">

<img width="397" alt="image" src="https://github.com/user-attachments/assets/f26dbcb5-3c65-4fe0-a7eb-0d1dd92d0d50">

* **Object Name**: Name of this Customizable Object root.

* **Attached to External Object**: Parent object this object is linked to, if any. This can be used to create object hierarchies across Customizable Object assets.

* **States**(array)**: Array of [[states|States]] properties. Only available if the object is root (not attached to another object).

  * **Name**(States array item)**: Name of this state. Used to refer to a state when changing states and when retrieving UI metadata.

  * **Runtime Parameters**: Array of customizable object [[parameter|Basic-Concepts#parameters]] names that are prepared for modification when this state is active. When this state is active, Mutable makes sure all resources are ready to modify the parameters listed in this array, so their modification is as fast as possible.

  * **Texture Compression Strategy**: Toggle to enable or disable runtime compression of mutable generated textures. This only impacts mutable generated textures, and only those textures modified by one of the parameters active in the current state. Compressed textures use less memory, but Mutable will take longer to modify parameters that modify those textures.
(WARNING)It's recommended to have this option active for all states designed for use from a character edition lobby, to ensure the fastest update time possible. It's also recommended to leave this option off for any state used during active gameplay and for NPCs, to minimize memory usage.

  * **Build Only First LOD**: Build only LOD0 for this state. Optimization for states used only in a lobby and never in-game.

  * **State UI Metadata**: Optional metadata associated to this state. It is available at gameplay and it can be used for any gameplay purpose like building [[procedural user interfaces|User-Interface]] .

  * **Parameter UI Metadata**: Optional metadata associated to this base object. It is available at gameplay and it can be used for any gameplay purpose like building [[procedural user interfaces|User-Interface]] .

## Input Pins
**LOD (LOD number):** The materials and material modifications that are active for an instance of this Customizable Object when Unreal Engine sets that instance to the corresponding LOD.

**Children:** Connection to one or many child objects, directly as [[/w/mutable/unreal-engine-4/user-documentation/nodes/child-object/|Child Object Nodes]] and/or trough a [[/w/mutable/unreal-engine-4/user-documentation/nodes/object-group/|Object Group Nodes]].