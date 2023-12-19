# ZSCreator General Tools
The Tools in ZSCreator should be easy to understand. These general tools below can be used in any ZS related minigame.

### Element Particles

Each `Element` uses particles. `Elements` may have more than 1 particle going on, this is to the `Elements` with similar particles. An example is the `Creeper Spawn Element` There's both `Charged Creeper Spawn` and `Creeper Spawn` The `Creeper Spawn` just has the explosion particle. The `Charged Creeper Spawn` will also have the explosion particle, but there will be a lighting like particle alongside it.

## Element Viewer
This is to help support the `Element Particles` with that you can view what `Element` you are looking at that will reveal what exactly the `Element` is which is in question, its name. This is useful especially for when a load like literally a dump truck loaded full of `Elements` are present in a map.

## Menu

To use the menu. You can use `Menu` or the `Carrot on a Stick` to open up the menu where there are multiple options. `Previous Page` and `Next Page` These both changes your page hot bar by forwards or backwards. `Map Configurations` are also alongside by opening up the `Map Configurations Menu`

![Screenshot (780)](https://github.com/Trunkis/MC-Zombie-Survival-Classic/assets/121296120/c487844a-e069-4845-9c7d-9ff83f66ec38)

## Map/Client Configurations (Upcoming)

This will override any game configs like mobs for example if the toggle for Forced Map Changes is enabled in the ZSC Host Options. It will also have the ability to change which wave mobs spawn, effects and difficulty.

## Element Remover

`Element Remover` removes any `Elements` such as `Spawn Elements` and `Border Elements` just by looking at the element with the `Element Remover` equipped

![Screenshot (779)](https://github.com/Trunkis/MC-Zombie-Survival-Classic/assets/121296120/44106cf1-334e-4e14-aa1c-6a2d3f469769)

## Spawn Elements

`Spawn Elements` are used by the minigame utilizing them to know where to spawn which entity or teleport players in that case. At least 1 of a Player Spawn must be present!

You can also use more than 1 of the same element!

It is however not recommended to have none of the mob `Spawn Elements` It's to have more leniency towards how the map in question will play out.

## Border Elements

Despite other `Elements` being able to have more than 1 existing. `Border Elements` cannot have more than 1 existing as they will break the Out of Bounds Check.

There are 2 types of Borders. Positives (+) and Negatives (-) The positives must be at the most positive coordinates the map extends to. The negatives must go to the most negative coordinates of the map. It's safe to also fill in any Out of Bounds gaps that will let Shulkers basically hold the game hostage until killed.

_Once you have placed your `Elements` and feel like playtesting. Go to Playtesting._

### [Playtesting](https://github.com/Trunkis/MC-Zombie-Survival-Classic/wiki/Playtesting)