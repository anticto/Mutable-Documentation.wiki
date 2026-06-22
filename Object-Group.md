<img width="100%" alt="image" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/603504937-cc865208-5184-4a38-8636-4f9b87960cfb.png" />

When using this node in conjunction with [Child Object](Child-Object) node, they act as a [Switch](Switch) node. The **Group Type** defines how the different Child Object nodes can be activated:

* **Toggle:** Every Child Object in the group offers the option to be active, allowing any combination of them to be active at any time, including none or all of them.
* **All:** All the Child Objects of this group are active all the time. This group type does not define a parameter.
* **One:** One Child Object of this group must be active at any time, but only one. 
* **One or None:** Only one Child Object of this group can be active at the same time. 

In addition to the Type, this node also allows disambiguating priorities when merging bones and sockets with other Child Objects. The higher the value, the higher the priority.