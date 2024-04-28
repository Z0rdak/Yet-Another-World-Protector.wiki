# Flag commands

The flag command allows you advanced management of the flags of the regions. As with most commands, you don't have to type them manually. You can use the interactive CLI to navigate the flag list and change the flag settings.

* `/wp flag local <dim> <local>` - Lists all flags of the region
* `/wp flag local <dim> <local> <flag> state <Allowed|Denied|Disabled>` - set the state for a flag
* `/wp flag local <dim> <local> <flag> override <true|false>` - sets the flag to override the same flag in child
  regions
* `/wp flag local <dim> <local> <flag> msg set <msg>` - set a new message for the flag. Check the wiki for a
  description of possible placeholders for messages.
* `/wp flag local <dim> <local> <flag> msg clear` ...
* `/wp flag local <dim> <local> <flag> msg mute` ...

The same commands of course work for Dimensional and the Global Regions:
* `/wp flag dim ...` to manage flag properties for a Dimensional Region
* `/wp flag global ...` to manage flag properties for the Global Region

# Advanced flag management

## Flag list
![flag-list](img/cli-region-info-flags.png)

## Advanced flag management
![flag-info](img/cli-flag-info.png)