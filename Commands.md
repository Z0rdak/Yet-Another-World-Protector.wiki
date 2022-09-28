# Overview

These pages show all mod commands available to manage your regions. Currently, only the Dimensional Region commands are implemented.

Note: Journey Map also uses the ``/wp`` command. For this reason, YAWP offers ``/w-p`` or ``/yawp`` as alternatives.

* `/wp help` - Shows mod help. Currently refers to the wiki.
* `/wp dim ...` - Commands to manage Dimensional Regions.

# Dimensional Regions

The commands to manage the dimensional regions can be used either by players which have the required OP level or have an entry in the [configuration](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) or by their owners. Adding a player or a team as the Dimensional Region owner allows full control over managing the region.

Without permission or being an owner, players are only allowed to use `/wp dim <dim> info|list` to show Dimensional Region info's.

* `/wp dim <dim>` - Shows the interactive info about the Dimensional Region for dimension <dim>.
* `/wp dim <dim> info` - Same as the `/wp dim <dim>` command.
* `/wp dim <dim> list region|flag|owner|player` - List regions, flags, owners and members defined in the region.
* `/wp dim <dim> add|remove flag <flag>` - Manage flags of the Dimensional Region
* `/wp dim <dim> add|remove player <affiliation> <player>` - Manage Players of the Dimensional Region
* `/wp dim <dim> add|remove team <affiliation> <team>` - Manage teams of the Dimensional Region
* `/wp dim <dim> enable <true|false>` - Enables/disables the Dimensional Region
* `/wp dim <dim> create region <regionname> <areaType> <pos1> <pos2> [<owner>]` - Creates a new Local Region in dimension with specified area type and selected area with an optional owner.

![yawp-create-region](https://user-images.githubusercontent.com/18328939/192873138-5f4c1623-31e1-4bc0-b973-028612b45397.gif)


Every <player> argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

# Local Regions

The commands to manage the Local Regions can be used either by players which have the required OP level or have an entry in the [configuration](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) or by their owners. Adding a player or a team as the Local Region owner allows full control over managing the region.

Without permission or being an owner, players are only allowed to use `/wp region <dim> <region> info|list|state|spatial` commands to show information about the Local Region.

* `/wp region <dim> <region>` - Displays the interactive info ofthe Local Region <region> in dimension <dim>.
* `/wp region <dim> <region> info` - Same as the `/wp region <dim> <region>` command.
* `/wp region <dim> <region> state` - Displays the Local Regions state.
* `/wp region <dim> <region> state alert <true|false>` - Disables/Enables player messages on triggering flags for this Local Regions.
* `/wp region <dim> <region> state enable <true|false>` - Disables/enables the Local Region.
* `/wp region <dim> <region> state priority <priority>` - Sets the absolute priority for the Local Region to the specified amount. `<priority>` is an integer.
* `/wp region <dim> <region> state priority +|- <priority>` - Increments/decrements the priority for the Local Region by the specified amount. `<priority>` is an integer.
* `/wp region <dim> <region> spatial` - Shows the Local Regions spatial properties like area, teleport position and marked blocks.
* `/wp region <dim> <region> list flag|owner|member/children` - List the Local Regions flags, owners, members or children defined in the region. When listing owners or members the teams and players can be further listed. 
* `/wp region <dim> <region> area Cuboid <pos1> <pos2>` - Redefines the area of the Local Region as a Cuboid with the specified positions.
* `/wp region <dim> <region> area Sphere <center-pos> <radius-pos>` - Redefines the area of the Local Region as a Sphere with the specified positions. 
* `/wp region <dim> <region> add|remove flag <flag>` - Add/Remove flags (with default values) of the Local Region.
* `/wp region <dim> <region> add|remove player <affiliation> <player>` - Add/Remove players of the Local Region with the specified affiliation.
* `/wp region <dim> <region> add|remove team <affiliation> <team>` - Add/Remove teams of the Local Region with the specified affiliation.
* `/wp region <dim> <region> add|remove child <child-region>` - Add/Remove child regions of the Local Region.
* `/wp region <dim> <region> parent set <parent-region>` - Set the parent region of the Local Region.
* `/wp region <dim> <region> parent clear` - Clears the parent region of the Local Region.
* `/wp region <dim> <region> teleport <player>` - Teleport the selected player to the previous set position of the Local Region. Leaving the player argument empty will teleport the executing player.
* `/wp region <dim> <region> teleport set <BlockPos>` - Set the teleport position of the Local Region.

Every <player> argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

The position arguments are vanilla X,Y,Z coordinates, which can be filled with TAB by looking at a block.

## Creating a Local Region

Due to implementation details, creating a regions is done via the `/wp dim <dim> create region <regionname> ...` [command](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Commands#dimensional-regions). 

# Interactive Dimensional Region info 

You can use the interactive links (indicated by the colored text) to copy commands into your chat or run them directly with a single click.
Just hover over the links and read the hints to know what they are doing.

![Interactive cli](https://github.com/Z0rdak/Yet-Another-World-Protector/blob/main/web-resources/interactive-cli.png)

## Dimensional Region CLI

![region-interactive-cli](https://user-images.githubusercontent.com/18328939/192873223-97342d27-8ad8-4731-bee6-075ede8e2f3f.gif "Creating a region")

