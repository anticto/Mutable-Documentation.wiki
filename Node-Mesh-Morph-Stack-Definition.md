<img width="100%" alt="image" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/bd89ed2a-4d2d-4560-a879-59b5f3e46572" />

Provide a simple workflow to assign weights to a large number of morphs targets in a mesh.

When the number of morph targets to apply to a mesh is large, prefer this node (together with a [Mesh Morph Stack Application](Node-Mesh-Morph-Stack-Application) node) over using several [Mesh Morph](Node-Mesh-Morph) nodes.

## Properties

This node has no properties.

The **Mesh** input provides the skeletal mesh that contains the morph targets to modify. For each morph target, a **(Morph target name) Target** pin is exposed; these are optional, and when a target pin is not connected to a float or curve node that morph target is not applied.

<img width="100%" alt="image" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/dd32de67-e3a9-4e46-9e24-06d1498f9706" />

