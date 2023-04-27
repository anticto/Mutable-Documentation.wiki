![image](https://user-images.githubusercontent.com/7405808/234925322-acaa72d5-ac67-47f1-9bf3-71d58776f43f.png)

## Function
Exposes a value to the rest of its Customizable Object hierarchy.

## Use Cases
Modify multiple morphs that depend on a single value, like a slider that defines size of the character belly modifying the morphs of the base mesh and all the jackets.
Define a value useful for multiple customizable object children, like the team color changing the detail of many different clothing pieces worn by the character.

## Node Properties
<img align=left src="https://user-images.githubusercontent.com/7405808/234925723-2df2260a-6ffd-43bf-acf7-20954be315a8.png">

**Name:** Name of the exported value, to find it in an [[/w/mutable/unreal-engine-4/user-documentation/nodes/import-pin/|Import Pin Node]] of the same type.

## Input Pins
**Object:** Runtime value that will be exported to every Customizable Object [[/w/mutable/unreal-engine-4/user-documentation/nodes/import-pin/|Import Pin Node]] that selects this name on this Customizable Object. Each Export Pin Node kind only accepts a value of its same Type.
