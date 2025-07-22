# FC LIVE EDITOR LUA v2 DOCUMENTATION

FC Live Editor is using [Lua 5.4.6](http://www.lua.org/manual/5.4/) as main scripting language.

You can execute lua code by opening Features -> Lua Engine -> execute.

![](https://i.imgur.com/xfTg1fJ.png)
![](https://i.imgur.com/3NuuQwf.png)

## What's new in v2?

The biggest improvements since previous version of my LUA API are:

- OOP
- Improved database operations performance
- [Events](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Events)
- [HTTP Requests](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-HTTP-Requests)

## Global Variables

* [LE_VERSION](#LE_VERSION)

## Global Objects
* [LOGGER](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-LOGGER)
* [MEMORY](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-MEMORY)

## Other

* [Transfer Ban Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Transfer-Ban-Manager)
* [Aardbark Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Aardvark-Manager)
* [Gameplay Attribulator](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Gameplay-Attribulator)
* [Game Localization Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Game-Localization-Manager)
* [Player Development Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Player-Development-Manager)

## LE_VERSION

A global variable (not a function) that holds a string containing the running Live Editor version.