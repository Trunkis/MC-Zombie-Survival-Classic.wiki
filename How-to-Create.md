# ZSCreator General Tools
The Tools in ZSCreator should be easy to understand. These general tools below can be used in any ZS related minigame.

### Element Particles

Each `Element` uses particles. `Elements` may have more than 1 particle going on, this is to the `Elements` with similar particles. An example is the `Creeper Spawn Element` There's both `Charged Creeper Spawn` and `Creeper Spawn` The `Creeper Spawn` just has the explosion particle. The `Charged Creeper Spawn` will also have the explosion particle, but there will be a lighting like particle alongside it.

## Hotbar Pages

You can use `Next Page` or the `Carrot on a Stick` to turn the page of your hotbar. You get sent back to the first page after interacting on the last page.

## Remove Element

`Remove Element` removes any `Elements` such as `Spawn Elements` and `Border Elements`

## Spawn Elements

`Spawn Elements` are used by the minigame utilizing them to know where to spawn which entity or teleport players in that case.

You can also use more than 1 of the same element!

It is however not recommended to have none of the mob `Spawn Elements` It's to have more leniency towards how the map in question will play out.

## Border Elements

Despite other `Elements` being able to have more than 1 existing. `Border Elements` cannot have more than 1 existing as they will break the Out of Bounds Check.

There are 2 types of Borders. Positives (+) and Negatives (-) The positives must be at the most positive coordinates the map extends to. The negatives must go to the most negative coordinates of the map. It's safe to also fill in any Out of Bounds gaps that will let Shulkers basically hold the game hostage until killed.

## Forced Map Changes (Upcoming)

This will override any game configs like mobs for example if the toggle for Forced Map Changes is enabled in the ZSC Host Options. It will also have the ability to change which wave mobs spawn, effects and difficulty.

***

_Once you have placed your `Elements` and feel like playtesting. Go to Playtesting._

### [Playtesting](https://github.com/Trunkis/MC-Zombie-Survival-Classic/wiki/Playtesting)