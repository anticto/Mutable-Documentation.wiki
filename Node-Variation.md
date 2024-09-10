![image](https://user-images.githubusercontent.com/7405808/234926809-88253316-ea63-4d97-b6ee-225a40cdbf20.png)
![image](https://user-images.githubusercontent.com/7405808/234927178-c9b6ac76-4a76-4b1a-b3de-7ed22e150d80.png)
![image](https://user-images.githubusercontent.com/7405808/234927217-88da95c3-f1b0-489f-8e11-5600353096e3.png)
![image](https://user-images.githubusercontent.com/7405808/234927281-7046f96e-e01c-444b-869a-a1b0aeb18699.png)


## Function
Changes the output value (of any type) depending on what [[tags|Basic-Concepts#object-interactions]] are active to the current instance or the [[state|Basic-Concepts#states]] is active. The selection by state is only available for variation nodes of some types of data, like Mesh Sections. The first matching variation is returned, or the default value if none matches.

## Use Cases
Allow to change certain parts of a customizable object depending on some external condition, like hiding half the hair and changing its textures around the border when a helmet is on.

## Node Properties

<img width="395" alt="image" src="https://github.com/user-attachments/assets/ceef363c-122a-4d27-a8b6-b43080571951">

**Type**: Select what properties are used to chose the variation. It can be active [[tags|Basic-Concepts#object-interactions]], or the [[state|Basic-Concepts#states]] of the current instance. This option is only available for variation nodes of some types of data, like Mesh Sections.

**Variations **(array)**:** Number of options defined.

**Tag **(array item)**:** Name of the state or tag that activates the corresponding variation.

## Input Pins
**Variation (index) [(name)]:** The value that are given if the current state name is the same as the variation name when the source are states. If the sources are tags, and any of the currently active customizable objects defines a tag identical to this variation name, these are the materials given. If the sources are tags and multiple variation names have active tags, this is the chosen variation only if it's the one with the lowest index among the active ones.

**Default:** The value that is returned if there is no matching variation.

## Output Pins

**(pin type name)**: The selected value according to the variation conditions (tags or states).