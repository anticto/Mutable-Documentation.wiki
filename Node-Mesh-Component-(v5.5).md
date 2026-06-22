> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Skeletal-Mesh-Component).

---

<img width="150" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/85b32371-cc5d-4de6-8726-f1e273c9e5ce.png">
<img width="150" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8298897e-81b8-410b-98fa-90b669b76e35.png">


## Function
Represents a Skeletal Mesh Component with a Mutable generated Skeletal Mesh. 

Mutable will automatically populate Skeletal Meshes in existing Skeletal Mesh Components if they are tagged with a _UCustomizableSkeletalComponent_ or a _UCustomizableObjectInstanceUsage_. Here you can see an example UActor Blueprint configuration:

<img width="625" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/addff2fb-e60f-45c2-b9c4-c5f7c157cb5a.png">

## Node Properties
<img width="394" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/f1424cf3-a8d9-4777-a054-076efca3105e.png">

* **Component Name:** Unique name of the component. Gameplay code will reference this name.
* **Reference Skeletal Mesh:** See [Reference Skeletal Mesh](Basic-Concepts-(v5.5)#reference-skeletal-mesh) section.
* **Num LODs:** How many LODs the generated Skeletal Mesh will have. See Auto LOD Strategy below.
* **Auto LOD Strategy:**
    * **Only manually created LODs:** Only LOD with connections will appear in the generated Skeletal.
    * **Automatic from mesh:** Automatically populates lower resolution LODs. See Automatic from mesh section.
    * **Inherit from parent component:** Invalid. Only valid in Add To Mesh Component nodes.
* **Bones To Remove:** Per LOD, remove bones. It transfer the removed bones skin weights to their parent bone.

### Automatic from mesh
This Auto LOD Strategy automatically generates lower resolution LODs using those found in connected Skeletal Mesh nodes. Here is an example of what this setup would be equivalent to:

<img width="600" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/6197912e-3a0f-4870-9ddd-33e0dbe7a550.png">
<img width="600" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2430b4e1-564a-40fb-8f0e-a2e6a5b48fd4.png">

Notice that Skeletal Mesh LODs 0-3 are not used due to being higher resolution than the initially connected LOD (LOD 4). Also Mesh Component LOD 4 is not automatically connected since there are no more Skeletal Mesh LODs available.

## Input Pins
* **LOD _n_:** Adds all connected Mesh Sections to the component's _n_ LOD.

## Output Pins
* **Component:** If connected, activates this node. The activation can be conditionally using Switch, Variation, and Group nodes.

