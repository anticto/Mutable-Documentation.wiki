Mutable data is packaged like any other asset when packaging projects.

At runtime, Mutable does not use the source graph of the CustomizableObjects. This graph is converted into a more efficient representation, and removed from the asset, the same way Blueprints or Materials do. 

Additionally, all mesh and texture data used by the CustomizableObjects is processed and stored in Mutable's internal format. It will still, however, be stored into .pak/.ucas/.toc files. This means that the source Unreal Engine textures, skeletal meshes or static meshes will not be packaged as normal Unreal Engine assets. 

The exceptions are:
- assets that have other references outside the CustomizableObject graph.
- assets marked as "pass-through" (Mutable doesn't really touch them).
- Materials set in Material nodes.
- Skeletons
- Reference Meshes
- Baked instances, which in fact are no longer Mutable assets.

All these will also be packaged as standard Unreal assets.

CustomizableObject assets are always recompiled during packaging. The compilation options are taken from the Base object asset, but with full optimization and texture compression always enabled.

CustomizableObjectInstances are also packaged, but their size is usually tiny, since they only contain parameter values.