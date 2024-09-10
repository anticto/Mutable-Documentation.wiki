
<img width="281" alt="image" src="https://github.com/user-attachments/assets/24a8d8d0-b627-4dd3-886b-dff4458283e8">


## Function
Get access to the mesh sections (also known as material slots) of a skeletal mesh asset and to each of the sections material's parameters.

## Use Cases
Define a character body to use in further modifications, like the basic player character before any customization.
Add a cloth piece, like a helmet.
Define a remove or a clip mesh volume, like removing the scalp geometry when the character wears a helmet.

## Node Properties

<img width="398" alt="image" src="https://github.com/user-attachments/assets/b6f686c6-7a84-471d-b6c7-fbda43b65d37">

**Skeletal Mesh:** Skeletal mesh asset to expose to the graph.

**Anim Instance** :

**Anim Blueprint Slot Name** :

**Animation Gameplay Tags** : 

**Real Time Morph Targets** : Data relevant for the use of real-time morph targets in the generated instances. See [[this section|real-time-morphs]] for details.

**Layout Editor**: Provides all the properties to manage the UV layouts used for textures. See the section [[ UV Layouts Properties | UV-Layouts-Properties ]] for details.

**Pins**: Control what output pins are shown in the graph node. This is necessary to prevent big assets with lots of sections and LODs from creating unmanageable nodes.

## Output Pins

**(material name) Mesh:** The mesh section of the chosen skeletal mesh. One pin appears for each material slot in the mesh for each LOD in which it is active.

**(material channel name):** The texture in this material channel of the specified mesh. One pin appears under the corresponding mesh material slot for each channel if that LOD has Show Texture Pins on Node active.