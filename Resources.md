# Modules
Below are modules that are highly recommended to enhance your Lancer experience. Note that we can't _guarantee_ compatibility, but anything here has been used by someone playing Lancer at one point.

Unless otherwise listed, these should be available using the Foundry module browser

This is based off a list Flintwyrm put together in [PilotNET](https://discord.gg/DWv5xYZRvf), with a few additions.
## Highly recommended
Modules that you should really be using
* [Lancer Conditions](https://github.com/Eranziel/lancer-conditions) - Adds a variety of token status icons, graphics thanks to Cancermantis and Hayley on [PilotNET](https://discord.gg/DWv5xYZRvf). Must be installed from Github
* [Hex Token Size Support](https://foundryvtt.com/packages/hex-size-support/) - Makes Foundry's support for size >1 mechs _vastly_ better
  * Consider using Kuenaimaku's [branch](https://github.com/Kuenaimaku/Hex-Size-Support) if this module frustrates you.
* ~~[Lancer Initiative](https://foundryvtt.com/packages/lancer-initiative/)~~ (now builtin to lancer) - Reworks Foundry's initiative to work more like you'd expect in Lancer

## Other recommendations

In alphabetical order, not merit-based.

Should be compatible with each other and the system as of last time of page edit.

* [Adventure Log](https://foundryvtt.com/packages/adventure-log/) - Use templated journals for fancy mission logs. Developed for Lancer, but works anywhere.
* [Arms Reach](https://foundryvtt.com/packages/arms-reach) - so players can only open door if their token is adjacent to the door.
* [Bar Brawl](https://foundryvtt.com/packages/barbrawl) - Customize your token's bars to your heart's content!
* [Combat Booster](https://foundryvtt.com/packages/combatbooster) - Mark whose turn it currently is, among other features. Works well with Lancer Initiative.
* [Combat Numbers](https://foundryvtt.com/packages/combat-numbers) - Minor visual improvement. Pops up little numbers when units take damage
* [Combat Tracker Effect Icon Tooltips](https://foundryvtt.com/packages/ct-effect-tooltips) - shows a tooltip when hovering over an effect icon in the combat tracker.
* [Cycle Token Stack](https://foundryvtt.com/packages/cycle-token-stack) - Have a bunch of tokens overlapping each other? Just keep clicking to get to the next one!
* [Chat Portrait](https://foundryvtt.com/packages/chat-portrait) - so that the picture of the PC and NPC show up with roll and chat messages. 
* [Dice Tray](https://foundryvtt.com/packages/dice-calculator) - to have buttons to roll dice instead of typing a function
* [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice) - so you have 3d Dice that Roll on the screen
* [Drag Ruler](https://foundryvtt.com/packages/drag-ruler) - Show how far you've dragged your tokens, and even indicate if you're going over your speed!
  * You can use `actor.data.data.derived.mm.Speed` to indicate your tokens' speed
  * [Terrain Ruler](https://foundryvtt.com/packages/terrain-ruler) + [Enhanced Terrain Layer](https://foundryvtt.com/packages/enhanced-terrain-layer) - Allows the creation of difficult terrain that interacts with the Drag Ruler and is displayed to the players when dragging the tokens around.
  * [Lancer Speed Provider](https://foundryvtt.com/packages/lancer-speed-provider) - Accounts for boost from overcharge as well as status conditions that affect movement.
* [Drag Upload](https://foundryvtt.com/packages/dragupload/) - so you can drag and drop images straight from your desk top to Foundry
* [Ernie's Modern UI](https://foundryvtt.com/packages/ernies-modern-layout) - is nice. Combine this with Tidy UI
* [FX Master](https://foundryvtt.com/packages/fxmaster) - for weather and filter Effects
* [Less Fog](https://foundryvtt.com/packages/lessfog) - so Fog of war is not just black and players can see explored area in the map.
* [Maestro](https://foundryvtt.com/packages/maestro) - allows for sound effects on item usage and turn start ([see notes](https://github.com/Eranziel/foundryvtt-lancer/wiki/Module-Configuration-Notes#Maestro)).
* [Mount Up](https://foundryvtt.com/packages/foundryvtt-mountup) - allows tokes to carry or be carried by other tokens ( this is good for grappling XD)
* [Parallaxia](https://foundryvtt.com/packages/parallaxia/) - for cool moving background stuff 
* [Permission Viewer](https://foundryvtt.com/packages/permission_viewer) - for easier Permission change on actors and items 
* [Pings](https://foundryvtt.com/packages/pings/) - Call attention to a specific place! You can add a fancy sci-fi icon for _aesthetic_ too
* [PopOut!](https://foundryvtt.com/packages/popout) - Pop out any sheet into its own window. Essential for anyone who wants to use multiple screens!
* [Resource Icons](https://foundryvtt.com/packages/resource-icons) - to add numerical status icons to tokens, similar to Roll20's functionality.
* [Sensor-Sight](https://github.com/BoltsJ/sensor-sight) - Show tokens within sensors of your mech easily. **Requires manual installation**
* [Show Art](https://foundryvtt.com/packages/token-hud-art-button) - Pull up that fancy PC/NPC art you commissioned, no more low-res portraits!
* [Token Action HUD](https://foundryvtt.com/packages/token-action-hud/) - Take most actions without needing to open your Pilot's sheet! Now with dedicated LANCER support.
* [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt) - Want to see E-Def, Evasion and more by just hovering over a token? Now you can! Fully configurable to meet your needs.
  * We have a sample setup [here](https://gist.github.com/Eranziel/c25e66938c4b3328deb56f03ed9a823c)
  * Three setup options by DancingGolem#9010 on Pilot NET is available [here](https://drive.google.com/drive/folders/1PWTdqUr-IX1bxeqkU0mmxkdTn9SIzqVz?usp=sharing). A screenshot is available in the folder.
* [Token Hotbar](https://foundryvtt.com/packages/foundry-token-hotbar) - Have a macro hotbar that swaps based on the highlighted token.
* ~~[T is for Target](https://foundryvtt.com/packages/t-is-for-target)~~ (now builtin to foundry) - Target tokens by just hovering & pressing T
* [Wall Height](https://foundryvtt.com/packages/wall-height) - for messing with line of sight.

# Other
## Macros
Note that any macro that doesn't have an associated github repository may be outdated. Any updates will be pinned in [PilotNET](https://discord.gg/DWv5xYZRvf).
### Condition Macros

**You need the FX Master, Furnace, and Token Magic Effects modules installed to use this**

Flintwyrm & Wrmling put together an amazing package of modules that can be used to apply effects to units with conditions applied to them.
You can find a download [here](https://cdn.discordapp.com/attachments/760966283545673730/774863160258592798/Lancer_VTT_Condition_FX_0.0.3), but be sure to check the Discord channel's pins as there may be a newer version available

To use them you must have **The Furnace + Token Magic** modules installed. Second you will need **Adventure Importer / Exporter** module to import this Packet into your game. 

Download this packet, go into your world (make sure all of these modules are active) and then go to Game Settings > Configure Setting > Module Setting > Adventure Importer / Exporter > Import Adventure. 

Now these Macros will appear as a Compendium Folder under Macros

### Vlad Combat Drill
Thanks to WHITESPINE for putting this together.

To use, make a new macro, set it to type "Script", then copy paste the contents of [this file](https://cdn.discordapp.com/attachments/760966283545673730/763549059121283112/drill.js) in. Then simply activate the macro to compute damage (it prompts for more info)

### Repair Macro
A custom macro to repair all selected tokens.

Code is available [on PilotNET here](https://discordapp.com/channels/426286410496999425/760966283545673730/777742512391192617)

## Foundry Setup
Need to install Foundry quickly? Bolts put together a neat script [here](https://gist.github.com/BoltsJ/02216f0f779a510f09625d428af76987) for Debian-based Linux servers!