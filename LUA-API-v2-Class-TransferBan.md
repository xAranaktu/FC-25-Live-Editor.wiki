# TransferBan

Transfer Ban class used in [Transfer Ban Manager](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-Transfer-Ban-Manager.md)

## Fields

| Type | Name | Description |
| -----| ---- | ----------- |
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | id | Player or Team ID (depends on member_type) |
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | date_end | Transfer ban end date in YYYYMMDD format|
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | member_type | `0` if `Team`, `1` if `Player`. Check [Enum](#Enum)  |

## Methods

This class doesn't have any methods.

## Enum

```
local ENUM_TRANSFER_BAN_TEAM = 0;
local ENUM_TRANSFER_BAN_PLAYER = 1;
```