# FoodInfo
A FoodInfo Object consists of the food information.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import foodtweaker.FoodInfo;```

## Constructing FoodInfo
To construct an FoodInfo Object you can either feed it the IItemStack of an existing food or use the following paremeters <br />
```int healAmount, float saturationAmount, boolean isMeat, boolean alwaysEdible```<br /> 
Note: saturation is a modifier based on healAmount. So having healAmount being 2 and saturationAmount be 2.0f would result in 2x2.0F = 4 saturation bars. <br />
<br />
An example would be the following: <br />
```var beefInfo = FoodInfo(<minecraft:beef>);``` <br />
or <br />
```var beefInfo = FoodInfo(3, 0.3F, true, false);``` <br />
Which would create a FoodInfo object with the data of raw beef <br />

## Changing values
To change the values of an FoodInfo Object you can use the following methods:
<ul>
    <li>setHeal(int amount)</li>
    <li>setSaturation(float amount)</li>
    <li>setAlwaysEdible(boolean alwaysEdible)</li>
    <li>setMeat(boolean isMeat)</li>
    <li>setSanity(float amount)</li>
</ul>

```setSanity``` is available when [Sanity](https://www.curseforge.com/minecraft/mc-mods/sanity) is installed
<br />
An example would be: <br />

```var customInfo = FoodInfo(<minecraft:apple>).setHeal(8).setAlwaysEdible(true);``` <br />
The above would create a FoodInfo object based on an apple and make it heal more and be always edible)  <br />

## Applying changes
To change the food values of food using the FoodInfo object you can should import the ``Tweaker`` package using: <br />
```import mods.foodtweaker.Tweaker;``` <br />
<br />
An example would be: <br />
```Tweaker.changeFoodStats(<minecraft:golden_apple:0>, food);``` (Which would give the regular golden apple the food info of raw beef) <br />
changeFoodStats can also take in an IItemStack[] to mass change given stacks with the FoodInfo variable given. (starting from version 1.1.3)

## Example script
While testing I use the following [script file](https://pastebin.com/WdgekBad). It might be useful to anyone trying to look for an example :)