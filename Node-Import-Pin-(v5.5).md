> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Import-Pin).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/234926426-1fc5e7c4-9b87-4df8-9bcc-55f8aaed7ca6.png)

## Function
Make use of a value defined elsewhere in this Customizable Object hierarchy.

## Use Cases

Modify the current object by a value that is defined at one of its ancestors, like the muscle mass of the character modifying the shirt normal texture applied.

==Node Properties==

<img align=left src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/234926482-e3056b8b-6c21-4165-86c8-4ef63a35cdef.png">

**(source Customizable Object dropdown):** The Customizable Object that has the export variable that this node imports.

**(export value name dropdown):** Name of the [Export Pin](Node-Export-Pin-(v5.5)) that this **Import Pin Node** imports.

## Output Pins

**Object:** Runtime value exported by the named parameter.
