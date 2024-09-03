# Overview

Mutable data is packaged like any other asset when packaging projects.

At runtime, Mutable does not use the source graph of the CustomizableObjects. This graph is converted into a more efficient representation, and removed from the asset, the same way Blueprints or Materials do. 

Additionally, all mesh and texture data used by the CustomizableObjects is processed and stored in Mutable's internal format. It will still, however, be stored into .pak/.ucas/.toc files. This means that the source Unreal Engine textures, skeletal meshes or static meshes will not be packaged as normal Unreal Engine assets. 

There are exceptions. The following assets will also be packaged as standard Unreal assets:
- assets that have other references outside the CustomizableObject graph.
- assets marked as "pass-through" (Mutable doesn't really touch them).
- Materials set as node properties.
- Skeletons
- Reference Meshes
- Baked instances, which in fact are no longer Mutable assets.

# Packaging Options

CustomizableObject assets are always recompiled during packaging. The compilation options are taken from the Base object asset, but with full optimization and texture compression always enabled.

## Bulk data files 

In general CustomizableObjects have a lot more data that is required to build one instance. Most of the CustomizableObject data is streamed on demand during the generation of an instance, to save memory. This data is stored in NameOfObject-xxxxxxxx.mut files, where the xxxxxxxx is a hash of the content to ease patching and caching. These files will be stored next to the normal NameOfObject.uasset file. If your projects uses PAK files, the bulk data files will be compressed and included in the PAK files as usual. 

The maximum size of the NameOfObject-xxxxxxxx.mut files can be set in the compilation options using the value in **Packaged Data File Max Limit**. This is only relevant when packaging a project. 

![packaging](https://github.com/anticto/Mutable-Documentation/assets/7405808/55c889f1-292e-46e7-93ab-2e0cfd4f9995)

## Very small data

Some pieces of data are too small to store in separate files efficiently. To compensate that, it is possible to store this data embedded with the main asset data so that it doesn't need to be streamed. This uses some additional memory whenever the CustomizableObject asset is loaded, but it may save time. The **Embedded Data Limit** setting in the compilation options is used to set the threshold of data that will be embedded. Values of 256 or 128 bytes usually provide good tradeoffs.

# Instance assets

CustomizableObjectInstances are also packaged, but their size is usually tiny, since they only contain parameter values. 

The parameters for each CustomizableObjectInstance are stored in a portable way to try to survive any update applied to the CustomizableObject that could change them. This means that during packaging, no update of the instance parameters will happen in the case of a CustomizableObjet change that has added, removed or changed parameters. This will be adjusted at runtime if possible. See the section for [Storage and Replication](https://github.com/anticto/Mutable-Documentation/wiki/Storage-And-Replication) for details. 