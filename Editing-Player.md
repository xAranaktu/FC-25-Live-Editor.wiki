# Table of Contents
- [Make Backups!](#make-backups-)
- [In-game screen](#in-game-screen)
- [Editing players in Squad File](#editing-players-in-squad-file)
- [Open Player Editor](#open-player-editor)
- [Editing attributes](#editing-attributes)
- [Team Selection Bias](#team-selection-bias)
- [Changing Head Model](#changing-head-model)
- [Saving changes](#saving-changes)

The FC Live Editor tool is designed to work in **Manager Career Mode**. 
Some features may not work in player career mode or tournament mode.

It **won't work in online game modes like Pro Clubs/Volta/FUT**

# Make Backups!

Before you edit anything, you should make a backup of your save. Simply save your career on any other slot. If something will go wrong with your edits you will be able to restore your career at the point before you edited the player at any time.

# In-game screen

The common mistake is that people are editing their players while they are in "Edit Player" screen in-game. Don't do that!
Any changes you made in the tool will be overwritten with old player data when you exit the "edit player" screen.
You can be in squad hub or central or office. Literally anywhere except "Edit Player".

![](https://i.imgur.com/s4i6TJv.png)

# Editing players in Squad File

Yes, you can use this to edit players in squad file. Edit the player as the described below. 
After players are edited, in-game go to Customize -> Profiles -> Save Squads

![](https://i.imgur.com/SinXBQL.png)

Now whenever you will want to use this squad in your career, go to Customize -> Profiles -> Load Squads and load your save squad. 

Then when starting new career pick "Use Current Squads"

![](https://i.imgur.com/mcJlsHj.png)

# Open Player Editor

To open player editor:
- Run the FC 25 Live Editor. ([Getting Started Guide](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Getting-Started))
- Load the game mode where you want to edit player
- Press F9 on your keyboard to open the menu
- From `Features` click on `Players`

![](https://i.imgur.com/99Lz2ew.png)

- Find Player and Click on `Edit` icon to start editing him

![](https://i.imgur.com/wpk0nNt.png)

- You can now edit the player.

# Editing attributes

[Video](https://youtu.be/POSxSDRGaDc) that you can follow

To edit player attributes:
1. Click on `Attributes` Tab

![](https://i.imgur.com/fAEk8Qn.png)

2. Change attributes as you want
3. [Apply Changes](#Saving-changes)

# Changing Head Model

**This won't work for created player**

If you want to change headmodel of one of your players to Messi head model for example you will need his head model ID.
Head Model IDs are the same as the playerids. You can find the IDs in [this Google Spreadsheet](https://bit.ly/EAFC-25-IDS)
So, Messi headmodel is is `158023`.

In players editor:
1. Click on `Appearance` Tab
2. Change `Has HQ. Head` -> `Yes`
3. Change `Head Class` -> `Specific`
4. Change `Head Asset ID` to the ID you want. `158023` for Messi in this case
5. [Apply Changes](#Saving-changes)
6. Find the player in squad hub/transfer hub to confirm the change

![](https://i.imgur.com/nQ4WNvf.png)

![](https://i.imgur.com/rI7maKt.png)

If you want to remove the head model simply do the opposite:
1. Click on `Appearance` Tab
2. Change `Has HQ. Head` -> `No`
3. Change `Head Class` -> `Generic`
4. Change `Head Asset ID` to `0`
5. [Apply Changes](#Saving-changes)
6. Find the player in squad hub/transfer hub to confirm the change

# Saving changes

After you edit player you need to save him to let the game know that you edited something
This can be done by clicking on `Player` -> `Save` in top left corner of the player editor window

![](https://i.imgur.com/QzABcNY.png)


- To be able to see the changes in game you need to re-enter current screen. For example, if you are in squad hub you will need to exit squad hub and enter squad hub again to be able to see the changes.
- Save your career to make the changes permanently.
