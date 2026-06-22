> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Modifiers).

---

Modifiers are a type of node that applies its effect to a number of other nodes in the entire Customizable Object structure. Modifiers can merge mesh sections, patch textures, clip meshes, etc. The way to decide *what* other nodes are affected, is by using *Tags*. They type of node that can be affected by a Modifier dependes on the type of modifier, but it is basically [Mesh Section Nodes](Node-Mesh-Section-(v5.5)).

<img width="393" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/3bd53257-3885-44ce-8f66-0a6429c9896d.png">

All modifiers have a common set of properties:

* **Required Tags** : Is a list of tags that other nodes must have so that the effect of this modifier is applied to them. If a modifier has no tags, it will not affect anything.
* **Multiple Tag Policy**: Decides what to do when more than one tag appears in the above list.
  * **Only One Required** : As long as the other node has any of the tags in Required Tags, the modifier will be applied to it.
  * **All Required** : The other node must have all the tags listed in this modifier in order to get its effect applied. It can have additional unrelated tags though.

Tags can be added by pressing the "plus" button and typing its name. A list of existing tags related to the current asset will appear as filtered suggestions.

Tags can be removed by pressing the "minus" button next to their name. 


