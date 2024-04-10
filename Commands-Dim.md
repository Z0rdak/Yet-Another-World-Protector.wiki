# Dimensional Regions

The commands to manage the dimensional regions can be used either by players which have the required OP level or have an entry in the [configuration](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) or by their owners. Adding a player or a team as the Dimensional Region owner allows full control over managing the region.

Without permission or being an owner, players are only allowed to use `/wp dim <dim> info|list` to show Dimensional Region info's.

* `/wp dim <dim>` - Shows the interactive info about the Dimensional Region for dimension <dim>.
* `/wp dim <dim> info` - Same as the `/wp dim <dim>` command.
* `/wp dim <dim> list local|flag|owner|player [<page>]` - List regions, flags, owners and members defined in the region.
`page` indicates the page for the pagination, this is optional and will default to 0 for the first page. Note that pagination is not displayed, if only one page exists.
* `/wp dim <dim> add|remove flag <flag>` - Manage flags of the Dimensional Region
* `/wp dim <dim> add|remove player <group> <player>` - Manage Players of the Dimensional Region
* `/wp dim <dim> add|remove team <group> <team>` - Manage teams of the Dimensional Region[yawp-dimensions(3).dat](..%2F..%2F..%2FDownloads%2Fyawp-dimensions%283%29.dat)
* `/wp dim <dim> enable <true|false>` - Enables/disables the Dimensional Region
* `/wp dim <dim> create local <regionname> <areaType> <pos1> <pos2> [<owner>]` - Creates a new Local Region in dimension with specified area type and selected area with an optional owner.
* `/wp dim <dim> delete <regionname> [-y]` will attempt to delete a region. Use -y to confirm the deletion of a region. Regions with children cannot be deleted at this point.


Every `<player>` argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

# Creating a region with the CLI

The command `/wp dim <dim> create local <regionname> Cuboid <Pos1> <Pos2> [<owner>]` allows you to create a region using purely the command line. This command can be executed by either a player in game or from the server console.

![create-region-gif](img/cli-create-local-region.gif)

The arguments are explained as follows: 
* `<dim>`: is the dimension in which you want to create a new region (e.g. `'minecraft:overworld'`)
* `<regionname>`: the name of the region you want to create. Duplicate region names in the same dimensions are not allowed.
* `<Pos1>` and `<Pos2>`: are BlockPositions (X,Y,Z). They can be auto-filled with tab when you are looking at a block in game.
* `[<owner>]`: the owner argument is optional. It can be used to define an owner of the region.