> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Packaging-Projects).

---

# Overview

Mutable data is packaged like any other asset when packaging projects.

At runtime, Mutable does not use the source graph of the Customizable Objects. Instead, it converts this graph into a more efficient representation and removes it from the asset, like Blueprints or Materials.

Most of the meshes and textures in the source graph are processed and stored in Mutable's internal format. These processed resources are packed in .pak/.ucas containers. Source assets converted to Mutable will not be included in builds unless referenced externally. 

Assets not processed will be included in the package as standard Unreal assets.
Here is a list of the assets that may be included in builds.
- Pass-through meshes and textures (Mutable does not touch them)
- Materials
- Skeletons
- Skeletal meshes of reference
- Baked instances (They are no longer Mutable assets)

# Packaging Options

Base customizable objects are compiled during the cook stage. To improve runtime performance and texture quality, Mutable overrides some of the compile options specified in the base object. The optimization level is set to Maximum, and texture compression is set to High Quality.

## Bulk data files 

Processed resources are stored in bulk data files and streamed on demand when generating an instance. These files can be stored in two different formats:
- BulkData format (.ubulk and .uptnl)
- Mutable format (.mut and .mut.high)

### BulkData format

BulkData (.ubulk) is the standard file format for binary blobs. It is the default and recommended format. It provides benefits like compatibility with content on demand, allows the use of optional data, has slightly faster load times, especially noticeable on big projects, and has better integration with other standard UE features.

On the other hand, it can generate a limited number of .ubulk files, which in some cases might produce worse patching results.

### Mutable format

Mutable (.mut and .mut.high). Its main benefit is that there is more control over the output. It doesn’t have a restriction on the number of files to generate, so if appropriately configured, it can produce better patching results. Lowering the maximum size of the generated files will result in more files and granularity.

The maximum size of Mutable files can be set per object in the compilation options by modifying the ‘Packaged Data File Max Limit’ value. This setting is only relevant when packaging a project.

The downside is that it has worse integration with some UE features. Content on demand and optional bulk data files are not supported.

![packaging](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/55c889f1-292e-46e7-93ab-2e0cfd4f9995.png)

## Embedded BulkData

Some blobs of BulkData are so small that streaming them may be inefficient. It is possible to configure a size limit to decide which bulk data files will be streamed or embedded into the object. Embedded resources use additional memory but can improve performance.

The Embedded Data Limit setting in the compilation options sets the embedded data threshold. A value of 256 bytes usually provides a reasonable tradeoff.


# Customizable Object Instance Assets

Instances are also packed into the build, but their size is usually negligible since they only contain parameter values.
These values are stored in a portable way to support adding, removing, and changing parameters in the source graph of the Customizable Object. At runtime, the parameters and values will be validated and updated. See the section for [Storage and Replication](Storage-And-Replication-(v5.5)) for details.