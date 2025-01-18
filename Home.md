# Yet Another World Protector

Yet Another World Protector, or YAWP for short, is a server-side mod (plugin), for Fabric, Forge and NeoForge, which allows you to protect your creations against various different events/actions of players, mobs and the environment.

It was inspired by the forge mod [WorldProtector](https://www.curseforge.com/minecraft/mc-mods/worldprotector) and the [WorldGuard](https://dev.bukkit.org/projects/worldguard) plugin.

***The mod is currently in its beta state and active development - with many features not yet implemented, but to come. These features will, beside others, include most of the things you know from WorldProtector and WorldGuard.***

## Supported Minecraft/Modloader versions

This is available for Minecraft versions 1.16.5+. If you are living in the past and are looking for a version for Minecraft 1.12.2 (Forge), try using [WorldDefender](https://www.curseforge.com/minecraft/mc-mods/world-defender).

**Note**:
- The latest YAWP version (**0.5.0-beta1**) is available for the versions marked with :heavy_check_mark:
- The Wiki is up-to-date with the latest version. So if you are using an earlier version, things might be different. If you have questions visit the discord server and ask for help - thanks!

| MC-Version |               Forge                |        NeoForged        |         Fabric          | Hybrid (Magma/Mohist/etc.) |
|:----------:|:----------------------------------:|:-----------------------:|:-----------------------:|:--------------------------:| 
|   1.16.5   | :heavy_check_mark: (0.0.4.1-beta5) |           :x:           |           :x:           |          No! :x:           |
|   1.18.2   |      :ballot_box_with_check:       |           :x:           | :ballot_box_with_check: |        Please, :x:         |
|   1.19.2   |      :ballot_box_with_check:       |           :x:           | :ballot_box_with_check: |         don't :x:          |
|   1.19.3   |      :ballot_box_with_check:       |           :x:           | :ballot_box_with_check: |          ask :x:           |
|   1.19.4   |      :ballot_box_with_check:       |           :x:           | :ballot_box_with_check: |          for :x:           |
|   1.20.1   |         :heavy_check_mark:         |           :x:           |   :heavy_check_mark:    |          it! :x:           |
|   1.20.2   |      :ballot_box_with_check:       |           :x:           | :ballot_box_with_check: |         Thank :x:          |
|   1.20.4   |                :x:                 | :ballot_box_with_check: | :ballot_box_with_check: |          you :x:           |
|   1.21.1   |         :heavy_check_mark:         |   :heavy_check_mark:    |   :heavy_check_mark:    |          very :x:          |
|   1.21.4   |         :heavy_check_mark:         |   :heavy_check_mark:    |   :heavy_check_mark:    |         much! :x:          |


### Legend

- :heavy_check_mark: - actively in development
- :ballot_box_with_check: - available, but no longer updated/maintained
- :x: - not available
- :soon: - in progress

***
# [Regions](Regions)

YAWP provides three different types of regions to protect your server: 

## [*The* Global Region](Regions-Global)

The Global Region is the region which is parent to **all** Dimensional Regions. Most things you are familiar with from Dimensional Regions work the same way with the Global Region.

## [Dimensional Regions](Regions-Dim)

Dimensional Regions have no area restrictions. Dimensional Regions work like Local Regions, but are tied to a whole dimension. They can have owners, members, flags and have a state.

Dimensional Regions **can't** be created manually. They are in fact automatically generated with each new dimension. The first Dimensional Region for the overworld is created when the server is created. The following Dimensional Regions are created whenever a player travels to a new dimension, thus creating the new dimension with their respective Dimensional Region.

## [Local Regions](Regions-Local)

With Local Regions you are able to define areas in your world, which you want to protect from certain actions/events which are caused by players, other entities or the environment. You are able to define separate owners and members for owners by assigning vanilla teams and specific players to the region.

The area of a region is defined by a Cuboid shape (more shapes are planned for the future!). They also have a priority to manage overlapping regions.

You can add [Flags](Flags) to these regions to prevent various actions and events.

***
# [Flags](Flags)

Flags are basically rules you can add any region. If the flag is initially defined, it prevents the defined action associated with the flag. 

Take a look at the [Flags](Flags) page for more details about flag management.

There will be more flags (and type of flags) in the future. If you have a suggestion for a flag, feel free to add it to the suggestion list on [github](https://github.com/Z0rdak/Yet-Another-World-Protector/issues/66) or share your idea in the **#suggestions** channel on discord.
***
# Groups

Regions can have owners and normal members. Owners are allowed to manage the region and bypass the flags, members are only allowed to bypass the flags set in the region. 

Owners/Members can be individual players or a [team](https://minecraft.fandom.com/wiki/Commands/team).

This allows you to create regions and assign players as their owners. They can then manage their regions themselves and add other players to them, as well as create their own sub-regions within their regions.

If you have trouble with setting up regions, visit the discord for help.

There are more granular features planned for region groups in the future - each group with different permissions (looking at you LuckPerms integration!).
***
# Development Roadmap

There are many more features to come. The mod is in active development. Checkout the roadmap!

The following list is not comprehensive and not in any particular order. Visit the project website on [Github](https://github.com/users/Z0rdak/projects/1) to get an up-to-date overview of planned features. It'll try to keep it up to date with my work. 

* Granular Flags to allow/deny specific blocks, entities, items, etc.
* Different shapes for Local Regions (Sphere, Cylinder, Prism, 3DPolygon,...)
* Region Templates (save region setups in templates to apply them to other regions)
* Region triggers for entering/leaving a region (for displaying messages, executing commands, etc)
* More granular permission system with custom affiliations (most likely with LuckyPerms integration)
* Highlighting Region boundaries (possible with WorldEdit integration)
* More flags (see [Flag Suggestions](https://github.com/Z0rdak/Yet-Another-World-Protector/issues/66))
* ...
