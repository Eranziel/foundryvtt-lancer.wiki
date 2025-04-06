# Modules
Below are modules that may be useful to enhance your Lancer experience. Note that we can't _guarantee_ compatibility, but anything here has been used by someone playing Lancer at one point.

Unless specified otherwise, these should all be available using the Foundry module browser

Originally based off a list Flintwyrm put together in [PilotNET](https://discord.gg/DWv5xYZRvf), updated and curated since.

In alphabetical order, not merit-based.

Should be compatible with each other and the system as of last time of page edit.

## Highly recommended
* [Token Border Supplements](https://foundryvtt.com/packages/hex-size-support/) - provides options to offset token art, tweaking token border size & colour, and flipping the orientation of even-sized tokens on hex grids.

## Narrative Clocks

These are the recommended modules for using narrative progress clocks. They each offer a different UX. You don't need all of them, but they shouldn't interfere with each other if you want the different options.

* [Challenge Tracker](https://foundryvtt.com/packages/challenge-tracker) - DnD 4e-style skill challenge clocks
* [Clock-Works](https://foundryvtt.com/packages/clock-works) - Adds a sidebar tab to display clocks
* [Global Progress Clocks](https://foundryvtt.com/packages/global-progress-clocks) - Adds a HUD for narrative clocks next to the sidebar.
<!-- TODO: Remove or replace when it or Progress Clocks updates to support v12
* [Lancer Clocks](https://foundryvtt.com/packages/lancer-clocks) - Uses actors that can be placed as tokens on the map -->

## Game Mechanics

* [LANCER Alternative Structure](https://foundryvtt.com/packages/lancer-alt-structure) - replaces the core rules structure/stress tables with those from Maria Lopez's alternatives.

## UI/UX Tweaks

These can add shortcuts to various features, add or tweak information displays or add new UI elements

* [Anarchist Overlay](https://github.com/szymon-baranczyk/anarchist-overlay) - Allows for arbitrary HTML to be rendered above the canvas. For example, generating a mission briefing-like text crawl. [Manifest URL](https://github.com/reynevan24/anarchist-overlay/releases/latest/download/module.json).
* [Annoying's Lancer Alternative Sheets](https://foundryvtt.com/packages/lancer-alternative-sheets) - Excellent alternative actor sheets, so far for Mechs and NPCs.
* [Bar Brawl](https://foundryvtt.com/packages/barbrawl) - Customize your token's bars to your heart's content!
  * [Here](https://github.com/Kuenaimaku/lancer-bar-brawl-configs) is a repo with a bunch of brawl configs.
* [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock) - Add a carousel-style initiative tracker across the top of the screen. Very configurable. Recommended settings for Lancer:
  * Carousel Style: No Carousel
  * Show System Icons: Portrait (this adds turn-activation buttons to the carousel cards)
  * Player Border: If you don't like the decoration below player portraits in the carousel, delete the value of this setting
  * In the standard combat configuration (cog button on combat tab), set Tracked Resource to `hp.value` and Tracked Resource 2 to `heat.value`.
* [Combat Booster](https://foundryvtt.com/packages/combatbooster) - Mark whose turn it currently is, among other features. Works well with Lancer Initiative.
  * Alternatively, [Monk's Combat Marker](https://foundryvtt.com/packages/monks-combat-marker) and/or [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details)
* [Combat Tracker Effect Tooltips](https://foundryvtt.com/packages/ct-effect-tooltips) - shows a tooltip when hovering over an effect icon in the combat tracker.
* [Chat Portrait](https://foundryvtt.com/packages/chat-portrait) - so that the picture of the PC and NPC show up with roll and chat messages. 
* [Dice Tray](https://foundryvtt.com/packages/dice-calculator) - to have buttons to roll dice instead of typing a function
* [Elevation Ruler](https://foundryvtt.com/packages/elevationruler) - Show how far you've dragged your tokens, and even indicate if you're going over your speed!
  * [Lancer Ruler Integration](https://foundryvtt.com/packages/lancer-speed-provider) - Adds movement range info to elevation ruler.  Accounts for boost from overcharge as well as status conditions that affect movement.
  * [Terrain Mapper](https://foundryvtt.com/packages/terrainmapper) - Use Scene Regions to indicate elevation and difficult terrain
* [Grid-Aware Auras](https://foundryvtt.com/packages/grid-aware-auras) - Attach auras to tokens which obey grid sizes. Very configurable.
* [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) - for easier Permission change on actors and items.
* [PopOut!](https://foundryvtt.com/packages/popout) - Pop out any sheet into its own window. Essential for anyone who wants to use multiple screens!
* [Quick Status Select](https://discord.com/channels/426286410496999425/760966283545673730/1355339649371078656) - This adds a text input box to the token status menu to quickly filter which ones are visible. A v12 fork from Emmi is available by using this manifest URL: https://github.com/tw-blob/qss/releases/latest/download/module.json
* [Show Art](https://foundryvtt.com/packages/token-hud-art-button) - Pull up that fancy PC/NPC art you commissioned, no more low-res portraits!
* [Status Icon Counters](https://foundryvtt.com/packages/statuscounter/) - add numbers to status icons on tokens, similar to Roll20's functionality.
* [Terrain Height Tools](https://foundryvtt.com/packages/terrain-height-tools) Quickly paint hexes or squares with specified fill and stroke styles and calculate line of sight with a ruler or LoS checker that automatically finds the optimal points for computing LoS.
* [Token Action HUD Lancer](https://foundryvtt.com/packages/token-action-hud-lancer) - Adds a floating bar allowing access to actions and utility functions without opening the sheet. Powered by Token Action HUD Core.
  * A v12 fork (updated to use TAH Core 2.0+) is available by installing this manifest URL: https://github.com/tw-blob/fvtt-token-action-hud-lancer/releases/latest/download/module.json
  * **NOTE**: To use the non-fork version requires Token Action HUD Core to be locked at v1.5.7. ([Manifest URL](https://github.com/Larkinabout/fvtt-token-action-hud-core/releases/download/1.5.7/module.json)). TAH Lancer will not work with TAH Core 2.0+.
* [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt) - Want to see E-Def, Evasion and more by just hovering over a token? Now you can! Fully configurable to meet your needs.
  * [Here](https://github.com/Kuenaimaku/lancer-tta-configs) is a repo with a bunch of demo configs.
  * We have a sample setup [here](https://gist.github.com/Eranziel/c25e66938c4b3328deb56f03ed9a823c)
* [Quick Insert](https://foundryvtt.com/packages/quick-insert) - quickly search for items, actors, classes, anything you can insert into a scene or sheet.

## Audio/Visual Effects

Eye and ear candy.  Some of these have involved setups that may require more prep time.

* [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice) - so you have 3d Dice that Roll on the screen
* [FXMaster](https://foundryvtt.com/packages/fxmaster) - for weather and filter Effects.
<!-- TODO: restore when updated to v12
* [Lancer Combat Banner](https://foundryvtt.com/packages/lancer-combat-banner) - shows a banner across the screen at the start of each combatant's turn.-->
* [Lancer QoL](https://foundryvtt.com/packages/csm-lancer-qol) - a wide array of quality of life improvements and automation, including visual FX for a few common statuses. Check out the module's page and wiki for more details on its features. Be warned that the visual FX can be taxing on low-end machines, so be conscious of your players' experience when enabling those.
* [Lancer Weapon FX](https://foundryvtt.com/packages/lancer-weapon-fx) - automatically adds weapon attack animations for all official Massif content.
* [Less Fog](https://foundryvtt.com/packages/lessfog) - so Fog of war is not just black and players can see explored area in the map.
* [Tile Scroll](https://foundryvtt.com/packages/tile-scroll) - Scroll, rotate, and repeat tiles over time. Useful for vehicle maps.
* [Wall Height](https://foundryvtt.com/packages/wall-height) - for messing with line of sight.