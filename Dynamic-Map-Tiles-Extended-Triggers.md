Triggers are (mostly) events that trigger an action.

When adding map properties directly (as opposed to adding a field to the DMT dictionary), the format of the map property key should be:

DMT/{ActionName}{_Once/Swap}{TriggerName}

Once and Swap are optional.

DMT currently recognizes the following triggers (actions are listed [here](https://github.com/aedenthorn/StardewValleyMods/wiki/Dynamic-Map-Tiles-Extended-Actions)):

- [Action](#Action) - Triggers when the player acts on a tile. 
- [CropHarvest](#CropHarvest) - Triggers when a crop, flower, or forage-crop has been harvested. 
- [CropPlanted](#CropPlanted) - Triggers when a crop, flower, or forage-crop has been planted.
- [Dismount](#Dismount) - Triggers when the player dismounts from a horse.
- [Enter](#Enter) - Triggers when the player enters a location.
- [Explode](#Explode) - Triggers when the tile is within the blast radius of an explosion. 
- [Item](#Item) - Triggers when the player is holding a specified item when they interact with the tile.
- [Load](#Load) - Triggers when the map is first loaded.
- [MonsterSlain](#MonsterSlain) - Triggers when the player slays a monster.
- [Mount](#Mount) - Triggers when the player mounts onto a horse.
- [ObjectClicked](#ObjectClicked) - Triggers when a specified item has finished producing an item, and the produced item is collected.﻿ 
- [ObjectPlaced](#ObjectPlaced) - Triggers when a specified item is placed. 
- [ObjectRemoved](#ObjectRemoved) - Triggers when a specified item that can be removed using a tool is removed.
- [Off](#Off) - Triggers when the player steps off a tile.
- [On](#On) - Triggers when the player steps on a tile.
- [Push](#Push) - Triggers when a tile is pushed.
- [Pushed](#Pushed) - Triggers when a tile is done being pushed.
- [Talk](#Talk) - Triggers when the player talks to an NPC.
- [Tool](#Tool) - Triggers when a certain tool is used on a tile

## Action
 A trigger for when the player acts on a tile. 

## CropHarvest
Also: CropHarvest({unqualified seed/crop item ID or name})

 A trigger for when a crop, flower, or forage-crop has been harvested. For example, parsnip seeds would be CropHarvest(472) and parsnip would be CropHarvest(24). 

## CropPlanted
Also: CropPlanted({unqualified seed/crop item ID or name})

 A trigger for when a crop, flower, or forage-crop has been planted. For example, parsnip seeds would be CropPlanted(472) and parsnip would be CropPlanted(24).  

## Dismount
Also: Dismount({mount name})

 A trigger for when the player dismounts from a horse. 

Example: "DMT/explosion_Dismount" or "DMT/explosion_Dismount(Horse)"

## Enter
 A trigger for when the player enters a location.

## Explode
 A trigger for when the tile is within the blast radius of an explosion. 

## Item
Usage: Item({qualified item ID or name}-{optional quality requirement})

 A trigger for when the player is holding a specified item when they interact with the tile.

Example: "DMT/changeIndex_Item((O)276-3)" or "DMT/sound_Item((O)74)"

Possible quality values: 0 (normal), 1 (silver), 2 (gold), 3 (iridium). The quality option can also have an optional plus ('+') or minus ('-') modifier to make the quality accept higher and lower qualities respectfully on top of the requested value.

## Load
 A trigger without a condition (exclusive to EditData, and the player must enter another map to initiate the trigger.)

## Mount
Also: Mount({mount name})

 A trigger for when the player mounts onto a horse. 

Example: "DMT/explosion_Mount" or "DMT/explosion_Mount(Horse)"

## MonsterSlain
Also: MonsterSlain({target monster's internal name})

 A trigger for when the player slays a monster. 

Example: "DMT/explosion_MonsterSlain" or "DMT/explosion_MonsterSlain(Ghost)"

The name must match the unique internal name of the monster to avoid conflicts. Possible monster class names in the vanilla code: Bat, BigSlime, BlueSquid, Bug, DinoMonster, Duggy, DustSpirit, DwarvishSentry, Fly, Ghost, GreenSlime, Grub, HotHead, LavaLurk, Leaper, MetalHead, Mummy, RockCrab, RockGolem, Serpent, ShadowBrute, ShadowGirl, ShadowGuy, ShadowShaman, Shooter, Skeleton, Spiker, and SquidKid. 

## ObjectClicked
Also: ObjectClicked({qualified item ID or name})

 A trigger for when a specified item (e.g., big craftable) has finished producing an item, and the produced item is collected.﻿ 

## ObjectPlaced
Also: ObjectPlaced({qualified item ID or name})

 A trigger for when a specified item (e.g., big craftable, furniture) is placed. 

## ObjectRemoved
Also: ObjectRemoved({qualified item ID or name})

 A trigger for when a specified item that can be removed (e.g., big craftable, object, debris, etc.) using a tool (e.g., pickaxe) is removed. (Items such as furniture cannot be removed using a tool.)

## On
 A trigger for when the player steps on a tile.

## Off
 A trigger for when the player steps off a tile.

## Push
 A trigger for when a tile is pushed.

## Pushed
 A trigger for when a tile is done being pushed.

## Talk
Also: Talk({target NPC's internal name})

 A trigger for when the player talks to an NPC.

Example: "DMT/animate_Talk" or "DMT/animate_Talk(Demetrius)"

The name must match the unique internal name of the NPC to avoid conflicts.

## Tool
Usage: Tool({tool type name})

 A trigger for when a certain tool is used on a tile
 
 Example: "DMT/changeIndex_Tool(WateringCan)" 
 
 Possible tool class names in the vanilla code: Axe, FishingRod, GenericTool (trash can), Hoe, MeleeWeapon, MilkPail, Pan, Pickaxe, Shears, Slingshot, Wand, WateringCan.  
