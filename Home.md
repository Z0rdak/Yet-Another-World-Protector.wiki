# Yet Another World Protector

Yet Another World Protector, or YAWP for short, is a server-side mod, for Fabric and Forge, which allows you to protect your creations against various different events/actions of players, mobs and the environment. 

It was inspired by the forge mod [WorldProtector](https://www.curseforge.com/minecraft/mc-mods/worldprotector) and the [WorldGuard](https://dev.bukkit.org/projects/worldguard) plugin.

***The mod is currently in its beta state, with many features not yet implemented but to come. These features will, beside others, include most of the things you know from WorldProtector and WorldGuard.***

## Supported Minecraft/Modloader versions

This mod will be released for Minecraft versions 1.16.5+. If you are living in the past and are looking for a version for Minecraft 1.12.2 (Forge), I suggest looking into using [WorldDefender](https://www.curseforge.com/minecraft/mc-mods/world-defender).

Note: Currently, the mod only runs on dedicated servers.

|        |          Forge          |         Fabric          | NeoForge | Hybrid (Magma/Mohist/etc.) |
|--------|:-----------------------:|:-----------------------:|:--------:|:--------------------------:| 
| 1.16.5 |   :heavy_check_mark:    |           :x:           |  :soon:  |          No. :x:           |
| 1.18.2 |   :heavy_check_mark:    | :ballot_box_with_check: |  :soon:  |        Please, :x:         |
| 1.19.2 |   :heavy_check_mark:    |   :heavy_check_mark:    |  :soon:  |         don't :x:          |
| 1.19.3 | :ballot_box_with_check: | :ballot_box_with_check: |  :soon:  |          ask :x:           |
| 1.19.4 |   :heavy_check_mark:    |   :heavy_check_mark:    |  :soon:  |          for :x:           |
| 1.20.x |   :heavy_check_mark:    |   :heavy_check_mark:    |  :soon:  |           it :x:           |

### Legend

- :heavy_check_mark: - actively in development
- :ballot_box_with_check: - available, but not longer updated/maintained
- :x: - not available
- :soon: - in progress

# Regions

In YAWP there are two different kinds of regions to protect your server: 
* [Dimensional Regions](Dimensional-Regions), which cover a whole minecraft dimension   and
* [Local Regions](Local-Regions), which are defined by marking an area. 

You can add [Flags](Flags) to these regions to prevent various actions and events.

## [Flags](Flags)

Flags are basically rules you can add to Dimensional or Local Regions. If the flag is defined, it prevents the defined action associated with the flag. 
See the [Flags](Flags) page for more details about the different flags. 

There will be more complex flags in the future, like conditional flags, flags to define a list of allowed blocks/entities/items/... and much more. 

## Affiliation

Regions can have owners and normal members. Owners are allowed to manage the region and bypass the flags, members are only allowed to bypass the flags set in the region. 

Owners/Members can be individual players or a [team](https://minecraft.fandom.com/wiki/Commands/team).

This allows you to create regions and assign players as their owners. They can then manage their regions themselves and add other players to them, as well as create their own sub-regions within their regions.

If you have trouble with setting up regions, visit the discord for help.

There are more granular features planned for region affiliation in the future - each affiliation with different permissions.

## [Dimensional Regions](Dimensional-Regions)

Dimensional Regions are a special kind of regions because they have no spatial restrictions. Dimensional Regions work like normal regions, but are tied to a dimension. They can have owners, members, flags and can be activated and deactivated.

Dimensional Regions can not be created manually. They are in fact automatically generated with each new dimension. The first Dimensional Region for the overworld is created when the server is created. The following Dimensional Regions are created whenever a player travels to a new dimension, thus creating the new dimension with their respective Dimensional Region.

![](img/dim-interactive-cli-info.png)

## [Local Regions](Local-Regions)

With Local Regions you are able to define areas in your world, which you want to protect from certain actions/events which are caused by players, other entities or the environment. You are able to define separate owners and members for owners by assigning vanilla teams and specific players to the region. 

The area can be defined (and changed) in different geometric shapes. ~E.g. Cuboid, Sphere and more to come.~ For now limited to Cuboid shape.
Furthermore, a region can have child regions and a parent region, which are considered with their corresponding flags. 
They also have a priority to manage overlapping regions. 

![](img/local-interactive-cli-info.png)

## Development Roadmap

There are many more features to come. The mod is in active development. Checkout the roadmap!

The following list is not comprehensive and not in any particular order. Visit the project website on [Github](https://github.com/users/Z0rdak/projects/1) to get an up-to-date overview of planned features. It'll try to keep it up to date with my work. 

Features marked with an Asterix are already partly implemented, but not yet available in the beta:

* Different shapes for Local Regions (Sphere, Cylinder, Prism, 3DPolygon,...)*
* Region Templates (save region setups in templates to apply them to other regions)
* Region triggers for entering/leaving a region (for displaying messages, executing commands, etc)*
* More granular permission system with custom affiliations (most likely with LuckyPerms integration)
* Highlighting Region boundaries (possible with WorldEdit integration)
* Extensive programming API to manage regions (by other mods for easier modpack integration) 
* Events for common regions actions (e.g. creating, deleting regions, adding owners, etc)
* Different flag (Conditional, List, ...) types*
* More flags (see [Flag Suggestions](https://github.com/Z0rdak/Yet-Another-World-Protector/issues/66))
* ...
