
![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/90fc4c3a-b76d-4e24-88ab-174068647d3c)

## Function
Remove all the geometry in the chosen UV layout blocks from a mesh section.

## Use Cases

Avoid clipping problems with hidden geometry in assets that have been designed for UV-space clipping.

## Node Properties

This node is a modifier and has all the [[standard modifier properties|Node-Modifier-Properties]]. In addition to that, this node has the following properties:

<img align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/6426d293-785a-4567-ad8b-62a4e441f953">

**(Material dropdown):** The ancestor material asset from which the blocks will be removed.

**(layout selector):** Selection of the material layout blocks that are removed. Click on each block to toggle between the deleted (red) and kept (light yellow) states. The kept blocks are not modified in any way.

***

## Output Pins

**Modifier:** Modifier that will perform the mesh removal.