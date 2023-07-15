# Overview

These pages show all mod commands available to manage your regions. The base command for YAWP is `/wp` or `/yawp`. This is configurable. See [Config](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config).

Usually you would start by display information about the dimension you are standing in (by using `/wp dim <dim> info`) and go from there with the help of the interactive CLI. This way you can mostly avoid using commands manually.

# Dimensional Regions

The commands to manage the dimensional regions can be used either by players which have the required OP level or have an entry in the [configuration](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) or by their owners. Adding a player or a team as the Dimensional Region owner allows full control over managing the region.

Without permission or being an owner, players are only allowed to use `/wp dim <dim> info|list` to show Dimensional Region info's.

* `/wp dim <dim>` - Shows the interactive info about the Dimensional Region for dimension <dim>.
* `/wp dim <dim> info` - Same as the `/wp dim <dim>` command.
* `/wp dim <dim> list region|flag|owner|player [<page>]` - List regions, flags, owners and members defined in the region.
`page` indicates the page for the pagination, this is optional and will default to 0 for the first page. Note that pagination is not displayed, if only one page exists.
* `/wp dim <dim> add|remove flag <flag>` - Manage flags of the Dimensional Region
* `/wp dim <dim> add|remove player <affiliation> <player>` - Manage Players of the Dimensional Region
* `/wp dim <dim> add|remove team <affiliation> <team>` - Manage teams of the Dimensional Region
* `/wp dim <dim> enable <true|false>` - Enables/disables the Dimensional Region
* `/wp dim <dim> create region <regionname> <areaType> <pos1> <pos2> [<owner>]` - Creates a new Local Region in dimension with specified area type and selected area with an optional owner.
* `/wp dim <dim> delete <regionname> [-y]` will attempt to delete a region. Use -y to confirm the deletion of a region. Regions with children cannot be deleted at this point.

![yawp-create-region](https://user-images.githubusercontent.com/18328939/192873138-5f4c1623-31e1-4bc0-b973-028612b45397.gif)


Every `<player>` argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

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
* `/wp region <dim> <region> list flag|owner|member/children [<page>]` - List the Local Regions flags, owners, members or children defined in the region. When listing owners or members, the teams and players can be further listed.  
`page` indicates the page for the pagination, this is optional and will default to 0 for the first page. Note that pagination is not displayed, if only one page exists.
* `/wp region <dim> <region> area Cuboid <pos1> <pos2>` - Redefines the area of the Local Region as a Cuboid with the specified positions.
* `/wp region <dim> <region> add|remove flag <flag>` - Add/Remove flags (with default values) of the Local Region.
* `/wp region <dim> <region> add|remove player <affiliation> <player>` - Add/Remove players of the Local Region with the specified affiliation.
* `/wp region <dim> <region> add|remove team <affiliation> <team>` - Add/Remove teams of the Local Region with the specified affiliation.
* `/wp region <dim> <region> add|remove child <child-region>` - Add/Remove child regions of the Local Region.
* `/wp region <dim> <region> tp <player>` - Teleport the selected player to the previous set position of the Local Region. Leaving the player argument empty will teleport the executing player.
* `/wp region <dim> <region> tp set <BlockPos>` - Set the teleport position of the Local Region.

Every `<player>` argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

The position arguments are vanilla X,Y,Z coordinates, which can be filled with TAB by looking at a block.

## Creating a Local Region

There are two ways of creating a region:

1. Using the CLI
2. Using the RegionMarker in combination with the CLI

In order to create a region, you will need the appropriate permissions. You must either be an owner of the Dimensional Region you are currently in, or the owner of a Local Region where you would want to add a child region.

### Creating a region with the CLI

The command `/wp dim <dim> create region <regionname> Cuboid <Pos1> <Pos2> [<owner>]` allows you to create a region using purely the command line. This command can be executed by either a player in game or from the server console.

The arguments are explained as follows: 
* `<dim>`: is the dimension in which you want to create a new region (e.g. `'minecraft:overworld'`)
* `<regionname>`: the name of the region you want to create. Duplicate region names in the same dimensions are not allowed.
* `<Pos1>` and `<Pos2>`: are BlockPositions (X,Y,Z). They can be auto-filled with tab when you are looking at a block in game.
* `[<owner>]`: the owner argument is optional. It can be used to define an owner of the region.

### Creating a region with the RegionMarker

1. Use the RegionMarker to mark two Blocks, defining the area of the Region. 
2. Use the command `/wp marker create <regionname> [<parent>]` to create a new region.

![](https://github.com/Z0rdak/Yet-Another-World-Protector/blob/1.16.x/web-resources/regionmarker.png?raw=true)

The arguments are explained as follows:
* `<regionname>`: the name of the region you want to create. Duplicate region names in the same dimensions are not allowed.
* `[<parent>]`: is an optional parent region for the new region. 

The CLI only lists Local Regions as potential parents which you own yourself. A new region without a parent argument will be created as a child region of the Dimensional Region you are currently in. This requires the appropriate permission to do so. You either need to be an owner of the Dimensional Region OR you need permissions from the configuration.

# RegionMarker commands

The RegionMarker are used to mark areas for easy region creation. Right-click two blocks to mark a Cuboid area to create a new region. After you have selected two blocks, the RegionMarker name will have a green start (*) in its item name to indicate that you have marked enough blocks to create a new region. 

Right-clicking more than two times will again mark the first position, clicking again marks the second, the first, and so on...

You can obtain the RegionMarker by using the command `/wp marker give` or by renaming a vanilla Stick item in an anvil to 'RegionMarker'.

The command `/wp marker reset` resets the data of the RegionMarker (e.g. marked blocks) if necessary. 

The command `/wp marker create <regionname> <parent>` can be used to create a new region, if the marked area is valid. See above: [Creating a region with the RegionMarker](Commands#creating-a-region-with-the-regionmarker).

# Interactive Dimensional Region info 

You can use the interactive links (indicated by the colored text) to get command suggestions, which are copied automatically in your chat or to run them directly with a single click.
Just hover over the links and read the hints to know what they are doing.

## Local Region CLI


![local-interactive-cli](https://github.com/Z0rdak/Yet-Another-World-Protector/blob/1.16.x/web-resources/local-interactive-cli-info.png)

## Dimensional Region CLI

![dim-interactive-cli](https://github.com/Z0rdak/Yet-Another-World-Protector/blob/1.16.x/web-resources/dim-interactive-cli-info.png)

