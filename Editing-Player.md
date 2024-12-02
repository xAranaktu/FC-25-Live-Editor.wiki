# Table of Contents
- [Make Backups!](#make-backups-)
- [In-game Screen](#in-game-screen)
- [Editing Players in Squad File](#editing-players-in-squad-file)
- [Open Player Editor](#open-player-editor)
- [Editing Attributes](#editing-attributes)
- [Editing Player Name](#editing-name)
- [Editing Season Stats](#editing-stats)
- [Team Selection Bias](#team-selection-bias)
- [Changing Head Model](#changing-head-model)
- [Saving Changes](#saving-changes)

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

# Editing Players in Squad File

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

# Editing Attributes

[Video](https://youtu.be/POSxSDRGaDc) that you can follow

To edit player attributes:
1. Click on `Attributes` Tab

![](https://i.imgur.com/fAEk8Qn.png)

2. Change attributes as you want
3. [Apply Changes](#Saving-changes)

# Editing Name

To edit player name:
1. Click on `Player Name` button

![](https://i.imgur.com/4nyZc9F.png)

2. New popup will appear. 
3. On left side you have `Name Ids`, it's a pool of names that exist in game if you don't want to create custom name. It's also crucial for commentary. If you want to have a youth player with Messi commentary you should set the same name IDs (hovewer, it sometimes doesn't work)
4. On right side you have `Custom Name`. Here you can define any name you want. It has higher priority than `Name Ids`.

![](https://i.imgur.com/434N8gN.png)
![](https://i.imgur.com/Pns9dkZ.png)

5. After you have filled the inputs press the `Save` button

![](https://i.imgur.com/Jx6OoVU.png)

6. From now on you should be able to see the new player name in-game. **In some cases it may be required to save your career, exit and load it again to clear the player names in-game cache.**

# Editing Season Stats

You can edit goal scored, assists and clean sheets acquired by player in the currently ongoing season.
This is **available only in career mode and for players that participate in the same competitions as the team you manage + European cups**.

To edit player stats:
1. Click on `Season Statistics` Tab.
2. Click on `-`/`+` to decrease/increase the value. (Don't go below 0 and above 100 if you don't want to break your career)

![](https://i.imgur.com/oASCLdf.png)

3. New value will be automatically saved. You don't need to confirm it anywhere.

# Team Selection Bias

In `Player Editor` -> `Other` you can find two fields:
- `Selection Bias`
    - Higher value means higher chance to be included in starting XI. `0` means no selection bias at all. Set on `1000` to ensure that player will always play.
- `Position on Pitch`
    - Position where the player will play. Leave `auto` to let the Manager AI decide. `Selection Bias` must be higher than `0` to make this take effect.

![](https://i.imgur.com/cLhW6IW.png)

This is similar to [Freeze Lineup](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Formation-Editor#how-to-freeze-lineup), but instead of freezing lineup of 11 players, you can just ensure that 1, 2 or 3 players for example will be included in starting 11 and the rest will be decided by Manager AI.

![](https://i.imgur.com/0hy8FlR.png)

Probably it's ignored in games played between two CPU teams. 
Use this only in player career mode or in manager career mode to edit your next oponnent starting 11


After you have changed the selection bias, [Apply Changes](#Saving-changes) and make sure you have saved the selection bias before you clicked on "Play Match" button in-game.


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

# Saving Changes

After you edit player you need to save him to let the game know that you edited something
This can be done by clicking on `Player` -> `Save` in top left corner of the player editor window

![](https://i.imgur.com/QzABcNY.png)


- To be able to see the changes in game you need to re-enter current screen. For example, if you are in squad hub you will need to exit squad hub and enter squad hub again to be able to see the changes.
- Save your career to make the changes permanently.
