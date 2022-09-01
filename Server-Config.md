# Overview

Since YAWP is a server-side mod, the config for it is found in the directory `/serverconfig` in the minecraft world directory.

The configuration is split in different files, covering different topics.

* `yawp-common.toml` - config for command permissions
* `yawp-flags.toml` - config for specific flags, which are not covered in-game yet
* `yawp-region-defaults` - config for default region properties when creating new regions

## Common config

* `command_block_execution` - This toggles whether command blocks are allowed to execute the mods commands. Note for this to work the `command_op_level` additionally needs to be 2 or higher and command blocks needs to be enabled in the server.properties file.

* `command_op_level` - This controls the OP level which is required to execute the mods commands.

* `w_command_alt` - This sets the default base command for the mod. By default, this is `/wp`. But some mods are known (e.g. Journey Map) to interfere with this setting.

* `players_with_permission` - This is a list of player UUIDs for players which have the permission to use the mods commands regardless of their OP level. You need to provide the full UUID, not the trimmed version. See: [How to get your UUID](https://mcuuid.net/).

## Flag config

* `break_flag_entities` - This is a list of entities (tile-entities to be specific), which can be placed and destroyed like a block, but are not automatically covered by the `break_blocks` flag. These list includes tile-entities like armor stands, paintings and item frames by default.

* `break_flag_entity_tags` - This is used like the `break_flag_entities` config, but can be provided with tile-entity tags.

## Region default config

* `default_flags` - these are the default region flags a newly created dimension will automatically have. This is true for Dimensional Regions, but will also be true for local, normal regions as soon as they are implemented.

* `default_region_priority` - this is the default region priority for newly created regions. This is only important for local, normal regions. Dimensional Regions do not have an explicit priority.

* `default_region_priority_inc` - this is used for the interactive command line interface to manage local regions. It sets the step value for the QoL links for changing a region's priority.