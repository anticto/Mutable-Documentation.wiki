<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/603496160-6ae06fa8-654d-43b4-875f-d171a8313af7.png" />

Outputs one of several input values depending on which [tags](Basic-Concepts#object-interactions) are currently active.

Each variation is defined in the **Variations** array (see Details panel) and exposes two input pins: a value pin (**Variation N**) and a string **Variation N - Tag** pin. Set the tag that activates the variation either by renaming the tag pin directly, or by connecting a [Static String](Static-String) node to it. The **Default** input provides the value used when no variation matches.

The first variation whose tag is active is passed through to the output; if none match, the **Default** is used. When several tag-based variations are active at once, the one with the lowest index is chosen.