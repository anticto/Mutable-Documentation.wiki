Please read the [Create projected tattoos or stickers](Create-tattoos-and-stickers-projected-in-a-character) section before reading this one. This section describes some issues that may arise implementing complex image projection with nodes and the solutions Mutable provides to streamline the process. There's a complementary guide for programmers [Multilayer projection programming](https://github.com/multilayerprojectionprogramming/index.html).

The multilayer functionality only works with switchable parts that are implemented in child objects and use their own material nodes (not extend material nodes).

It's much easier to implement if all the switchable parts share a common base UE4 material.

## Overview

Some games may need a lot of stickers, so creating nodes for each and every one of them can be cumbersome and create huge graphs. In fact, it may even be unknown during development how many will be needed because it could be up to the player to decide how many are wanted.

On top of that, the surface onto they have to be projected may even be unknown, or even not exist yet! That is the case with switchable parts. You may want to project an image onto the jacket the player is wearing, but that jacket is switchable at run-time. Duplicating the nodes required for projection for each and every jacket is just too much work.

Multilayer sticker projection is Mutable's solution for both of these problems. With just one node, this system will let you set up multiple layers of stickers, on any item of a group. For example, instead of having to add projection nodes to every single jacket in the project, you just have to connect one node to the jacket group node in the Customizable Object root asset, and you will get multiple layers of stickers on any jacket.

1. Open the base Mutable asset of a character, for example Bandit_forFPS. Then add a "Group Projector Parameter" node to the graph, and connect it to the Group node you want to put the stickers on, for instance, the shirts. If the group node doesn't have an orange pin input to connect to, right-click on it and refresh it to make it appear.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/24fc0ef7-2c32-48e0-8416-e73fee2ac033)

2. Then select the "Group Projector Parameter" node, and fill in its properties. Give it a unique parameter name:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/24fc0ef7-2c32-48e0-8416-e73fee2ac033)

3. Also specify which textures will be available as options to be projected as stickers. For each sticker, select one texture and give it a name:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/a977e1eb-43cf-463c-a013-c3278b3cda8c)

Optionally textures can be added using a Data Table. See [Option Images Data Table](https://github.com/anticto/Mutable-Documentation/wiki/index.html@__print__=1.html#option-images-data-table) section below.

4. To perform editing of the projectors on characters that are not in the default T-pose in a customization lobby, fill up the "Option Poses" array. Set the name and the UE4 pose asset in each element.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b23f7064-3d76-4fa7-879a-ceb9503796ec)

5. It's absolutely necessary to specify which channel of the UE4 base cloth material used by the shirts/items will be used to overlay the stickers. That means that the UE4 material used by the shirts/items needs a possibly new channel that overlays the stickers onto the base material texture. First specify the name of the new channel as "StickerLayer":

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3acf7174-bc8a-4893-8263-e24c32fc4f2d)

6. Then open the UE4 common base material or materials used by the shirts/items (M_Bandit_forFPS_Shirt_Basic in this case) and add a "StickerLayer" texture parameter with a completely black and transparent texture by default, and blend it inside the material, for instance with the base color:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0108b8a1-5d9d-4e9c-9727-ffee1943b5e8)

7. Important! If you change a base material to add a StickerLayer channel, the Mutable Material nodes in each shirt/item will not get the change automatically. They should have to be manually refreshed in each Mutable shirt/item child asset, but Mutable offers an automated solution, right-click on the shit/item group node and click on "Refresh all material nodes in children", then save all modified assets:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/3034ae1d-dc0d-45b4-9b75-e6ec80a736ac)

8. After all these steps, recompile the Mutable base character and when it finishes you should get the new Multilayer Sticker projector on the preview viewport:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/b1b39ccc-04af-4a3b-b3db-e234f1eb14bb)

9. Just press the AddLayer button and a row of projector controls will appear below it. Use them to place and control the sticker:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/dad8c67b-5cf7-49e1-b237-08170924404d)

10. Press the AddLayer button multiple times to add multiple stickers, and the projector controls to change the stickers, their type, their placement, opacity and projection pose. If you change the pose, it only affects the projection calculations but not the character's pose in the viewport. Drag and drop a pose asset to the viewport to set the character's pose.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/0cfb0697-b63f-4122-b129-97f88ada0f7d)

11. Set the reference texture property in the "Group Projector Parameter" node to let Mutable know what properties the generated projection textures should have (compression, sRGB, etc.).

### Option Images Data Table

To share multiple textures between multiple projector nodes, a Data Table can be used.

1. Create a Structure:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/99683950-94d9-4bce-be19-8a2565bb0951)

In this example, the Structure has been named DataTableStructure.

2. Open it and create a new Variable:
* Define a column name to be used later as a reference
* Use Texture as the column type

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/2ba6610f-f426-4a7c-88dd-032630215c70)

In this example, the column has been named TexutreColumn.

3. Create a Data Table using the previously created Structure as row structure:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/73019841-c2b0-4b71-9397-549c9805beba)

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/969455b2-a2c5-4c45-bac6-348dc3b4433a)

In this example, the DataTable has been named DataTable.

4. Populate the Data Table with different textures:

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/7b46a359-f57c-477a-ab50-e18a380bc263)

The names of the Data Table rows will identify the stickers and will be used as Option Names.

5. Configure the Group Projector Parameter to use the Data Table:
* Select the Data Table (Option Images Data Table):
* Specify the column of the Data Table (Data Table Texture Column):

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/028fcfde-6605-4c2b-98c3-834fcd049aa5)

Textures in the Option Images Data Table have priority over textures in the Option Images property if they share the same option name.
If using Option Images Data Table, remember to set the column name where to look for the textures (Data Table Texture Column).