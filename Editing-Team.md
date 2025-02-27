# Table of Contents
- [Make Backups](#make-backups)
- [Editing teams in Squad File](#editing-teams-in-squad-file)
- [Open Team Editor](#open-team-editor)
- [Editing Team Name](#editing-team-name)
- [Editing Transfer Budget](#editing-transfer-budget)
- [Editing Standings](#editing-standings)
- [Editing Fixtures](#editing-fixtures)
- [Match-Fixing](#match-fixing)
- [Saving changes](#saving-changes)
- [Other](#other)

The FC Live Editor tool is designed to work in **Manager Career Mode**. 
Some features may not work in player career mode or tournament mode.

It **won't work in online game modes like Pro Clubs/Volta/FUT**

# Make Backups!

Before you edit anything, you should make a backup of your save. Simply save your career on any other slot. If something will go wrong with your edits you will be able to restore your career at the point before you edited the player at any time.

# Editing teams in Squad File

Yes, you can use this to edit teams in squad file. Edit the team as the described below. 
After teams are edited, in-game go to Customize -> Profiles -> Save Squads

![](https://i.imgur.com/SinXBQL.png)

Now whenever you will want to use this squad in your career, go to Customize -> Profiles -> Load Squads and load your save squad. 

Then when starting new career pick "Use Current Squads"

![](https://i.imgur.com/mcJlsHj.png)

# Open Team Editor

To open team editor:

- Run the FC 25 Live Editor. ([Getting Started Guide](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Getting-Started))
- Load the game mode where you want to edit player
- Press F9 on your keyboard to open the menu
- From `Features` click on `Teams`

![](https://i.imgur.com/7ZUAdZ7.png)

- Find Team and Click on `Edit` icon to start editing

![](https://i.imgur.com/cVJXw2l.png)

- You can now edit the team.

# Editing Team Name

Live Editor is able to temporary overwrite team name. This change will be only visible when you play with the tool.

To change team name:
- Open the team you want to rename in the [Team Editor](#open-team-editor)
- Click on the team name button 

![](https://i.imgur.com/pWhYlW6.png)

- Fill the form and click "Save"

![](https://i.imgur.com/rHnV8Nb.png)

- Done

After you save the custom name will be stored in 

`C:\FC 25 Live Editor\extensions\global\custom_team_names.csv` 

or 

`C:\FC 25 Live Editor\extensions\careers\<save_uid>\custom_team_names.csv` (depending on the game mode you are loaded in when editing the name)

Deleting/Editing that file will allow you to restore original names.

# Editing Transfer Budget

In career mode you can edit transfer budget of the team that you manage. It's not available for teams managed by CPU.

To edit transfer budget:
- Click on `Basic Info` tab
- Edit `Transfer Budget` (Don't go above 2 000 000 000, unless you want to break your career save)

![](https://i.imgur.com/y7WcNE6.png)

- [Save Changes](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Editing-Team#saving-changes)


![](https://i.imgur.com/iY7HRpW.png)

# Editing Standings

This is **available only in career mode and for teams that participate in the same competitions as the team you manage + European cups**.

To edit the standing:

1. Click on `Standings` Tab
2. Click on `Competition Name` Tab
3. Click on `Home` or `Away` Tab.

![](https://i.imgur.com/qgvNumj.png)

4. Click on `-`/`+` to decrease/increase the value. (Don't go below 0 and above 100 if you don't want to break your career)
5. If you changed the `Win/Draw/Lose` count then make sure the number of played games is the same as if was before your changes. (For example if the team score was 0/0/3 then it should be 3/0/0, not 100/0/0)
6. New value will be automatically saved. You don't need to confirm it anywhere.

# Editing Fixtures

This is **available only in career mode and for teams that participate in the same competitions as the team you manage + European cups**.

Work only for Quick Simmed games!

You can reschedule league fixture (not recommended for cup games) or match-fix it. 
If you just want a team to win all their games check [Match-Fixing](#match-fixing)

To edit single fixture:

1. Click on `Fixtures` Tab
2. Click on `Edit` button for the fixture you want to reschedule or match-fix.

![](https://i.imgur.com/JJkC9zj.png)

3. To reschedule to match just edit the date in right column.
4. To match-fix the fixture edit the score. Goals scored by both teams must be set at 0 or above to make the match-fixing work.
5. Press save button to apply the changes

![](https://i.imgur.com/ckSzdQ8.png)


# Match-Fixing

This is **available only in career mode**.

Work only for Quick Simmed games!

1. Click on `Match-Fixing` Tab
2. You can define the team as:
- **Ref's Favourite** - Will win all quick simmed games
- **Ref's Disliked** - Will lose all quick simmed games

3. Change the `priority` if you have multiple liked/disliked teams. If they clash, the one with higher priority will win/lose.
4. New value will be automatically saved. You don't need to confirm it anywhere.

![](https://i.imgur.com/fg86LNj.png)
![](https://i.imgur.com/lz7Mp3w.png)

# Saving changes

After you edit team you need to save to let the game know that you edited something
This can be done by clicking on `Team` -> `Save` in top left corner of the team editor window

![](https://i.imgur.com/ZqwlvsO.png)

- Save your career to make the changes permanently.
