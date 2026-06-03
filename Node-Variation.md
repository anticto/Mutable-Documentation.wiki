<img width="226" alt="image" src="https://github.com/user-attachments/assets/d95eb514-ce03-4b49-bb60-440e1e4ab4e3">

Changes the output value (of any type) depending on what [tags](Basic-Concepts#object-interactions) are active to the current instance or the [state](Basic-Concepts#states) is active. The selection by state is only available for variation nodes of some types of data, like Mesh Sections. The first matching variation is returned, or the default value if none matches. When several tag-based variations are active at once, the one with the lowest index is chosen.

## Node Properties

<img width="395" alt="image" src="https://github.com/user-attachments/assets/ceef363c-122a-4d27-a8b6-b43080571951">

**Type**: Select what properties are used to chose the variation. It can be active [tags](Basic-Concepts#object-interactions), or the [state](Basic-Concepts#states) of the current instance. This option is only available for variation nodes of some types of data, like Mesh Sections.

**Variations **(array)**:** Number of options defined.

**Tag **(array item)**:** Name of the state or tag that activates the corresponding variation.

