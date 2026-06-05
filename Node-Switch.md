<img width="365" height="257" alt="image" src="https://github.com/user-attachments/assets/a98958fb-98fe-4f82-8470-6f087b6511b8" />

Outputs one of several input values depending on the option currently selected by an enumeration. There is a Switch node for each data type (Mesh, Texture, Color, etc.), so its title reflects the type it handles — for example *Texture Switch* — and its output is of that same type.

Connect an [Enum Parameter](Node-Enum-Parameter) to the **Switch Parameter** input. The node then exposes one input pin per enum option, each named after that option. Whichever option the parameter currently selects is the value passed through to the output.

> [!NOTE]
> The option pins are not always shown automatically when the **Switch Parameter** is connected, or when the Enum Parameter's options change. Refresh the node to update the options.


