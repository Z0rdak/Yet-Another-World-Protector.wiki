# Overview

These pages show all mod commands available to manage your regions. Currently, only the Dimensional Region commands are implemented.

Note: Journey Map also uses the ``/wp`` command. For this reason, YAWP offers ``/w-p`` or ``/yawp`` as alternatives.

* `/wp help` - Shows mod help. Currently refers to the wiki.
* `/wp dim ...` - Commands to manage Dimensional Regions.

## Dimensional Regions

The commands to manage the dimensional regions can be used either by players with the required OP level or have an entry in the [configuration](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) or by their owners. Adding a player or a team as the Dimensional Region owner allows full control over managing the region.

Without a permission or being an owner, players are only allowed to use `/wp dim <dim> info|list` to show Dimensional Region info's.

* `/wp dim <dim>` - Shows the interactive info about the region <dim> (see below)
* `/wp dim <dim> info` - Same as the `/wp dim <dim>` command.
* `/wp dim <dim> list region|flag|owner|player` - List regions, flags, owners and members defined in the region.
* `/wp dim <dim> add|remove flag <flag>` - Manage flags of the Dimensional Region
* `/wp dim <dim> add|remove player <affiliation> <player>` - Manage Players of the Dimensional Region
* `/wp dim <dim> add|remove team <affiliation> <team>` - Manage teams of the Dimensional Region
* `/wp dim <dim> activate <true|false>` - De-/activate the Dimensional Region

Every <player> argument works with the usual [entity target selectors](https://minecraft.fandom.com/wiki/Target_selectors) like `@s`, `@a`, etc. The <team> arguments require an already defined [vanilla minecraft team](https://minecraft.fandom.com/wiki/Commands/team).

## Interactive Dimensional Region info 

You can use the interactive links (indicated by the colored text) to copy commands into your chat or run them directly with a single click.
Just hover over the links and read the hints to know what they are doing.

![Interactive cli](https://github.com/Z0rdak/Yet-Another-World-Protector/blob/main/web-resources/interactive-cli.png)

