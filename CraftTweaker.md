# FoodInfo
A FoodInfo Object consists of the food information.

##  Importing the package
To properly use the Object you should import the package using the following import: <br />
```import foodtweaker.FoodInfo;```

## Constructing FoodInfo
To construct an FoodInfo Object you can either feed it the IItemStack of an existing food or use the following paremeters <br />
```int healAmount, float saturationAmount, boolean isMeat, boolean alwaysEdible```<br /> 
<br />
An example would be the following: <br />
`var beefInfo = FoodInfo(<minecraft:beef>);` <br />
or <br />
`var beefInfo = FoodInfo(3, 0.3F, true, false);` <br />
Which would create a FoodInfo object with the data of raw beef <br />

## Changing values
To change the food values of food using the FoodInfo object you can should import the ``Tweaker`` package using: <br />
``import mods.foodtweaker.Tweaker;`` <br />
<br />
An example would be: <br />
``Tweaker.changeFoodStats(<minecraft:golden_apple:0>, food);`` (Which would give the regular golden apple the food info of raw beef) <br />