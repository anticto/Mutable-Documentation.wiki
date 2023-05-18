![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/bd89ed2a-4d2d-4560-a879-59b5f3e46572)

***

## Function

Define which morph targets will change their weights.

***

## Use Cases

If the amount of morph targets is big, it is recommended to use this node (with a [[/w/mutable/unreal-engine-4/user-documentation/nodes/mesh-morph-stack-application/ | Mesh Morph Stack Application]] node)  instead of using several [[/w/mutable/unreal-engine-4/user-documentation/nodes/mesh-morph/ | Mesh Morph]] nodes. You can find more information in this [[/w/mutable/unreal-engine-4/user-documentation/nodes/mesh-morph-stack-definition/|"How to"]]. 

***

## Node Properties

This node has no properties.

***

## Input Pins

**Mesh**: The skeletal mesh which contains the morph targets to modify.

**(Morph target name) Target**: Optional, when this pin is not connected to a float or curve node, the morph target will remain unaltered.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/dd32de67-e3a9-4e46-9e24-06d1498f9706)

***

## Output Pins

**Stack**: Stack definition with all the linked morphs prepared to be apply.
