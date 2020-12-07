# Modules
Below are modules that are highly recommended to enhance your Lancer experience. Note that we can't _guarantee_ compatibility, but anything here has been used by someone playing Lancer at one point.

Unless otherwise listed, these should be available using the Foundry module browser

This is based off a list Flintwyrm put together in [PilotNET](https://discord.gg/DWv5xYZRvf), with a few additions.
## Highly recommended
Modules that you should really be using
* [Lancer Conditions](https://github.com/Eranziel/lancer-conditions) - Adds a variety of token status icons, graphics thanks to Cancermantis and Hayley on [PilotNET](https://discord.gg/DWv5xYZRvf). Must be installed from Github
* [Hex Token Size Support](https://foundryvtt.com/packages/hex-size-support/) - Makes Foundry's support for size >1 mechs _vastly_ better
* [Lancer Initiative](https://foundryvtt.com/packages/lancer-initiative/) - Reworks Foundry's initiative to work more like you'd expect in Lancer
* [Status Icon Counter](https://foundryvtt.com/packages/statuscounter/) - to add numbers to status icons. Want to apply multiple stacks of burn? Here's how!

## Other recommendations
* [Sensor-Sight](https://github.com/BoltsJ/sensor-sight) - Show tokens within sensors of your mech easily. **Requires manual installation**
* Bar Brawl - Customize your token's bars to your heart's content!
* PopOut! - Pop out any sheet into its own window. Essential for anyone who wants to use multiple screens!
* Token Action HUD - Take most actions without needing to open your Pilot's sheet! Now with dedicated LANCER support.
* Token Tooltip Alt - Want to get E-Def, Evasion and more by just hovering over a token? Now you can! Fully configurable to meet your needs.
* Token Hotbar - Have a macro hotbar that swaps based on the highlighted token.
* T is for Target - Target tokens by just hovering & pressing T
* Wall Height - for messing with line of sight.
* Cycle Token Stack - Have a bunch of tokens overlapping each other? Just keep clicking to get to the next one!
* Less Fog - so Fog of war is not just black and players can see explored area in the map.
* About Face - to indicate the direction a token is look in and to rotate a token in place.
* Arms Reach - so players can only open door if their token is adjacent to the door.
* Chat Portrait - so that the picture of the PC and NPC show up with roll and chat messages. 
* Dice Tray - to have buttons to roll dice instead of typing a function
* Drag Upload - so you can drag and drop images straight from your desk top to Foundry
* Dice So Nice! - so you have 3d Dice that Roll on the screen
* Combat Numbers - Minor visual improvement. Pops up little numbers when units take damage
* Ernie's Modern UI - is nice. Combine this with Tidy UI
* FX Master - for weather and filter Effects
* Mount Up - allows tokes to carry or be carried by other tokens ( this is good for grappling XD)
* Parallaxia - for cool moving background stuff 
* Permission Viewer - for easier Permission change on actors and items 
* Roof & Overhead Tiles - to put roofs above your map that disappear automatically
* Show Drag Distance - so you dont have to pull out the ruler tool.
  * Note: May have trouble with mechs size >1
* The Furnace - a lot of modules require this to work so I just put it in there. it is specifically for macros and other quality of life improvements with the drawing tools
* Turn Marker - mark the current character's turns token.
* Combat Tracker Effect Icon Tooltips - shows a tooltip when hovering over an effect icon in the combat tracker.

# Other
## Macros
Note that any macro that doesn't have an associated github repository may be outdated. Any updates will be pinned in [PilotNET](https://discord.gg/DWv5xYZRvf).
### Condition Macros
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

### Template Macros 
A pack to place your choice of AOE templates

Requires the use of [Adventure Import/export](https://github.com/cstadther/adventure-import-export)

Code available [here](https://cdn.discordapp.com/attachments/760966283545673730/780565243679473674/Lancer_VTT_Condition_FX_0.0.3)

### Structure/Stress Macros
Available [here](https://gist.github.com/BoltsJ/33cb0d6a442f31eb3f5e46739bf35ada).

Import the tables by creating a blank table then right click -> import the text from each file. The JS files are imported by creating a new macro and copy/pasting the code in. You can also see the [installation guide here](https://cdn.discordapp.com/attachments/760966283545673730/784949804886261760/overheatMacro.gif)

Once both are completed you should be able to use the macro to roll on the tables!

## Foundry Setup
Need to install Foundry quickly? Bolts put together a neat script [here](https://gist.github.com/BoltsJ/02216f0f779a510f09625d428af76987) for Debian-based Linux servers!