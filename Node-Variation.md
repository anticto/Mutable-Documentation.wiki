<img width="226" alt="image" src="https://github.com/user-attachments/assets/d95eb514-ce03-4b49-bb60-440e1e4ab4e3">

Outputs one of several input values depending on which [tags](Basic-Concepts#object-interactions) are currently active.

Each variation is defined in the **Variations** array (see Details panel) and exposes two input pins: a value pin (**Variation N**) and a string **Variation N - Tag** pin. Set the tag that activates the variation either by renaming the tag pin directly, or by connecting a [Static String](Node-Static-String) node to it. The **Default** input provides the value used when no variation matches.

The first variation whose tag is active is passed through to the output; if none match, the **Default** is used. When several tag-based variations are active at once, the one with the lowest index is chosen.