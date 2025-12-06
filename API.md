If you want to access the status effects in your own mods, follow this set up to depend your mods on this mod.

# Set Up
```
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    modImplementation "maven.modrinth:deep-wound:{the_version}"
}
```

You also need to install a library mod in your development environment. It is published on Released, or you can click [here](https://github.com/The-best-cat/endurance-fabric/releases/download/duskywisp_library-v1.3.5%2B1.21.10/duskywisp_library-1.3.5+1.21.10.jar) to download it.

The library is included in the mod, so for normal players, you don't need it.

# Status Effects
The 2 status effects are in **EnduranceStatusEffects**. To access them, call:
```
you.addStatusEffect(new StatusEffectInstance(EnduranceStatusEffects.ENDURANCE, 200); 

me.addStatusEffect(new StatusEffectInstance(EnduranceStatusEffects.DEEP_WOUND, -1, 3);
```

# Damage Type
2 damage types are added in **EnduranceDamageTypes**. 

## DEEP_WOUND
This damage type is used to kill you when you lose all **BP**.  

You can call ```deepWound(World world, @Nullable Entity source, @Nullable Entity attacker)``` to directly get a damage source with this damage type.  

**Example:**
```
me.damage(world, EnduranceDamageTypes.deepWound(world, your_arrow, you), 5);
```

## BORROWED_LIFE
This damage type is used damage entities when **Borrowed Life** enchantment is triggered.  

You can call ```borrowedLife(World world, @Nullable Entity source, @Nullable Entity attacker)``` to directly get a damage source with this damage type.  

**Example:**
```
me.damage(world, EnduranceDamageTypes.borrowedLife(world, null, you), 10000);
```

# Potions
2 potions are added to **EndurancePotions**, both with enhanced and extended versions.

## ENDURANCE_POTION
This is the potion of **Endurance**. Comes with **ENHANCED_ENDURANCE_POTION** and **LONG_ENDURANCE_POTION**.

**Example:**
```
RegistryEntry<Potion> potion = Registries.POTION.getEntry(EndurancePotions.LONG_ENDURANCE_POTION);
you.equipStack(EquipmentSlot.MAINHAND, PotionContentsComponent.createStack(Items.POTION, potion));
```

## BLEEDING_POTION
This is the potion of **Bleeding**. Comes with *ENHANCED_BLEEDING_POTION* and **LONG_BLEEDING_POTION**.

**Example:**
```
if (you.getEntityWorld() instanceof ServerWorld serverWorld) {
    RegistryEntry<Potion> potion = Registries.POTION.getEntry(EndurancePotions.ENHANCED_BLEEDING_POTION);
	ItemStack itemStack = PotionContentsComponent.createStack(Items.SPLASH_POTION, potion);
	ProjectileEntity.spawnWithVelocity(SplashPotionEntity::new, serverWorld, itemStack, this, d, e + g * 0.2, f, 0.75F, 8.0F); //whatever the letters are
}
```