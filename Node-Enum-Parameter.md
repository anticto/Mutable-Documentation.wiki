<img width="964" height="482" alt="image" src="https://github.com/user-attachments/assets/d64384d3-fd89-4767-a050-3058bdfb70bb" />

Exposes a parameter offering multiple choices to modify the Customizable Object. It also defines a default value. It's abstract, it does not define what type those options refer to. It is usually linked to a [switch nodes](Node-Switch). This allows changing textures, meshes, colors and numbers at the same time when a single enum parameter changes.

## Properties

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/dab3d7c0-9b94-490c-89d6-b00d7eafd75a">

* **Default Index:** Option selected by default, when none has been explicitly chosen. It refers to an index in the Values array below.

* **Parameter Name:** Name of the enum parameter defined by the node. It has to be unique within all the parameters in this customizable object hierarchy. Used when coding or within blueprints to refer to this parameter.

* **Values:** Options offered by this enum.
* **Name:** Name of the option
* **Parameter UI Metadata:** [Metadata](UI-Metadata) associated to this single enumeration option.



