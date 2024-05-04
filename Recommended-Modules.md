# Modules
Below are modules that are highly recommended to enhance your Lancer experience. Note that we can't _guarantee_ compatibility, but anything here has been used by someone playing Lancer at one point.

Unless specified otherwise, these should all be available using the Foundry module browser

Originally based off a list Flintwyrm put together in [PilotNET](https://discord.gg/DWv5xYZRvf), with a few additions.

## Highly recommended
* [Hex Size Support](https://foundryvtt.com/packages/hex-size-support/) - provides options to offset token art (useful for square and gridless too!), tweaking token border size & colour, and flipping the orientation of even-sized tokens.

## Other recommendations

In alphabetical order, not merit-based.

Should be compatible with each other and the system as of last time of page edit.

* [Bar Brawl](https://foundryvtt.com/packages/barbrawl) - Customize your token's bars to your heart's content!
  * [Here](https://github.com/Kuenaimaku/lancer-bar-brawl-configs) is a repo with a bunch of brawl configs.
* [Combat Booster](https://foundryvtt.com/packages/combatbooster) - Mark whose turn it currently is, among other features. Works well with Lancer Initiative.
  * Alternatively, [Monk's Combat Marker](https://foundryvtt.com/packages/monks-combat-marker) and/or [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details)
* [Combat Tracker Effect Icon Tooltips](https://foundryvtt.com/packages/ct-effect-tooltips) - shows a tooltip when hovering over an effect icon in the combat tracker.
* [Chat Portrait](https://foundryvtt.com/packages/chat-portrait) - so that the picture of the PC and NPC show up with roll and chat messages. 
* [Dice Tray](https://foundryvtt.com/packages/dice-calculator) - to have buttons to roll dice instead of typing a function
* [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice) - so you have 3d Dice that Roll on the screen
* [Drag Ruler](https://foundryvtt.com/packages/drag-ruler) - Show how far you've dragged your tokens, and even indicate if you're going over your speed!
  * You can use `actor.data.data.derived.mm.Speed` to indicate your tokens' speed
  * [Terrain Height Tools](https://github.com/Wibble199/FoundryVTT-Terrain-Height-Tools) WIP module to quickly paint hexes with specified fill and stroke styles. Does not (yet) work on squares. [Module link](https://github.com/Wibble199/FoundryVTT-Terrain-Height-Tools/releases/download/v0.0.1/module.json)
  * [Terrain Ruler](https://foundryvtt.com/packages/terrain-ruler) + [Enhanced Terrain Layer](https://foundryvtt.com/packages/enhanced-terrain-layer) - Allows the creation of difficult terrain that interacts with the Drag Ruler and is displayed to the players when dragging the tokens around.
  * [Lancer Speed Provider](https://foundryvtt.com/packages/lancer-speed-provider) - Accounts for boost from overcharge as well as status conditions that affect movement.
* [Drag Upload](https://foundryvtt.com/packages/dragupload/) - so you can drag and drop images straight from your desk top to Foundry
* [Ernie's Modern UI](https://foundryvtt.com/packages/ernies-modern-layout) - is nice. Combine this with Tidy UI.
  * If you notice UI or layout bugs with the system, disable this first when debugging/testing.
* [FXMaster](https://foundryvtt.com/packages/fxmaster) - for weather and filter Effects.
* [Grid Aware Templates](https://foundryvtt.com/packages/grid-aware-templates) - makes templates conform more closely to Lancer's RAW AoE patterns.
* [Lancer Clocks](https://foundryvtt.com/packages/lancer-clocks) - a simple alternate sheet for narrative clocks 
* [Lancer Weapon FX](https://foundryvtt.com/packages/lancer-weapon-fx) - automatically adds weapon attack animations for all official Massif content.
* [Less Fog](https://foundryvtt.com/packages/lessfog) - so Fog of war is not just black and players can see explored area in the map.
* [Maestro](https://foundryvtt.com/packages/maestro) - allows for sound effects on item usage and turn start ([see notes](https://github.com/Eranziel/foundryvtt-lancer/wiki/Module-Configuration-Notes#Maestro)).
* [Mount Up](https://foundryvtt.com/packages/foundryvtt-mountup) - allows tokes to carry or be carried by other tokens ( this is good for grappling XD)
* [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) - for easier Permission change on actors and items.
* [PnP](https://foundryvtt.com/packages/pointer) - More customizable pointer and ping module.
* [PopOut!](https://foundryvtt.com/packages/popout) - Pop out any sheet into its own window. Essential for anyone who wants to use multiple screens!
* [Show Art](https://foundryvtt.com/packages/token-hud-art-button) - Pull up that fancy PC/NPC art you commissioned, no more low-res portraits!
* [Status Icon Counters](https://foundryvtt.com/packages/statuscounter/) - add numbers to status icons on tokens, similar to Roll20's functionality.
* [Tile Scroll](https://foundryvtt.com/packages/tile-scroll) - Scroll, rotate, and repeat tiles over time.
  * [Parallaxia](https://foundryvtt.com/packages/parallaxia) is a v9 equivalent.
* [Token Action HUD](https://foundryvtt.com/packages/token-action-hud/) - Take most actions without needing to open your Pilot's sheet! Now with dedicated LANCER support.
* [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt) - Want to see E-Def, Evasion and more by just hovering over a token? Now you can! Fully configurable to meet your needs.
  * [Here](https://github.com/Kuenaimaku/lancer-tta-configs) is a repo with a bunch of demo configs.
  * We have a sample setup [here](https://gist.github.com/Eranziel/c25e66938c4b3328deb56f03ed9a823c)
* [Wall Height](https://foundryvtt.com/packages/wall-height) - for messing with line of sight.

# Other
## Foundry Setup
Need to install Foundry quickly? Bolts put together a neat script [here](https://gist.github.com/BoltsJ/02216f0f779a510f09625d428af76987) for Debian-based Linux servers!