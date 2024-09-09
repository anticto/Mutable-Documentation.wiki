
![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/667dbedf-086f-429e-9a14-041d5edba9a0)

***

## Function
Get access to the mesh sections (also known as material slots) of a skeletal mesh and to each of the sections material's parameters.

***

## Use Cases
Define a character body to use in further modifications, like the basic player character before any customization.
Add a cloth piece, like a helmet.
Define a remove or a clip mesh volume, like removing the scalp geometry when the character wears a helmet.

***

## Node Properties

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/13fab766-32c6-4cfe-b162-8c34341a66f0">

**Skeletal Mesh:** Skeletal mesh asset to expose to the graph.

**Anim Instance**

**Anim Blueprint Slot Name**

**Animation Gameplay Tags**

**Real Time Morph Targets**

**Layout Editor**: Provides all the properties to manage the UV layouts used for textures. See the section [[ UV Layouts Properties | UV-Layouts-Properties ]] for details.

**Show LODPins on Node **(LODs array item)**:** Toggles the appearance of the mesh output pins. Requires a node refresh to update the pins. When toggled off, for this LOD, material texture output pins are also hidden.

**Show Texture Pins on Node **(LODs array item)**:** Toggles the appearance of the material textures output pins. Requires a node refresh to update the pins.

**

***

## Input Pins
**(material name) Layout:** Optional layout, that defines how the material is divided. It's used to optimize the resulting UV layout, to remove blocks, to select what blocks are affected by other modifiers and to define the relationship between block size and resolution for this material when the material is extended. If left disconnected, it's considered a single 1x1 block. One pin appears for each material slot in the skeletal mesh for each LOD.

***

## Output Pins

**(material name) Mesh:** The mesh section of the chosen skeletal mesh. One pin appears for each material slot in the mesh for each LOD in which it is active.

**(material channel name):** The texture in this material channel of the chosen mesh. One pin appears under the corresponding mesh material slot for each filled channel if that LOD has Show Texture Pins on Node active. If it's a texture that will be connected directly to a [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/|Material Node]] and left unaltered, it's [[/w/mutable/unreal-engine-4/user-documentation/nodes/material/#rmniptwumc|more efficient to just leave it disconnected]].