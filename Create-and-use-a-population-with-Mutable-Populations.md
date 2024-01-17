# Overview
This is an example about how to set up [Mutable Populations](https://github.com/anticto/Mutable-Documentation/index.html) and use a Population and its Population Classes.
The basic workflow is:

1. Create Customizable Objects (Covered in [other tutorials](https://github.com/anticto/how-to/index.html) and [documentation](https://github.com/anticto/index.html)).
1. Create a Population Class, defining which values its parameters can take, and how often. Repeat to create different Population Classes from the same or different Customizable Objects.
1. Create a Population choosing which Population Classes appear in it, and how often.
1. Use a Population at runtime to generate randomized Customizable Object Instances according to the properties defined in the Population.

# Population Class creation

This example covers the "Poor" CO

### 1.  Name the Population Class

For this example: Poor.

### 2. Choose a Customizable Object to base the class on
For this example: Bandit_forRPG.

### 3. Add tags to the Customizable Object

If it does not have them already.
For this example: Cheap, Expensive.

### 4. Add tags to the Parameter options

For this example:

4.1. Select the Parameter "Shirts":

* add "Cheap" to "None"
* add "Cheap" to "Basic"
* add "Cheap" to "Poor"
* add "Expensive" to "2nd"
* add "Expensive" to "3rd"

4.2. Select the Parameter "Shoes":

* add "Cheap" to "None"
* add "Expensive" to "Boots"

4.3. Select the Parameter "Trousers":

* add "Expensive" to "Leggins Officer"
* add "Cheap" to "Long"
* add "Cheap" to "Short Farmer"

4.4. Select the Parameter "Bandage Left Hand":

* add "Cheap" to "Forearm L"
* add "Cheap" to "Hand L"

4.4. Select the Parameter "Bandage Right Hand":

* add "Cheap" to "Forearm R"
* add "Cheap" to "Hand R"

4.6. Select the Parameter "Wrist Cover Left":

* add "Cheap" to "None"

4.7. Select the Parameter "Wrist Cover Right":

* add "Cheap" to "None"

### 5. Add tags to the class wide population tag lists

For this example: add "Cheap" to the White List, "Expensive" to the Black List.

At this stage, when you are at your own, it's recommended to start using the "Test Population Class" button. Each Constraint added reduces the randomness but gives more personality to the Population Class. It's a balance act that depends on the variety of your Customizable Object. In this tutorial, if you execute it now, you'll see that the poor folks have proper (miserable) clothing, but the other details don't match the image we are looking for. The colors are too cheerful, and some things are out of place.

### 6. Add characteristics for specific parameters

6.1. Add a Characteristic for the Parameter "Amulet" and a Constraint of type Bool:

Set 1 as the weight for False. Let 0 be the weight for True

6.2. Add a Characteristic for the Parameter "Slim/Fat" and a Constraint of type Range:

Add range and set 0.4 as the maximum range. Let 0.0 be the minimum range

6.3. Add a Characteristic for the Parameter "Shirt Color" and a Constraint of type Range:

Add range, set 0.33 as the maximum range, set 0.07 as the minimum range and set the range weight to 3
Add range, set 1.0 as the maximum range and set 0.85 as the minimum range

6.4. Add a Characteristic for the Parameter "Handkerchief Style" and a Constraint of type Discrete:

Choose the discrete value "Lines"

### 7. Create other Population Classes to add variety to the Population
For example, a Population Class can be made in the following simple steps:

Create a new Population Class using Bandit_forRPG, name it "Rich"
Add "Expensive" to the Population Class class-wide whitelist.

# Population creation

1. Create a Customizable Population asset.
2. Name it. For this example, "Townsfolk".
3. Add one element to class weights. For this example, set the class to Poor and the class weight to 9.
3. Add one element to class weights. For this example, set the class to Rich and let the class weight be 1.

# Population usage

From where you want to generate Customizable Object Instances, simply call "generate population" on a Population asset. You can choose how many are created in a single pass, and regenerate the same Customizable Object Instance for them from a seed. You can get the seed on each generated instance call.

![image](https://github.com/anticto/Mutable-Documentation/assets/7405808/9774bf78-20ed-4f37-a6c5-db1c7e227fc5)

The example implementation shown in the picture can be found in the Village demo project, "Infinite" level blueprint, in the "generate random characters" function.
How to do this is not included in this tutorial, as it heavily depends on the specifics of each project. But you can always switch the Population asset used in the village demo infinite level for your own Population to test things out fast.