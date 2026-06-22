> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Use-Data-Tables-with-Table-Nodes).

---

## How to use table nodes

This article explains how to create and use a [Table Node](Node-Table-(v5.5)) to create variations of objects with similar characteristics.

### Required Assets
There are two assets required to create a Table Node :

* **UStruct:** This asset will determine the row structure and default values of our Data Table. Each variable of this Struct will generate a new column in our Data Table. Also, this asset allows us to select the Default Asset which helps to set similar properties between all the assets of the same column.

![image8](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/88b09d65-bccc-4809-bbfa-ffcab6e50801.png)

* **UDataTable:** This asset will store all the asset of the different parameter options. Each column can represent a pin in our Table Node and each row an option for our objects. 
>Check the node documentation to see which types of columns generate a pin.

![image24](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8802dd73-ffda-49ee-8bc0-e79aa65c6867.png)


### Mesh Variation
> [!IMPORTANT]
> There are some conditions to work with Skeletal Meshes within Table Nodes:
> * All Skeletal Meshes of the same column should have:
>   * Same number of LODs.
>   * Same number of Materials.
>   * Same Mesh Section structure (Mesh sections must be in the same position).
>   * Same Layout block Structure. Meshes of the same row share the same layout block structure.

If we want to create a mesh variation with a Node Table first, as we said, we need to create first a UStruct and then a UDataTable. To create a UStruct we just right click on the content browser and then we type "struct" in the context menu that has appeared (Context Menu -> Blueprints -> Structure). We are going to name it "ExampleStruct". If we click on it to open the asset, we will see two tabs:

* **Structure:** In this tab we are going to define the structure of our data table by pressing the "+ Add Variable" button.
* **Default Values:** In this tab we are going to define the default values for each variable of the struct.
> [!Warning]
> All UObject variables of the struct must have a default value, otherwise the variable won't appear in the node.

![image5](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8a5f4e62-30ea-4d35-820d-34971726fa0d.png)

As we already have a default variable created we are going to use it for our mesh. To do so, we have to select the drop down menu which specifies the type of our variable. We are going to search for Skeletal Mesh and the create a **Soft Object Reference". We are going to name our mesh variable "Hair Mesh" which would be the name of the column in our Data Table and the name of our pin in the Table Node.

![image14](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/51663501-d35e-4156-bfcb-03c0f3f9089b.png)

Once we have our first variable, we have to select a Default Value for it in the "Default Values" tab. Take into account that the Default Variable will be the reference mesh for all the meshes of the same column of our Data Table. That means that all the meshes of the same column will have the same Layout and also they should have the same amount of LODs and Materials (Sections). I will select the asset "Bandit_Hair_Backwards" for this example.

![image21](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/38b75c45-b1b6-4afc-8787-5c94b3afe1b9.png)

At this point we already set up our Structure. Now it's time to create and set up our Data Table. To do so, we right click on the content browser and we type "Data Table" in the context menu (Context Menu -> Miscellaneous ->Data Table). We are going to name it "ExampleDataTable". If we open it, we will see that there are three tabs:

* **Data Table:** This tab shows the information of each row and columns of the table. Right now there are two columns, one for the name of the row "Row Name" (automatically generated) and another one for the variable that we just created in the Structure "Hair Mesh".
* **Data Table Details:** Tab with some information of the table. We are going to ignore it.
* **Row Editor:** Tab to select the assets that we want to use for each row.

![image10](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/7845f0fc-a0ba-41db-97fc-31eabedf02be.png)

Now is time to fill our Data Table to create some mesh variations. To do so, first we have to add a new row by clicking on the "+ Add". This will create a new row with the default values. We are going to keep the mesh with the default value and we are going to change the row name to "Backwards". This name is the one that will appear in the variation selector of our UI.

![image22](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/2e78c1bd-bc44-4506-bbdc-3d873531a754.png)

We are going to create two new rows with the following Skeletal Meshes: "Bandit_Hair_Greek" & "Bandit_Hair_Sir".

![image19](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/d78bd6c9-b653-4bec-bd75-18f8ecf0fe93.png)

Now we have our Data Table set up. It is time to create our Customizable Object and test our Table Node. We are going to name our Customizable Object "TableNodeCustomizableObject". Once we have opened our Customizable Object, we need to create two nodes: a Table Node and a Material Node.

![image9](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/c6ed435b-d5a4-415e-b167-1f7ec2f1cf6b.png)

Our Table Node doesn't have any pin because it doesn't have any Data Table assigned. To select a Data Table for our Table Node we have to click on the node and then fill the property Table, in the Node Properties tab, with our Data Table "ExampleDataTable". We will name the parameter as "Hair".

![image12](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/96b78dd2-b44b-4e46-a77d-66044e39a890.png)

We will see how the node refreshes automatically after select the Data Table and our mesh pins appear.

![image6](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/18072c21-9d61-4836-945b-7b0e09a72f64.png)

Now we can connect the first LOD pin to the Material Node and connect the Material Node to the Base Object Node. We will select the material "HairMaterial" for our Material Node and then we will compile our Customizable Object.

![image17](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/67d76b4b-d55c-412e-8f7b-21538121792d.png)

#### Results
<img width="646" alt="image27" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e5a9c59c-d2f1-424c-a20a-80274bc388c2.png">

