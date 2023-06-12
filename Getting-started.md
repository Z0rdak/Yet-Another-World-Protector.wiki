# Getting started with YAWP

# Installation

As YAWP is only a server-side mod, you will only need it on your server. 

But I suggest also putting it into your modpack for the clients because the mod-file contains the resource pack with the language files. You can of course also extract the resource pack files (or use the resource packs provided on the discord)  and provide it automatically by your server when the clients are connecting (via the `server.properties` file).

Note: Starting with 0.0.2.9-beta2, YAWP provides a default english translation for 1.19.4 and above. 

# First startup/Permissions

When first starting your server with YAWP installed, it will create three config files in `<worldname>/serverconfig`. To have a better understanding what the config files do refer to the [config page](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config).

You will want to configure the `yawp-common.toml` file to fit your needs to get started using YAWP. E.g. Configuring who is able to use the YAWP commands by setting up the OP level or adding players with their UUID.

**Specifically: Give yourself OP and adjust the `command_op_level` accordingly (your OP level >= `command_op_level`) OR add your UUID to `players_with_permission` config list. This allows you to manage ANY region. See: [CLI Permission Config](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config)**

Alternatively, you can just use the server console to set-up your regions. With the server console, no permission from the config is needed. You can just add your player as owner to the Dimensional Regions. From now on, you are able to manage the Dimensional Regions with their Local Regions in-game with your player.

Note that the `default_flags` set in the `yawp-region-defaults.toml` config file will be automatically applied to the dimensions when you start up your server the next time.

## Dependencies

If you are running the Fabric version of YAWP you will need additional dependencies:

* https://www.curseforge.com/minecraft/mc-mods/forge-config-api-port-fabric
* https://www.curseforge.com/minecraft/mc-mods/fabric-api

# Recurring server start

For now, there is nothing to be considered after the first startup. 

# Managing dimensional regions

You'll need to have the permission set in the config to manage the dimensional regions, or you have to be the owner of a region. Note that even with the config permission, you'll not be able to bypass the regions flags. This is only possible as a member or owner of a region.