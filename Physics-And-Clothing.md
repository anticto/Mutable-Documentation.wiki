# Physics Assets

When a Mutable mesh is assembled, by default the mesh component's reference mesh
PhysicsAsset is assigned to it. With simple setups this will suffice but
if the CustomizableObject can have parts with very different proportions this
will not be enough.

To solve these cases, a more modular approach can be achieved with Mutable
support for PhysicsAsset merging.  This is an opt-in option that can be enabled
in the CutsomizableObject compilation options.  Go to the Object Properties
tab, Compile Options section and check Enable Physics Asset Merging.

![image](https://github.com/user-attachments/assets/e2a3d118-60c6-47b0-9cb6-fc55f1edaa56)


When enabled, different PhysicsAsset coming form the meshes
participating in the generation of an instance skeletal mesh component will be merged into
a single PhysicsAsset.  If only one PhysicsAsset to merge is found, and no
modification to the body shapes is detected, then nothing is merged, and original
asset is assigned to the generated mesh.

When merging does happen, the generated PhysicsAsset will use the PhysicsAsset
in the CustomizableObject components reference SkeletalMesh as a template for
the Solver Settings and Solver Type. BodySetups and Constrains will be
merged form the constituent PhysicsAssets. 

If the PhysicsAssets to merge are complementary, e.i., no bone used for one
BodySetup in a PhysicsAsset is also used for another PhysicsAssets, then no
conflicts can occur and the expected physics asset will be generated.

This may not always be possible, e.g, when some customizable parts from
different meshes should collide. In that case, some interfacing between the two
PhysicsAsset is needed. This can be achieved by adding setups that 
use the same bone in different physics assets body setups. When merging
setups the shapes of both setups are aggregated and properties are copied form the first 
body encountered for a given bone and so there is no guarantee from which body setup the 
properties will be copied. In general, the same properties should be set for possible 
setups that could be merged.


# Skeletal Mesh Clothing Assets

Mutable can transfer clothing simulation data to the generated skeletal meshes. 

This feature needs to be enabled per CutomizableObject in its compilation
options. Go to the Object Properties tab -> Compile Options -> Enable Real Time
Morph Targets.

Once enabled, if a skeletal mesh section has clothing assets attached and
participates of the final generated mutable mesh, the simulation data will be
transferred to it

If parts of a mesh with clothing simulation attached have been removed, the simulation mesh triangles
associated with those parts will be removed as well. To do this operation the association between the simulation mesh and the render mesh 
is used. The parts of the simulation mesh that don't have this association after the render mesh has been processed by mutable will be removed.

Clothing assets may have configurations that control some simulation properties
such iterations or subdivisions, shared for all mesh sections with clothing in a skeletal mesh.
These are assumed to be the same for all skeletal meshes involved in a CustomizableObject.
If multiple shared configurations are found, the first one will be used. 

# Current limitations

## Supported operations
One of the main limitations of this feature is that mesh section extensions are not
supported. Each mesh part with clothing needs its own mesh section and merging
of clothing assets is not supported.

## Simulation mesh face removal edge cases.
As we've seen the removal of the simulation mesh parts is done using the association between the render mesh and the simulation mesh. If parts of the
original simulation are not associated with any part of the render mesh, these will be removed even with no remove operations performed. 


This is an opt in feature per Customizable Object and needs to be enabled in the Customizable Object Properties tab checking the checkbox Enable Clothing.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/516c38d7-996a-4cf3-9262-7a35cbce02c0)

Be aware that by enabling the feature a bit more memory will be used, so if no clothing assets are present is better to keep the option unchecked.

Once clothing is enabled, after compiling, any skeletalmesh with active clothing assets that takes part in the Customizable Object will transfer a copy of its clothing assets to the mutable generated counterpart, this copy includes configurations used by the clothing asset.

# Check the result after compiling

Clothing simulation should be active in the Preview Inst. Prop tab viewport. If the result needs to be checked further, double-clicking the Skeletal Mesh thumbnail image in the Preview Inst. Prop tab will open a tab window where the resulting skeletal mesh can be inspected and the cloth simulation should be running.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/955e8c56-c6e9-4dd5-8464-b2f5d20c5f7e)

Some clothing simulation and visualization options can be found in the preview viewport Character -> Clothing menu as shown in the following capture.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/5ca19ce6-d716-4ade-9f74-5958a6603be5)

# Current limitations

## Supported operations
One of the main limitations of this feature is that mesh section extensions are not
supported. Each mesh part with clothing needs its own mesh section and merging
of clothing assets is not supported.

## Shared clothing configurations

Clothing assets can have shared configurations. Typically these control the simulation quality (iterations, subdivisions, etc) and only one is allowed per skeletal mesh. When multiple skeletal meshes are combined by mutable, if shared configs are present, only one of them will be used. Currently there is no way to select which one will end up in the skeletal mesh generated by mutable and the easiest solution to have control over the shared configuration parameters is to set all contributing clothing assets with the same shared config values.