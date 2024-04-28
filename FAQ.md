# Frequently Asked  Questions

- **Q**: How do I use this mod? Where do I start?
- **A**: Take a look at the [Getting Started](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Getting-started) page of the wiki.

If you still have questions or problems the wiki can't answer (please try first - I've created it for a reason), don't hesitate to visit our [discord](https://discord.gg/d7hArKCUtm) server to ask for help.

***

- **Q**: Do I need to install this mod on my client as well?
- **A**: No. YAWP only needs to be added to your server! A client side installation does provide a Resource Pack with language keys and maybe more later down the road..

***

- **Q**: How do I create/delete a Local Region?
- **A**: Take a look [here](FAQ#region-related-questions)

***

- **Q**: Why is my YAWP CLI looking like this?

![yawp-faq-missing-lang-keys](img/cli-missing-resource-pack.png)

- **A**: You are missing the language keys (see [Interactive-CLI](Interactive-CLI#language-support)). 

Installing the mod on the client side includes the language keys as a resource pack. Alternatively, visit our [discord](https://discord.gg/d7hArKCUtm) server where you can find up to date resource packs for vanilla clients or your server.

***

- **Q**: The config is not created/Where can I find the config?
- **A**: It is a server-side config. Take a look in your `<world>/serverconfig/` directory.

***

- **Q**: Can you implement a flag for \<your feature here\>?
- **A**: Maybe. Take a look at the already listed [Flag Suggestions](https://github.com/Z0rdak/Yet-Another-World-Protector/issues/66) at the Issue-Tracker. If you don't find your flag there, consider adding it or visit our discord and propose a suggestion.

***

- **Q**: Why can't I use the commands provided by YAWP?
- **A**: Make sure you:
    * have the required OP level or your UUID set in the configuration.
    * ~~running the mod on a dedicated server (single player world will not work)~~ Since 0.0.4.0-beta1, YAWP can be used in single player worlds as well
    * ~~you are adjusting your config if you are using Journey Map (see below)~~ Since 0.0.2.8-beta1, YAWP detects whether Journey Map is loaded alongside it and sets the base command to `/yawp`.

***

- **Q**: Why aren't all commands with ``/wp <command>`` working and/or prompting errors?
- **A**: JourneyMap also uses the ``/wp`` command. If you have only `/wp create|delete` (or similar commands) for selection, try adjusting the [config](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki/Server-Config#common-config) to use `/yawp` as an alternative. 

**Note**: Try `/reload` to force this configuration to take effect. If this does not work, you ~may~ need to restart the server for this configuration to take effect! 

***
- **Q**: My configuration seems to reset itself? WHY?!?!? 
- **A**: Make sure you save the file properly **and** close it. The configuration should be reloaded automatically. 


**Note**: If you have trouble getting the configuration to take effect, try using `/reload`. If the config values still reset, you may want to try to shut down the server, change the configuration and restart the server afterward. If the configuration keeps resetting, this may because it is formatted incorrectly. 

Feel free to reach out to me at our [discord](https://discord.gg/d7hArKCUtm) server for help.

***
- **Q**: Can I use YAWP in my single player (Open to LAN) World?
- **A**: ~~No, YAWP is designed to be used on dedicated servers, sorry.~~ Yes indeed, since 0.0.4.0-beta1, YAWP can be used in single player worlds as well.

***

- **Q**: Can I exclude blocks/entities/items from flags?
- **A**: Not yet! I am working on that feature for the next update! 

***

- **Q**: Will there be a back-port of YAWP for Fabric 1.16.5?
- **A**: No, sorry. But If you want to contribute by porting the mod back to 1.16.5, you have my full support to do so.

# Region related questions

* [How do I create a region?](Commands#creating-a-local-region)
* [How do I delete a region](Commands#dimensional-regions): `/wp dim <dim> delete <regionname> [-y]`
* [Can I 'give' a player a region for themselves to manage?](https://github.com/Z0rdak/Yet-Another-World-Protector/wiki#affiliation)
