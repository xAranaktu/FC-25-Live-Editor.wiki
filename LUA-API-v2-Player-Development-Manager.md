# Player Development Manager

Lua Functions for [Player Development](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Player-Development)

## Fields

This class doesn't have any fields.

## Methods

* [Load](#Load)
* [Save](#Save)
* [AddPlayer](#AddPlayer)
* [RemovePlayer](#RemovePlayer)

## Load

*Load From C:\FC 25 Live Editor\extensions\careers\SAVE_ID\players_development.json*

> *Declaration*

```
void PlayerDevelopmentManager:Load()
```

> *Parameters*

Doesn't take any parameters


> *Returns*

Doesn't return anything

> *Example*

```
LE.player_development_manager:Load()
```

## Save

*Save To C:\FC 25 Live Editor\extensions\careers\SAVE_ID\players_development.json*

> *Declaration*

```
void PlayerDevelopmentManager:Save()
```

> *Parameters*

Doesn't take any parameters


> *Returns*

Doesn't return anything

> *Example*

```
LE.player_development_manager:Save()
```

## AddPlayer

*Add custom development speed for player*

> *Declaration*

```
void PlayerDevelopmentManager:AddPlayer(unsigned int playerid, float xp_multiplier, int bonus_xp, bool no_decline)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned int](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | playerid | Player ID that should be boosted |
| [float](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | xp_multiplier | Multiplier for received experience |
| [int](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | bonus_xp | Bonus experience points received by player |
| [bool](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | no_decline | Set to True if you want to make player from losing experience |


> *Returns*

Doesn't return anything

> *Example*

```
-- Load First
LE.player_development_manager:Load()

-- Messi will never decline
LE.player_development_manager:AddPlayer(158023, 1.0, 0, true)

-- Make sure to Save
LE.player_development_manager:Save()
```
```
-- Load First
LE.player_development_manager:Load()

-- Boost Lamine Yamal growth speed to 3.0x
LE.player_development_manager:AddPlayer(277643, 3.0, 0, false)

-- Make sure to Save
LE.player_development_manager:Save()
```

## AddPlayer

*Add custom development speed for player*

> *Declaration*

```
void PlayerDevelopmentManager:AddPlayer(unsigned int playerid, float xp_multiplier, int bonus_xp, bool no_decline)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [unsigned int](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | playerid | Player ID that should be remomoved from custom player deveoplment |

> *Returns*

Doesn't return anything

> *Example*

```
-- Load First
LE.player_development_manager:Load()

-- Remove all changes for Messi and Yamal
LE.player_development_manager:RemovePlayer(158023)
LE.player_development_manager:RemovePlayer(277643)

-- Make sure to Save
LE.player_development_manager:Save()
```