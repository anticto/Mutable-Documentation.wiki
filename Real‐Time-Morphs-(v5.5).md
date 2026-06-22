> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Real‐Time-Morphs).

---

# Transfer real time Morph Targets

In addition to support baked morphs [See [Morph Node](Node-Mesh-Morph-(v5.5))] Mutable can also add
regular morph targets to the generated meshes. 

This feature needs to be enabled per CutomizableObject in its compilation
options. Go to the Object Properties tab -> Compile Options -> Enable Real Time
Morph Targets.
![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2d520025-e0c1-4588-b07d-c0a2c3052928.png)

Once enabled, any selected morph target present in a skeletal mesh participating of a
generated mutable skeletal mesh will be added to that mesh. If a morph target is present with
the same name in multiple meshes composing the generated mesh, the morph
targets will be merged so that all affected vertices will be driven by the same
curve.

## Morph target selection

### SkeletalMesh Node
The simples way to select which morphs targets need to be considered is in the
SkeletalMesh node.  In the Node's properties view, a list of all morphs targets
found in the SkeletalMesh is shown.  There individual or all morph targets can
be selected.
![Screenshot 2024-09-09 103013](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/3702bc39-14ce-432c-a50e-cccbb1d145dc.png)


### Tables
When working with data tables, we don't have a list where morph targets can be
selected.  In this case, the default SkeletalMesh, set in the data table
struct, is used to determine which morph will be selected. If the morph target
name is present in the default skeletal mesh list of morph targets then the
morph is selected for all skeletal meshes in the table.

### Global Selection
Sometimes it is useful to select all morph targets with a specific name for all
meshes in the graph.  Going to all SkeletalMeshes nodes in the
CustomizableObject and selecting manually one particular morph target can be
cumbersome and error prone if the graph is very large or has a lot of sub
graphs. To help with these cases, a list of override selected morphs can be edited
at the graph root Base Object node properties panel. This list allows to override the 
morphs target selection in the SkeletalMesh nodes globally. Each entry is composed of 
a morph target name and a selection override with three values, No Override, Enable or Disable. No
Override is the default option and indicates the Nodes selection will be used.
Enable and Disable force all morph targets with that name to be enabled or
disabled regardless of the Node selection. If a more fine tuned per skeletal mesh
override is needed, a list of per skeletal mesh overrides can be specified.
The skeletal mesh override value always has preference over the morph target
override, so if a mesh does not need to override the morph target then the mesh
name should not be in the list.

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a477fb8f-73a4-49a7-a492-839fd29b57ab.png)


## Additional considerations
The realtime morphs targets that will end in the mutable generated meshes are
regular SkeletalMesh morph targets and so the same workflows apply. For example, to
check which morphs are being used for a particular CustomizableObjectInstance
the best option would be to inspect the SkeletalMesh generated using the
SkeletalMesh viewer Morph Target Preview tab. 

