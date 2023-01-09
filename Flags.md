# Overview

Currently, there are **50+ flags** available. Click below to show the complete list.

See command [reference](Commands) for how to manage flags for Dimensional and Local Regions.

<details>
  <summary> **Flag list (_click me_)**:</summary>

- **break_blocks**: prevents players from breaking blocks
- **break_entities**: prevents players from breaking title entity blocks¹
- **place_blocks**: prevents players from placing blocks
- **scoop_fluids**: prevents players from scooping up fluids with buckets
- **place_fluids**: prevents players from placing fluids
- **entity_place**: prevents enderman from placing blocks
- **ignite-explosives**: prevents explosives from being ignited
- **tools-secondary**: prevents all type of secondary tool actions (strip wood, till farmland, create paths)
- **strip-wood**: prevents wood from being stripped
- **till-farmland**: prevents farmland from being tilled
- **shovel-path**: prevents creation of path blocks
- **trample-farmland**: prevents all farmland trampling
- **trample-farmland-player**: prevents players from trampling farmland
- **trample-farmland-other**: prevents non-player entities from trampling farmland
- **lightning**: prevents entities from being hit by lightning
- **animal-taming**: prevents players from taming animals
- **animal-breeding**: prevents players from breeding animals
- **animal-mounting**: prevents players from mounting animals
- **animal-unmounting**: prevents players from mounting animals³
- **spawning-all**: prevents spawning of all entities
- **spawning-monster**: prevents spawning of monsters
- **spawning-animal**: prevents spawning of animals
- **spawning-villager**: prevents spawning of villagers
- **spawning-trader**: prevents spawning of wandering traders
- **spawning-slime**: prevents spawning of slimes
- **spawning-golem**: prevents spawning of iron golems and snom golems
- **spawning-xp**: prevents spawning of xp orbs completely
- **use**: prevents players to interact with most blocks like buttons, doors, pressure plates, etc.
- **use-bonemeal**: prevents players from using bone meal to fertilize farmland
- **access-container**: prevents players from accessing most containers
- **access-enderchest**: prevents players from accessing their ender chest
- **enderpearl-from**: prevents ender pearl teleportation out of a region
- **enderpearl-to**: prevents ender pearl teleportation to a region
- **enderman-teleport-from**: prevents enderman from teleporting out of a region
- **shulker-teleport-from**: prevents shulkers from teleporting out of a region
- **item-drop**: prevents players from dropping items
- **item-pickup**: prevents players from picking up items
- **drop-loot**: prevents all loot drop
- **drop-loot-player**: prevents all loot drop for players killing entities
- **xp-drop-all**: prevents all entities from dropping xp orbs
- **xp-drop-player**: prevents all entities from dropping xp orbs
- **xp-drop-monster**: prevents monsters from dropping xp orbs
- **xp-drop-other**: prevents non-hostile entities from dropping xp orbs
- **xp-pickup**: prevents players from picking up xp
- **level-freeze**: prevents the player levels from increasing/decreasing (xp orbs will still be picked up)
- **xp-freeze**: prevents the player from gaining xp from xp orbs
- **knockback-players**: prevents players from knocking back other players
- **melee-players**: prevents players from damaging other players with melee attacks (PvP)
- **melee-animals**: prevents players from damaging animals with melee attacks
- **melee-villagers**: prevents players from damaging villagers with melee attacks
- **melee-wtrader**: prevents players from damaging wandering traders with melee attacks
- **melee-monsters**: prevents players from damaging monsters with melee attacks
- **invincible**: prevents players from taking damage
- **fall-damage**: prevents entities from taking fall damage
- **fall-damage-players**: prevents players from taking fall damage
- **fall-damage-animals**: prevents animals from taking fall damage
- **fall-damage-villagers**: prevents villagers from taking fall damage
- **fall-damage-monsters**: prevents monsters from taking fall damage
- **send-chat**: prevents players from sending chat messages (doesn't block commands)
- **exec-command**: prevents players from executing commands
- **set-spawn**: prevents players from setting their spawn point
- **sleep**: prevents players from sleeping
- **spawn-portal**: prevents creating of portal blocks by lighting obsidian
- **use-portal**: prevents all entities from using portals
- **use-portal-players**: prevents players from using portals
- **use-portal-villagers**: prevents villager entities from using portals
- **use-portal-animals**: prevents animal entities from using portals
- **use-portal-monsters**: prevents monster entities from using portals
- **use-portal-minecarts**: prevents minecart entities from using portals
- **use-portal-items**: prevents item entities from using portals
- **explosions-blocks**: prevents all explosions from destroying blocks²
- **explosions-entities**: prevents all explosions from damaging entities²
- **creeper-explosions-blocks**: prevents explosions caused by Creepers to destroy blocks²
- **creeper-explosions-entities**: prevents explosions caused by Creepers to damage entities²
- **other-explosions-blocks**: prevents all other explosions from destroying blocks²
- **other-explosions-entities**: prevents all other explosions from damaging entities²

</details>


¹ Item Frames, Paintings and Armor Stands are included per default, other Tile Entities need to be added to the config

² Flag currently only working in Dimensional Regions

³ Flag only supported for version 1.18+