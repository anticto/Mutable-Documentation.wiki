# Overview

Like Blueprints or Materials at runtime, Mutable does not use the source graph of the Customizable Objects. Instead, it converts this graph into a more efficient representation and removes it from the asset.

Most of the meshes and textures in the source graph are processed and stored in Mutable's internal format. These processed resources are packed in .pak/.ucas containers. Source assets converted to Mutable will not be included in builds unless referenced externally.

# Packaging Options

Base customizable objects are compiled during the cook stage. To improve runtime performance and texture quality, Mutable overrides some of the compile options specified in the base object. The optimization level is set to Maximum, and texture compression is set to High Quality.

## Bulk data files 

Processed resources are stored in bulk data files and streamed on demand when generating an instance. These files are stored in BulkData format (.ubulk and .uptnl).

BulkData (.ubulk) is the standard file format for binary blobs. It provides benefits like compatibility with content on demand, allows the use of optional data, has slightly faster load times, especially noticeable on big projects, and has better integration with other standard UE features.

On the other hand, it can generate a limited number of .ubulk files, which in some cases might produce worse patching results.

## Customizable Object

Some blobs of BulkData are so small that streaming them may be inefficient. It is possible to configure a size limit to decide which bulk data files will be streamed or embedded into the object. Embedded resources use additional memory but can improve performance.

The *Embedded Data Limit* setting in the Compilation Options sets the embedded data threshold. A value of 256 bytes usually provides a reasonable tradeoff.


# Customizable Object Instance Assets

TODO Rework

Instances are also packed into the build, but their size is usually negligible since they only contain parameter values.
These values are stored in a portable way to support adding, removing, and changing parameters in the source graph of the Customizable Object. At runtime, the parameters and values will be validated and updated.