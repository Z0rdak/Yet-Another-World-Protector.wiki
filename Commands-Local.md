# Local Regions

The commands to manage the Local Regions can be used either by players which have the required OP level or have an entry
in the [configuration](Server-Config#common-config) or by their owners. Adding a player or a team as the Local Region
owner allows full control over managing the region.

Without permission or being an owner, players are only allowed to use `/yawp local <dim> <local> info|list|state|area` commands to show information about the Local Region.
***
## Creating a Local Region

There are two ways of creating a region:

1. Using the CLI (see [Dim-Commands](Commands-Dim#creating-a-region-with-the-cli))
2. Using the RegionMarker in combination with the CLI (
   see [Commands-Marker](Commands-Marker#creating-a-region-with-the-regionmarker))

In order to create a region, you will need the appropriate permissions. You must either be an owner of the Dimensional Region you are currently in, or the owner of a Local Region where you would want to add a child region.
***
## Info commands

* `/yawp local <dim> <local>` - Displays the interactive info ofthe Local Region <region> in dimension <dim>.
* `/yawp local <dim> <local> info` - Same as the `/yawp local <dim> <local>` command.
* `/yawp local <dim> <local> state` - Displays the Local Regions state.
* `/yawp local <dim> <local> area` - Shows the Local Regions area properties like area, teleport position and marked blocks.
* `/yawp local <dim> <local> list flag|owner|member/children [<page>]` - List the Local Regions flags, owners, members or children defined in the region. When listing owners or members, the teams and players can be further listed.  
  `page` indicates the page for the pagination, this is optional and will default to 0 for the first page. Note that pagination is not displayed, if only one page exists.
***
## Management commands

### State commands
* `/yawp local <dim> <local> state alert <true|false>` - Disables/Enables player messages on triggering flags for this Local Regions.
* `/yawp local <dim> <local> state enable <true|false>` - Disables/enables the Local Region.
* `/yawp local <dim> <local> state priority <priority>` - Sets the absolute priority for the Local Region to the specified amount. `<priority>` is an integer.
* `/yawp local <dim> <local> state priority +|- <priority>` - Increments/decrements the priority for the Local Region by the specified amount. `<priority>` is an integer.

### Area commands
* `/yawp local <dim> <local> area expand Cuboid [Y_MIN] [Y_MAX]` - Expands the area of the Local Region to the specified **Y_MIN** and **Y_MAX** values. Leaving the arguments empty will expand the area to the full world height.
* `/yawp local <dim> <local> area expand Sphere [<expansion>]` - Expands the area of the Local Region by the specified radius (positive or negative). Leaving the argument empty will expand the area by 1 block.  
* `/yawp local <dim> <local> area set Cuboid <pos1> <pos2>` - Sets the area of the Local Region as a Cuboid with the specified positions.
* `/yawp local <dim> <local> area set Sphere <center-pos> <radius-pos>` - Sets the area of the Local Region as a Sphere with the specified center and radius positions.  
* `/yawp local <dim> <local> area set Sphere <center-pos> <radius>` - Sets the area of the Local Region as a Sphere with the specified center position and radius. 
* `/yawp local <dim> <local> area teleport [<player>]` - Teleports the selected player to the teleport position of the Local Region. Leaving the player argument empty will teleport the executing player.
* `/yawp local <dim> <local> area teleport set <pos>` - Sets the teleport position of the Local Region to the specified position.

### Copy commands
* `/yawp local <dim> <local> copy flags to-local <target-dim> <target-region>` - Copies all flags from the Local Region to the target Local Region in the target dimension.
* `/yawp local <dim> <local> copy flags to-dim <target-dim>` - Copies all flags from the Local Region to the Dimensional Region of the target dimension.
* `/yawp local <dim> <local> copy players to-local <target-dim> <target-region> <group>` - Copies all players of the specified group from the Local Region to the target Local Region in the target dimension. 
* `/yawp local <dim> <local> copy players to-dim <target-dim> <group>` - Copies all players of the specified group from the Local Region to the Dimensional Region of the target dimension. 
* `/yawp local <dim> <local> copy state to-local <target-dim> <target-region>` - Copies the state of the Local Region to the target Local Region in the target dimension.
* `/yawp local <dim> <local> copy state to-dim <target-dim>` - Copies the state of the Local Region to the Dimensional Region of the target dimension.

### Add | Remove | Modify commands

**Note**: Most of the modification commands are also available for Dimensional Regions as well as the Global Region

* `/yawp local <dim> <local> rename <name>` - Renames the Local Region to the specified name.
* `/yawp local <dim> <local> add|remove flag <flag>` - Add/Remove a flag (with default values) of the Local Region.
* `/yawp local <dim> <local> add|remove flags <flag-0> ... <flag-n>` - Add/Remove flags (with default values) of the Local Region (list of flags separated by space).
* `/yawp local <dim> <local> add all-flags` - Adds all flags (with default values) to the Local Region.
* `/yawp local <dim> <local> add|remove player <group> <player>` - Add/Remove players of the Local Region with the specified group.
* `/yawp local <dim> <local> add|remove team <group> <team>` - Add/Remove teams of the Local Region with the specified group.
* `/yawp local <dim> <local> add|remove child <child-region>` - Add/Remove child regions of the Local Region.
* `/yawp local <dim> <local> clear flags ...` - Clears all flags of the Local Region.
* `/yawp local <dim> <local> clear players|teams [<group>]` - Clears all players or teams of the Local Region. If a group is specified, only the players or teams of the specified group are cleared.
* `/yawp local <dim> <local> clear group <group>` - Clears all players and teams of the specified group.


Every `<player>` argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

The position arguments are vanilla X,Y,Z coordinates, which can be filled with TAB by looking at a block.