### Texture, Colors and Float Variations
We can see in the results of the previous example that there are some visual artifacts in the Greek and Sir meshes. This is because we are using the same textures (Roughness, Normal, Details) for all the meshes and we should not. With the Table Node we can also create texture variations. To do so, we are going to create three new Texture 2D variables (Soft Object References) in our struct, one for each texture of the material (Roughness, Normal, Details). The default values would be: "Bandit_HairBackwards_D", "Bandit_HairBackwards_N", "Bandit_HairBackwards_R". We will also add a color variation to distinguish each type of hair. To do so, we will have to create a Linear Color variable and we will let the black color as default.

![image25](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/b9af4989-ca35-489a-b240-e08feeb1a925.png)

Each new variable has created a new column in our Data Table, let's fill each row with the corresponding textures and colors. For the backward hair we will use the default values. For the greek hair we will us a brown color and the following textures: "Bandit_HairGreek_D", "Bandit_HairGreek_N", "Bandit_HairGreek_R". For the Sir hair we will us a white color and the following textures: "Bandit_HairSir_D", "Bandit_HairSir_N", "Bandit_HairSir_R".

![image7](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a3bd2b51-0249-435b-b553-a8575f50674a.png)

If we refresh our Table Node our new pins will appear.

![image15](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/1baabbd3-6137-4153-8453-4b938ad6b433.png)

Let's connect these textures to our Material Node and compile. For the color parameter of the Material Node we will generate a texture by linking our color parameter and the Texture_D to a Texture Layer Node.

![image18](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/694154f8-6ca1-4758-9504-3a3f2a029a0c.png)

We could also use a float variable to control some float parameters of the material, like the metallic parameter.

![image26](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/b7969d4f-1456-4bf6-a9dd-aa727e248e92.png)

> [!Note]
> We can convert a Mutable Texture to a Passthrough Texture using the pin viewer or by right-clicking on the Texture pin that we want to change. This also works to convert a Passthrough Texture to a Mutable Texture.

<img width="500" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/3c8e1160-8936-42c9-80dc-9d0f62fc966c.png">
<img width="500" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/a38fc5c6-77cf-4faf-aa2a-bc8336515579.png">

#### Results
<img width="928" alt="image3" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/f474cbb2-024b-4483-811d-948634366b86.png">


### Using Material Instances as Presets 
We can use material instances to clean a little bit the graph and have better control of the variations. To do so, we are going to delete all the textures, floats and color variables from our structure. Then, we will create a material instance variable (Soft Object Reference). We are going to name it "Hair Material".
However, before selecting a material instance, we have to create them. We will create three material instances from our material "HairMaterial": "HairMaterialBackwards", "HairMaterialGreek" and "HairMaterialSir". In each of this instances we will modify the parameters to match the values from the last example.

![image16](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/8e2ca8b2-cc47-46eb-bb91-a782c2c28bce.png)

![image2](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/5fa504c1-6968-4cc7-a95c-f7bea9cab398.png)

Now that we have our material instances, we have to select a default value (we will use the "HairMaterialBackwards") for our Structure and then, fill the values of our Data Table rows. Once we have all set up, we will have to refresh our Table Node. All the texture pins will disappear and a Material Pin will appear. Link this material pin to the Table Material pin of the Material Node and compile.

<img width="928" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/5c3f310a-58c2-4df4-a786-ae0ff7b74963.png">

<br>

<br>

> [!Important]
 All the instances of the row should be instances of the same material. If we need to use instances that have a different parent, we have to check the option **Disable Table Materials Parent Check** (Compile Options section). If we check that option we have to be sure that the material parameters that are going to be modified have the **exact** same name in all the parent materials.

<img width="500" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/4aad008d-ddad-4901-84d1-7cf03946943e.png">

<br>

<br>

> [!Important]
> The reference material of the Table Node must have the same parent than the material set in linked Material Node.

#### Results
<img width="928" alt="image3" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/741c6543-9698-4616-b953-98b2e4ed7f7d.png">

### Animation Instances, Animation Slots and Animation Tags
We can select which animation instance, an animation slot and animation tags we want to use for each Skeletal Mesh row. To indicate which animation properties will use each skeletal meshes of a column, we have to create three new variables in our Structure: an UAnimInstance, which has to be a Soft Class Reference, an Integer variable and a UGameplayTag.

![image4](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e2bd2892-c165-482f-b921-5a0f9c98c8ba.png)

> NOTE: We won't see new pins in our Table Node because these variables do not need a pin to work.

Once we have added these new variables, we can fill the information in the Data Table. Then, to indicate which animation instance, slot index and tags uses a skeletal mesh, we have to use the Table Node properties tab. In the "Animation Properties" section we will see that if we select a mesh column in the "Mesh Column" parameter, three new comboboxes will appear. In this comboboxes we can select the columns that contains our information. These comboboxes are type specified so, for example, the option "Animation Blueprint Column" will only show columns of type UAnimInstance. Each Skeletal Mesh of the column will use the Animation Instance, Animation Slot and Animation Tags of its row.

> [!Note]
> We can have more than one column of each type in our Data Tables.

![image11](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/01314a4d-5a5b-4072-9540-61b537024e08.png)


