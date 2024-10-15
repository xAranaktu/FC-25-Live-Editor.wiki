# Table of Contents
- [Getting Started](#getting-started)
- [Disclaimer](#disclaimer)
- [Safety Measures](#safety-measures)
- [Running the game without EAAC](#running-the-game-without-eaac)
- [Launching FC 25 Live Editor with FIFA Mod Manager Mods](#launching-FC-25-live-editor-with-fifa-mod-manager-mods)

# Getting Started
This is a brief walk-through tutorial that illustrates how to run and use FC 25 Live Editor. 

1. Create new folder on your dekstop and name it `FC 25 Live Editor`

![](https://i.imgur.com/tXxCeEl.png)

2. Add this created folder to exclusions in your antivirus. Google how to do it with the antivirus you use. 
For example to do it for Windows Defender (that everyone has enabled by default) go to `Windows Security` -> `Virus & threat protection` -> `Manage Settings` -> `Exclusions` -> `Add or remove exclusions`- > `Add an Exclusion` -> `Folder` -> Head to Desktop and Select `FC 25 Live Editor`

![](https://i.imgur.com/T9gOaJ4.png)

3. Download latest version of the live editor into the `FC 25 Live Editor` folder from [Patreon page](https://www.patreon.com/collection/779838?view=expanded). This is the only place where I upload live editor. Don't download it from any other sites.

![](https://i.imgur.com/GzyRCjV.png)

4. Extract the archive. Right click on `FC 25 LE v25.X.X.zip` -> 7zip (or any other alternative software) -> `Extract To "\FC 25 LE v25.X.X"`

__IF YOU RUN IT WITHOUT UNZIPPING IT WILL NOT WORK__


![](https://i.imgur.com/oBKm77Z.png)

5. Run `Launcher` 

![](https://i.imgur.com/w74qhJs.png)

6. Press `Run Game` Button to start the game

![](https://i.imgur.com/meZVYje.png)

7. Live Editor status should change to `Injecting`, after a moment EA App should start `preparing the game` which should start `Fake EA Anticheat Lanucher`, which will finally run the EA FC 25...

![](https://i.imgur.com/piFelhZ.png)

8. If you see the extra overlay when you have reached the main menu then congratulations, you managed to run the game with FC 25 Live Editor.

![](https://i.imgur.com/taANWIe.jpeg)

# Disclaimer

The game is protected by EA Anticheat. Using the tool may flag your account and EA may ban it later on.
You may wonder, `How many people already got banned for live editor?`.
Well, since they added the anticheat seems like no one got banned, but it may change at anytime. I can't guarantee anything.
You are using the tool at your own risk.

# Safety Measures

- Turn off game updates, so if EA will update the game you still will be able to use the tool.

# Running the game without EAAC

Live Editor is using fake `EAAntiCheat.GameServiceLauncher.exe` to run the game without starting the real anticheat. The fake `EAAntiCheat.GameServiceLauncher.exe` will be automatically copied to your game installation dir by the live editor launcher. When you will close Live Editor launcher then it will automatically restore original `EAAntiCheat.GameServiceLauncher.exe`.

# Launching FC 25 Live Editor with FIFA Mod Manager Mods

Yes, you can use Live Editor with the [FIFA Mod Manager](https://www.fifaeditortool.com/) Mods.

First of all run the game at least once without live editor, but with your mods applied. Do this to make sure that your mods are working fine and are not causing any crashes or other troubles. 
If you are sure that the mods you are using are fine you can try to run the game with live editor and mods.

1. Clear Advanced Launch Option in EA App/Steam

![](https://i.imgur.com/LuOzgcs.png)

2. Run Live Editor Launcher, go to settings and in "Advanced Launch Options" put this: `-dataPath FIFAModData`

![](https://i.imgur.com/YekYZ6m.png)

3. Run the game
4. If you see in Fake EAAC Lanucher that the game starts with `-dataPath FIFAModData` argument then your mods are applied correctly.

![](https://i.imgur.com/miGbSAp.png)

Makre sure there is **only one** `-dataPath FIFAModData`, if the same argument is duplicated then the mods won't work

![](https://i.imgur.com/fRBNKLK.png)
