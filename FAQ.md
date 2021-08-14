# FAQ from Discord

## What is the state of Lancer for Foundry 0.8.x?

:rotating_light: **PSA: ALWAYS BACKUP YOUR FOUNDRY DATA BEFORE UPDATING ANYTHING** :rotating_light: 

- Current stable release of Lancer is 0.1.20, which is compatible with Foundry 0.7.10. It still requires old-style LCPs (check the pins in #lancer-vtt on [PilotNET](https://discord.gg/drxVfR3vDn)), but otherwise is stable and usable. 0.1.20 will not work on Foundry 0.8.x.
- Lancer 0.9.x is a beta version which does support Foundry 0.8.x. However, running 0.9.x on an existing world created in 0.1.20 will break all of your actors, so don't do that! It can be installed using this manifest URL: https://raw.githubusercontent.com/Eranziel/foundryvtt-lancer/beta-release/src/system.json. It uses current-version LCPs, has more automation than 0.1.20, and is otherwise at feature-parity with the stable release. 
- **TLDR and our recommendations**: if you are running an existing Lancer world, stay on Foundry 0.7.10/Lancer 0.1.20. If you are starting new (or feel like rebuilding your world from scratch), use Foundry 0.8.x and install Lancer 0.9.x (see above for manifest URL).

Rest assured that we are working on releasing a version which is both compatible with Foundry 0.8.x and backwards compatible with old Lancer worlds. The last remaining challenge is that due to the radical changes to the Lancer system (unrelated to Foundry's update) the migration logic for 0.1.x -> 0.9.x is extensive and complicated.

## How do I get started?

Check out [PilotNET](https://discord.gg/drxVfR3vDn)'s pins in #lancer-vtt, it has a bunch of random guides.

Check out the [resources wiki](https://github.com/Eranziel/foundryvtt-lancer/wiki/Resources) for recommended modules and macros

We recommend [Encounter Library](https://www.youtube.com/c/EncounterLibrary/playlists) for a non-Lancer guide to Foundry if you want to learn about everything it can do.

My recommendation: Just make a throwaway world, open it up, and start messing around. We tried to make it as intuitive to use as possible so you should be able to figure out the Lancer-specific stuff. You can always got to [PilotNET](https://discord.gg/drxVfR3vDn) with any questions you may have!

## How do I set up an NPC?

[See the GIF here](https://thumbs.gfycat.com/CandidHalfAnemoneshrimp-mobile.mp4)

## How do I set up hexes?

Use the [Hex Size Support](https://foundryvtt.com/packages/hex-size-support/) module. After installing, make sure it's enabled for your world:

![](https://cdn.discordapp.com/attachments/760966283545673730/783745399764025364/Screenshot_621.png)
![](https://cdn.discordapp.com/attachments/760966283545673730/783745696703578142/unknown.png)

[Then see this GIF for hex setup and token assignment](https://gfycat.com/uncommonneglectedarcherfish)

More details can be found on [the HSS page](https://github.com/Ourobor/Hex-Size-Support)

## I want to use complex maps with multiple levels

Two great modules for that that do slightly different things:

 - [Multilevel Tokens](https://github.com/grandseiken/foundryvtt-multilevel-tokens)
 - [Roof and Overhead Tiles](https://foundryvtt.com/packages/roofs/)

## Where's all my data to build NPCs and players?

See [here](https://github.com/Eranziel/foundryvtt-lancer#lancer-compendium-manager-aka-lcp-importer)

## How do I do [insert basic thing]

Probably worth checking out the [Foundry Knowledge Base](https://foundryvtt.com/kb/)