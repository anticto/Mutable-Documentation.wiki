![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2beab476-d149-4422-b362-0a5c3ee02260)

***

## Function

Inverts the colors of a texture.

***

## Use Cases

Allows to invert the colors of a texture getting the opposite color. This node can invert a mask.

(NOTE) When this node's output is used on a constant and only used within a single Customizable Object, this node has the same performance than a manually inverted texture.

(WARNING) When the node output is used in some non-constant operation, the node uses less memory and more CPU than a manually inverted texture.

***

## Input Pins

**Base Texture:** Base texture to invert.

***

## Output Pins

**Texture:** Base texture with the colors inverted, channel by channel.
