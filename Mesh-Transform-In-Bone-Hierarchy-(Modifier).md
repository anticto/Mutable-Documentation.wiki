<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/604054649-6eaf27b5-6f6b-432c-ba0d-722505cd3fcc.png" />

The [Modifier](Modifiers) version of [Mesh Transform In Bone Hierarchy](Mesh-Transform-In-Bone-Hierarchy): it applies the connected Transform to every Mesh Section selected by its tags, instead of to a single connected Mesh.

## Properties

This modifier has the common [modifier properties](Modifiers). In addition:

* **Bone Name:** Root bone used to select vertices. Vertices skinned to this bone or below are transformed.
* **Threshold Factor:** Vertex influences below this value are ignored when selecting vertices. Expressed as a fraction of the total skin weight, in the range `[0.0, 1.0]`.
