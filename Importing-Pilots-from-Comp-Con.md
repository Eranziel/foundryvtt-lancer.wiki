## Set up a Comp/Con account 

If you already have a Comp/Con account, you can skip this section.

<details>
<summary><b>Setting up a Comp/Con Account step by step</b></summary>

In the bottom left corner of the [Comp/Con](https://compcon.app/) main page select the login button.  
![](https://i.imgur.com/mm4HytD.png)

Choose **“Create Account”** in the dialog that pops up.  
![](https://i.imgur.com/sMFbT3E.png)

Fill in your email and your desired password, then click submit. The dialog will ask for a verification code.  
**⚠️ Do not not use the same password as your email ⚠️**  
![](https://i.imgur.com/7nPtSPy.png)
![](https://i.imgur.com/gGVUdQ6.png)

Go to your email and look for an email from `compcon@massifpress.com`. Be sure to check your spam folder if it's not in the inbox. In it will be a verification code. Copy that code and paste it in the dialog and click **“Confirm Verification Code”**.  
![](https://cdn.discordapp.com/attachments/824055460386177064/883420625878777936/unknown.png)

Once confirmed you can now sign in with your email and password in the log in page. After logging in you'll be presented with the management page. You can close this and proceed.  
![](https://i.imgur.com/hApcceW.png)

</details>

## Create a pilot in Comp/Con and get the Share Code

If you are importing a pilot, you can skip this section.  

<details>
<summary><b>Creating a pilot and getting the Share Code</b></summary>
  
Make sure you are signed in to Comp/Con, and go to the **“Pilot Roster”**.  Select **“Create New Pilot”** from the bottom of the pilot list.  
![](https://i.imgur.com/F6CNe2y.png)

Choose **“Create New Pilot”**, and follow the wizard.

ℹ️ The Share Code is also available from the **“Get Share Code”** option in the cog menu on the Roster page or character sheet.

Once pilot creation is complete, click on the pilot in the list. On the bottom navigation bar, open the gear menu and select **“Get Share Code”**
![](https://i.imgur.com/MhI53xN.png)

Copy the Share Code to your clipboard and send it to your GM. It will be 6 alphanumeric characters, something like this:  
`HL3WEN`

</details>

## Importing a pilot into your Comp/Con account

If you already have the pilots imported into Comp/Con, you can skip this section.

<details>
<summary><b>Importing a pilot via Share Code</b></summary>

Go to the **“Pilot Roster”**.  Select **“Import Pilot”** from the bottom of the pilot list.  
![](https://i.imgur.com/F6CNe2y.png)

Choose **“Import From Share Code”**, then paste the Share Code into the box and click the **“Search”** button. Once the pilot data is loaded you will be able to choose between importing as a remote resource, or as a copy. If you want to import the pilot into Foundry via login, you will have to import as a copy.
![](https://i.imgur.com/s2jctbT.png)

</details>

## Logging in to your Comp/Con account in Foundry

<details>
<summary>ℹ️ If players are going to import their own pilots, they will need need the **“Create New Actors”** permission in Foundry's permission configuration in order to create Mechs and Deployables.</summary>

![](https://i.imgur.com/6hhq6QH.png)
</details>

Go to the **“Game Settings”** sidebar tab and click the **“Comp/Con Login”** button.  
![](https://i.imgur.com/CaseZUD.png)

Enter the email you use for Comp/Con and your Comp/Con password into the form and click the **“Login”** button.  
![](https://i.imgur.com/L78IXes.png)

## Importing a pilot from Comp/Con to Foundry

**⚠️ Make sure to import all LCPs used before importing a pilot ⚠️**  
[Importing LCPs](https://github.com/Eranziel/foundryvtt-lancer/wiki/FAQ#wheres-all-my-data-to-build-npcs-and-players)

Go to the **“Actors”** tab in Foundry and click the **“Create Actor”**. Enter a name and make sure the type is set to pilot.  
ℹ️ If the Pilot is in a folder, all of their Mechs and Deployables will import into that same folder.  
![](https://i.imgur.com/6YsgUiP.png)

Right-click on the actor in the sidebar and choose **“Configure Permissions”** from the menu. Select observer for **“All Player”** if you want players to be able to see each others' character sheets. Select Owner for the player that the Pilot belongs to.  
![](https://i.imgur.com/eRDKDC3.png) ![](https://i.imgur.com/qr9CCHa.png)

Go to the character sheet and select the **“RM-4://SYNC”** tab. Click on the dropdown box and select the Pilot you want to import. You cannot import pilots that are loaded as remote resources with this method - paste the Share Code into the dialog box instead.
![](https://i.imgur.com/TM7iDaW.png)

Click on the button in the **“Download”** section and the import will begin. Once completed, check the Pilot and their Mechs and Deployables to verify everything imported correctly. Manual tweaks can be made as well.  
![](https://i.imgur.com/lBHxJzr.png) ![](https://i.imgur.com/eNZtOic.png)

## Lancer version referenced
Lancer v1.0.0 or upwards