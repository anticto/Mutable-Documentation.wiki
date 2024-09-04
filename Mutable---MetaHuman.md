# Can be Mutable be used with Metahuman assets and what can and cannot do with them?

The Metahuman framework offers developers the creation and animation of highly realistic human characters. Its creator/editor is confined to a remote cloud computer and doesn't really offer in-game real-time customization or streamlined in-editor modification and iteration on characters. That's where Mutable comes in, it can augment the Metahuman's framework functionality with its powerful customization features both in-editor and in-game. 

You can set up a Mutable Customizable Object directly using Metahuman skeletal mesh, material and texture assets coming from Quixel Bridge without any kind of modification or extra import process. Even the hair grooms can be used. You can configure the graph to switch between different heads, bodies and garments, which can come from Metahuman Creator or any other source. All of Mutable's functionality can be leveraged so you can merge mesh sections and textures to reduce draw calls, layer the base body and clothing and clip/hide the covered parts, procedurally deform meshes to for example tug loose trousers into high boots, project decals onto the textures, bake morphs, etc. 

All this can be done in-game to for instance create a customization lobby for players to create their own character, or in-editor to literally create infinite variations of NPC characters that can be baked to regular skeletal meshes, and iterated multiple times over the development of your project.

What you cannot do within Mutable is the complex face creation and blending that Metahuman is known for as everything is baked to the meshes and not available to Mutable. Than can only be changed within Metahuman Creator, and only after that it can be imported into UE and fed to a Mutable Customizable Object graph, where the actual physical looks of the face will stay fixed. From that point on, the only physical modifications you can do to the face/head are what the Mutable tools offer. You can only switch between different fixed heads and change any of their material parameters, modify or project onto the textures, apply procedural reshaping or clipping of the meshes.

# Configuring Mutable for optimal Metahuman results

Although Metahuman assets imported into the UE Editor with Quixel bridge work out of the box with Mutable, there are a few Mutable configuration tweaks that will make them work better especially with skinning and animation. By default Mutable may not be set up for the number of bone influences and their precision needed for optimal Metahuman operation.

To enable 12 influences modify the CustomizableObjectNumBoneInfluences property in the Engine\Plugins\Mutable\Config\DefaultMutable.ini or in the equivalent file in you project's config folder and set it to twelve. Ex:

CustomizableObjectNumBoneInfluences=Twelve

To enable 16 bit bone weights, open the Mutable plugin's settings page.