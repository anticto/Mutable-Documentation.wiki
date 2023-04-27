![image](https://user-images.githubusercontent.com/7405808/234926809-88253316-ea63-4d97-b6ee-225a40cdbf20.png)
![image](https://user-images.githubusercontent.com/7405808/234927178-c9b6ac76-4a76-4b1a-b3de-7ed22e150d80.png)
![image](https://user-images.githubusercontent.com/7405808/234927217-88da95c3-f1b0-489f-8e11-5600353096e3.png)
![image](https://user-images.githubusercontent.com/7405808/234927281-7046f96e-e01c-444b-869a-a1b0aeb18699.png)


## Function
Changes the materials given depending on what tags or state is active.

## Use Cases
Allow to change certain parts of a customizable object depending on some external condition, like hiding half the hair and changing its textures around the border when a helmet is on.

## Node Properties

<img aling=left src="https://user-images.githubusercontent.com/7405808/234926942-3b9331be-ca5f-4d1c-8d8c-f14adc269372.png">

**Type **(type dropdown)**:** Allows to change the source of the selector, either a state from the customizable object or a tag.

**Variations **(array)**:** Amount of options defined.

**Tag **(array item)**:** Name of the state or tag that activates the corresponding variation.

## Input Pins
**Variation (index) [(name)]:** The materials that are given if the current state name is the same as the variation name when the source are states. If the sources are tags, and any of the currently active customizable objects defines a tag identical to this variation name, these are the materials given. If the sources are tags and multiple variation names have active tags, this is the chosen variation only if it's the one with the lowest index among the active ones.

**Default:** The materials that are given if there is no matching name.

## Output Pins

**Material**: All the materials connected on the currently chosen variation input pin, or to the default input when none apply. If multiple tags are defined at the same time, only what is connected to the lowest index among the current valid ones will be in the output. Runtime modifiable.