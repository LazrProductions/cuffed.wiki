<p style="text-align:center;">
    <img src="https://raw.githubusercontent.com/LazrProductions/cuffed/refs/heads/1.20.1/readme/handcuffs_large.png" alt="cuffed logo" width = "128"/>
</p>

# Introduction
Welcome to the official documentation on how to make add-ons, more specifically adding custom restraints, for Cuffed.

<br/>
<br/>
<br/>
<br/>
<br/>

***

# Supported Versions

Cuffed >= 1.3.3
```
version   -   maven snippet
1.20.1    -   curse.maven:cuffed-899770:5937652
```

Lazr's Lib >= 1.1.1
```
version   -   maven snippet
1.20.1    -   curse.maven:lazrs-lib-1048285:5654672
```

<br/>
<br/>
<br/>
<br/>
<br/>

***

Please explore the example add-on for a more hands-on documentation on the Cuffed Restraints API.
There are headers in every class explaining exactly what it does and how to implement your own restraints. This add-on will be referenced throughout this guide.

 > [Cuffed Example Add-On](https://github.com/LazrProductions/cuffed_example_addon)

<br/>
<br/>
<br/>
<br/>
<br/>

***

# Guide
A guide into creating your custom restraint class, creating a model for it, creating an item for it, and registering it for Cuffed to load. This guide will just be the bullet points on it, and each step will point toward the example add-on where the detailed documentation is.

<br/>

### Creating restraint class

Depending on the type of restraint you want to create, this class must extend one of the following abstract classes:

* [AbstractHeadRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractHeadRestraint.java): A basic restraint that can be applied to the player's head.
* [AbstractArmRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractArmRestraint.java): A basic restraint that can be applied to the player's arms.
* [AbstractLegRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/AbstractLegRestraint.java): A basic restraint that can be applied to the player's legs.

It's self-explanatory how these parent classes differ, the different types only change what part of the player's body the restraint is equipped to, and what icon is rendered for it.

Read an in-depth description of the restraint class in the
[custom restraint class in the Cuffed example add-on](https://github.com/LazrProductions/cuffed_example_addon/blob/83f786358de32c29b76319a136a7034a6d985db4/src/main/java/com/lazrproductions/cuffed_example_addon/restraints/custom/DiamondHandcuffsArmsRestraint.java#L49)

<br/>

**Implementing [IBreakableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IBreakableRestraint.java) or [IEnchantableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IEnchantableRestraint.java)**

To make your restraint breakable and/or enchantable, you must implement [IBreakableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IBreakableRestraint.java) and/or [IEnchantableRestraint](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/base/IEnchantableRestraint.java) respectively. See the [example restraint at line 163](https://github.com/LazrProductions/cuffed_example_addon/blob/83f786358de32c29b76319a136a7034a6d985db4/src/main/java/com/lazrproductions/cuffed_example_addon/restraints/custom/DiamondHandcuffsArmsRestraint.java#L163) for detailed information on how to implement these classes.

<br/>

### Creating restraint item

A custom restraint can use any item, the item a restraint uses is retrieved from the
`public Item getItem();` function.

Using Cuffed's abstract restraint item classes allows restraints to be enchanted with the restraint enchantments, and gives them the "X Restraint" lore when hovering over the item.

* [AbstractHeadRestraintItem](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/items/base/AbstractArmRestraintItem.java)
* [AbstractArmRestraintItem](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/items/base/AbstractHeadRestraintItem.java)
* [AbstractLegRestraintItem](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/items/base/AbstractLegRestraintItem.java)


<br/>

### Creating restraint key

If the restraint uses a key, the key item MUST extend [AbstractRestraintKeyItem](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/items/base/AbstractRestraintKeyItem.java). This item is then retrieved from the restraint class by the
`public Item getKeyItem()` function. 
If you do not want your restraint to have a key, returning `null` in this function will allow the restraint to be taken off by sneak-clicking the player.


<br/>

### Creating restraint model

If you want your restraint to have a model rendered on the player who is restrained by it, you must create a model class similar to how you create model classes for entity models.

See the [example restraint model class](https://github.com/LazrProductions/cuffed_example_addon/blob/83f786358de32c29b76319a136a7034a6d985db4/src/main/java/com/lazrproductions/cuffed_example_addon/restraints/client/model/DiamondHandcuffsArmsModel.java) for an example of what a restraint model class should look like.

This model then must be referenced by a [RestraintModelInterface](https://github.com/LazrProductions/cuffed/blob/25b73f69b8fa9b63b43932e920163727dc57d2fc/src/main/java/com/lazrproductions/cuffed/restraints/client/RestraintModelInterface.java) inside your restraint class.
**(!) IMPORTANT: this subclass MUST be annotated with `@OnlyIn(Dist.CLIENT)` to keep the model from loading server-side!**

Then return your custom restraint's model class from the `public abstract Class<? extends HumanoidModel<? extends LivingEntity>> getRenderedModel();` function in this interface.


<br/>

### Registering restraints

To register your custom restraints you need to create an AbstractRestraint deferred register and register it like any other forge registry.

See the [example add-on registry](https://github.com/LazrProductions/cuffed_example_addon/blob/83f786358de32c29b76319a136a7034a6d985db4/src/main/java/com/lazrproductions/cuffed_example_addon/init/ModRestraints.java) for specific details.

Then after creating the registry, you simply register it with the forge event bus in your mod's main constructor.

<br/>
<br/>
<br/>
<br/>
<br/>

***

# Important notes

### Trouble detecting custom registries

As of `Cuffed 1.3.3` Cuffed has an issue detecting registries from add-ons, adding the following function to your main mod class will fix this:

    

    private void onRegister(RegisterEvent event) {
        // Temporary fix for Cuffed not recognizing custom registries
        IForgeRegistry<?> r = event.getForgeRegistry();
        if(r != null && r.getValues().size() > 0 && r.getValues().toArray()[0] instanceof AbstractRestraint) {
            if(r.getRegistryName().getNamespace().equals(MODID))
                RestraintAPI.Registries.register(r);
        }
    }

then registering this event in your mod's constructor:

    public MyMod() {
        ...
    
        // Temporary fix for Cuffed not recognizing custom registries
        modEventBus.addListener(this::onRegister);
    }

Hopefully this will be fixed in a future version.

### Debugging

To easily debug your custom registries, Cuffed has a debug command `/cuffed debug` with a bunch of functions to help.


### Plans

I plan on making breakable and enchantable restraints easier to make by removing the need to copy-pasta the many functions these implement.

I plan on adding better descriptions to all functions in the Cuffed mod, especially the base classes.



### Questions
If you have any questions please join our [discord](https://discord.gg/pwn35yhwrG) and I'll be happy to help.


<br/>
<br/>
<br/>
<br/>
<br/>

***

# End

Thank you for creating add-ons for my mod, I am so excited to see what you can create!