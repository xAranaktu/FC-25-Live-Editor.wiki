This is simply "Disable transfer window" feature that was very often requested on steroids. :)

![](https://i.imgur.com/lvUA8BT.png)

Most important things you need to know:
- Works only in career mode.
- Works only when you are playing with the Live Editor.
- Banned team won't be able to buy/loan-in players, but will be able to sell and do loans out.


# How to ban team

- Open Team Editor as mentioned in [Editing Team](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Editing-Team#open-team-editor)

- From menu bar click on `Team` -> `Transfer Ban`.

![](https://i.imgur.com/xfHpkz1.png)

- Change `Team Is Transfer Banned` to `Yes`
- Change the transfer ban end date if you want. By default the ban should last 1 year


![](https://i.imgur.com/lvUA8BT.png)


- Click "Save" button

If you want to ban all teams in given league then also change `Ban All Teams In League` to `Yes`

# How to unban team

- Open Team Editor as mentioned in [Editing Team](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Editing-Team#open-team-editor)

- From menu bar click on `Team` -> `Transfer Ban`.

![](https://i.imgur.com/xfHpkz1.png)

- Change `Team Is Transfer Banned` to `No`
- Change the transfer ban end date if you want. By default the ban should last 1 year


![](https://i.imgur.com/lvUA8BT.png)


- Click "Save" button

If you want to unban all teams in given league then also change `Ban All Teams In League` to `No`

If you want to ban all the teams in the game then use [this lua script](https://raw.githubusercontent.com/xAranaktu/FC-25-Live-Editor/refs/heads/main/lua/scripts/transfer_ban_all_teams.lua)

# LUA Functions

You can use [Transfer Ban Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Transfer-Ban-Manager) to manage transfer bans via LUA

# FAQ

* __How can I ban the team forever?__
    - Ban the team until year 2100 or something like that.

* __Where the info about transfer bans is stored?__
    - The file is called `transfer_bans.json` and it's stored in `C:\FC 25 Live Editor\extensions\careers\<YOUR_SAVE_UID>`
