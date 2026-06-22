> [!WARNING]
> This page is for Mutable **v5.5**. A newer version is available — see [the v5.8 version of this page](Color-Arithmetic-Operation).

---

![image](https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/5255d655-e2a3-4304-883d-d89a37c34ee1.png)

***

## Function

Perform an arithmetic operation between two colors on a per-component basis.

***

## Use Cases

Combine two different masks into one, like adding a fraction of the roughness mask found under the sticker to add some surface detail.

***

## Node Properties

<img align="left" src="https://raw.githubusercontent.com/wiki/anticto/Mutable-Documentation/images/e7bc6687-118b-487b-96bc-e1fe9152557a.png">

(dropdown) 

**Operation:** Arithmetic operator that defines the process that will take place.

***

## Input Pins

**A:** Color used as left operand.

**B:** Color used as right operand.

***

## Output Pins

**Result:** Resulting color of applying the operator to the inputs A and B for each channel individually: R, G, B, and A.
