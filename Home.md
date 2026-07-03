> Welcome **pilot**!
>
> Is your mech ready for some action? The vault is open and we're the first ones to the party. Let's get down to it.

This wiki will cover the basic elements to get your Lancer Game up and running on Foundry VTT.

# What is Lancer?
_Lancer_ is a mud and lasers RPG set in a distant future in which you play the role of elite mech pilots that will decide the fate of the galaxy. Lancer RPG is published by [Massif Press](https://massif.netlify.app/) and was created by Tom Parkinson Morgan and Miguel Lopez.

## What do I need to play?
- One license of Foundry VTT. You may self-host or use a hosting service to run your instance of the server.
- At least one copy of the [core rulebook](https://massif-press.itch.io/corebook-pdf) which contains all the rules, including the rules for the Gamemaster, who will run the game. Bundled with the rulebook, you'll find LCPs that'll be required to create NPCs.
  - [Comp/Con](http://compcon.app/) accounts, in which you can create your PCs in an easy and straightforward fashion. 
    - Check [our tutorial](https://github.com/Eranziel/foundryvtt-lancer/wiki/Importing-Pilots-from-Comp-Con) to see how to import your Comp/Con pilots to your Foundry server.
    - Currently, it's not possible to import NPCs and NPC encounters created on Comp/Con.

You can find resources and tips on how to run Lancer on the discord server [Pilot.net](https://discord.com/invite/lancer). There you can find guides, maps and other resources that can help you run it smoothly. If you're a Game Master check out the #gm-corner, #rules-discussion and the #lancer-vtt for more information, as well as the #resource-hub.

# Setting up your game

## How do I set up my Foundry Server?
We recommend checking out [Encounter Library](https://www.encounterlibrary.com/) to start learning about how to configure and run Foundry VTT. They also have basic instructions for players, in case you won't be running the game. You can also find more information over at [Foundry's Knowledge Base](https://foundryvtt.com/kb/) to see more information about Foundry VTT.

A list of [Recommended Modules](https://github.com/Eranziel/foundryvtt-lancer/wiki/Recommended-Modules-(v11)) to look at.

[Eravel's Lancer Foundry Guide](https://docs.google.com/document/d/1VoSrsI_RnlDtrmshNWRdTdY5Xl3eB3oxUxEJt1Vqj44/edit?usp=sharing), though outdated, also has a lot of detailed advice and how-to's.

## First Time Setup
Install the latest stable release of **Foundry version 13**. See [this guide](https://foundryvtt.com/article/installation/).

Open Foundry, install the Lancer system, and create a new world. The system should prompt you to build the compendium. This **does not** import NPC data - you have to do that yourself. Download the "Core NPC LCP for old.compcon.app" from [Lancer's Itch page](https://massif-press.itch.io/corebook-pdf). Load that into your Foundry with the Compendium Manager.

You will need to create the scenes in which your the combat encounters will take place in, as well as character sheets (actors) for your players as well as for the NPCs.

:warning: to give your players the ability to sync their own characters to Foundry, give them permission to **"Create Actors"** or they won't be able to import from Comp/Con directly.

## Creating Actors
There are 4 types of actors on Lancer for Foundry VTT.
- **Pilots** - Basic PC character sheet. You'll need at least one for each player. These will be linked to the mechs and deployables the combo will need.
- **Mechs** - Mechs are the sheets that will be mostly used in combat. Will be linked to the Pilot sheet. These will be created when you [import the pilot's sheet](https://github.com/Eranziel/foundryvtt-lancer/wiki/Importing-Pilots-from-Comp-Con). If you aren't using Comp/Con you'll have to create these manually.
- **Deployables** - Refer to the systems that create deployables. These are created on sync, but won't be statted out or have tokens for it, so remember to fill these out before starting your session.
- **NPCs** - Create one of these for every type of enemies your players will be facing. These use the NPC creation rules on the GM's Section of the book. You can drag and drop classes, templates and traits from the compendium to fill these.

### Creating NPCs
[See the GIF of creating an NPC here](https://thumbs.gfycat.com/CandidHalfAnemoneshrimp-mobile.mp4), or
<details>
<summary>Follow these 9 steps to create your NPCs in Foundry. Takes less than 3 minutes each.</summary>

***

1. Click on the **"Compendium Packs"** icon on the top right menu

![](https://i.imgur.com/mQJJsl8.png)

2. Scroll down on the compendium's list and click on the **"NPC Class"** and **"NPC Template"** to open them.

![](https://i.imgur.com/UjLTAwA.png)

3. Click on the **"Actors Directory"** on the top right menu

![](https://i.imgur.com/a5qghc9.png)

4. Click on the **"Create New Actor"** button just below the icons.
5. Give it a **name** and select the **"npc"** option for it's **type**.

![](https://i.imgur.com/aNb6s35.png)

6. Click and drag the desired class and template to the sheet. This will fill the sheet with the base stats, systems, traits and weapons.

![](https://i.imgur.com/MHBpaLD.png)
![](https://i.imgur.com/lOHRyy2.png)

7. You can define the tier of the npc directly on its sheet, on the top left.

8. For optional features, you can click on the npc's class or template. This will open it's list of features, from which you can drag the ones you need back to the sheet.

![](https://i.imgur.com/zb52pAJ.png)

9. In case you need to customize the npc's stats, you may open it's class and make the necessary changes. Don't worry, it'll not affect the compendium.

![](https://i.imgur.com/Zm9ezqX.png)

</details>