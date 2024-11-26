<p style="text-align:center;">
    <img src="https://github.com/LazrProductions/cuffed/blob/main/readme/handcuffs_large.png?raw=true" alt="cuffed logo" width = "128"/>
</p>

# Introduction
Welcome to the official documentation on how to make add-ons, more specifically adding custom restraints, for Cuffed.

<br/>
<br/>
<br/>
<br/>
<br/>

***

Please explore the example add-on for a more hands-on documentation on the Cuffed Restraints API.
There are headers in every class explaining exactly what it does and how to implement your own restraints. This add-on will be referenced throughout this documentation.

 > [Cuffed Example Add-On](https://github.com/LazrProductions/cuffed_example_addon)

<br/>
<br/>
<br/>
<br/>
<br/>

***

# Guide
An guide into creating your custom restraint class, creating a model for it, creating an item for it, and registering it for Cuffed to load.

## Custom Restraint Class
First thing to do when creating a restraint is to create a your restraint class. 

<br/>

### Extending an abstract restraint class

Depending on the type of restraint you want to create, this class must extend one of the following abstract classes:

* [AbstractHeadRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractHeadRestraint.java): A basic restraint that can be applied to the player's head.
* [AbstractArmRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractArmRestraint.java): A basic restraint that can be applied to the player's arms.
* [AbstractLegRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractLegRestraint.java): A basic restraint that can be applied to the player's legs.

It's self-explanatory how these parent classes differ, the different types only change what part of the player's body the restraint is equipped to, and what icon is rendered for it.

Read an in-depth description of the restraint class in the
[custom restraint class in the Cuffed example add-on](https://github.com/LazrProductions/cuffed_example_addon/blob/83f786358de32c29b76319a136a7034a6d985db4/src/main/java/com/lazrproductions/cuffed_example_addon/restraints/custom/DiamondHandcuffsArmsRestraint.java#L49)


<br/>

### Implementing [IBreakableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IBreakableRestraint.java) or [IEnchantableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IEnchantableRestraint.java)

