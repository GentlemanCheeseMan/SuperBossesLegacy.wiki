# Welcome to the Super Bosses wiki!
This wiki is going to start out pretty bare-bones but should contain all you need to get going!


To get started you need to know that Super Bosses is built off of [Mobs Properties Randomness](https://www.curseforge.com/minecraft/mc-mods/mobs-properties-randomness). The big advantage of this is it makes everything 100% customizable. If you want more information on what's possible please refer to the [MPR wiki](https://github.com/Insane96/MobsPropertiesRandomness/wiki)

## Modifying the Bosses
In the Super Bosses datapack you will find a **presets** folder and a **mobs** folder.

In the **mobs** folder you can modify the chance that a mob gets turned into a boss, with each type of boss having its own file defining its own chance.

In the **presets** folder you can modify the stats of the different kinds of bosses. All of the stats are plainly visible and it's as easy as changing the numbers to your liking.

Here are datapacks containing the default values (But remember you can always get the data straight from any mod by opening it like a .zip file and extracting the data folder!)

**Default datapacks:**

[super-bosses-datapack-1.18.zip](https://github.com/EMyGuy/SuperBossesLegacy/files/14234917/super-bosses-datapack-1.18.zip)

[super-bosses-datapack-1.19-1.20.zip](https://github.com/EMyGuy/SuperBossesLegacy/files/14234922/super-bosses-datapack-1.19-1.20.zip)

## Adding your own Bosses
Super Bosses provides a **Monsters** entity tag that by default will contain all mobs classified as Monsters in the games code. It will also be modified by the whitelist and blacklist in the Super Bosses config file. Using this tag you can really easily add your own bosses. 

I would recommend starting by copying one of the Super Bosses presets and going to the [MPR wiki](https://github.com/Insane96/MobsPropertiesRandomness/wiki) for all the ways to customize your boss. I've personally made bosses that breathe fire and I have an idea for a boss that plays a vine boom sound every time it hits you. The possibilities here are honestly insane.

If you would also like to modify their loot drops you can reference the LootJS script that's automatically generated in your minecraft instance at _**\kubejs\server_scripts\superbosses\superbosses_loot.js**_ (Do not modify this file directly! It gets reset every time you load your game!) or you can use MPR to add an additional loot table to your the mob, which would likely be more applicable for specialty types of bosses.



That's all for now. And remember, **have fun!** :)