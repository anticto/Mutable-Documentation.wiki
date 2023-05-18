![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/21186a36-f3df-45cc-b48f-9555d2e40775)

## Function

Exposes and defines a parameter offering multiple choices to modify the Customizable Object. Also defines a default one among them. It's abstract, does not define what type those options refer to. What exactly choses among is defined in one or multiple linked [[https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/nodes/switch/|switch nodes]]. Switch nodes of any combination of types can have their options defined by the same enum parameter. This allows changing textures, meshes, colors and numbers at the same time when a single enum parameter changes.

## Use Cases
Change a mesh that can have at most one version active at any time, like offer the option to chose what glasses is a character wearing, if any.
Change the emblem that's stitched to the shoulder-pad, knee-cap and shield of an armored knight.
Offer many different cybernetic implants to the ear area of a character, changing the mesh and the underlying texture at the same time for visual consistency.

## Node Properties

<image align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/2e22363e-3441-4463-9c0f-39fed4f4d026">

**Default Index:** Option selected by default, when none has been explicitly chosen. It refers to an index in the Values array below.

**Parameter Name:** Name of the enum parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

(array) **Values:** Options offered by this enum.
(array item) **Name:** Name of the option
(array item) **Parameter UI Metadata:** [[https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to this single enumeration option.

## UI Parameter Metadata

<image align="left" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/98fd375d-8774-428a-a052-4a5ea64f57ec">

[[https://work.anticto.com/w/mutable/unreal-engine-4/user-documentation/nodes/parameter-ui-metadata/|Metadata]] associated to the whole enumeration parameter.

## Output Pins

**Value:** Enumeration defined by this parameter. It signals what option is currently chosen to all the nodes that take it as input.
































































