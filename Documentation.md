### Some developer documentation and API functions for NitroSync.


***


## Meta Functions 

```lua
PLAYER:IsBoostingDiscord() return [bool]
```

```lua 
PLAYER:GetDiscordID() return [string] player's discord ID (not the username)
```

```lua 
PLAYER:DiscordID() return [string] player's discord ID (not the username)
```

```lua 
NitroSync.Meta.GetDiscordData(pPlayer) return [table] player's discord data
{memberID [string], premiumSince [unix time], avatarHash [string] joinedAt [unix time] (discord server join)}
```

```lua
NitroSync.Meta.GetBoostingTimeStamp(pPlayer) return [unix time] date when player boosted server
```

```lua
NitroSync.Meta.GetDiscordAvatar(pPlayer) return [string] hash of player's discord avatar
```

```lua
NitroSync.Meta.GetDiscordID(pPlayer) return [string] player's discord member id
```

```lua
NitroSync.Meta.GetDiscordAvatarUrl(pPlayer, [optional] size=128) return's URL of player's current discord avatar (.png)
```

```lua 
NitroSync.Meta.IsNitroAdmin(pPlayer) return [bool] if player's usergroup is in the NitroSync admin config
```

## Config

***

`NitroSync.Config.Main.GetCurrencySymbol() return [string] currency symbol (default: "$")`

## Notify

***

`PLAYER:nitroNotify([string] message, [number] length (optional)`

`NitroSync.Notify.MessageAll([string] message, [number] length (optional) sends a message to all players [serverside only]`

## Utility

***

`NitroSync.Util.IncludeShared([string] filePath)`

`NitroSync.Util.IncludeClient([string] filePath)`

`NitroSync.Util.IncludeServer([string] filePath)`

## Utility UI/UX

***

NitroSync.UI.Colors {DARK, DARK_2, DARK_LIGHT, DARK_LIGHT_2, GREY, PURPLE}

NitroSync.UI.GlowMaterial [IMaterial]

NitroSync.UI.GlowMaterial2 [IMaterial]

NitroSync.UI.Gradient [IMaterial]

NitroSync.UI.GradientR [IMaterial]

NitroSync.UI.RandomFlatColor() returns a random flat [color] object

NitroSync.UI.SkinScrollBar([panel] scrollbar) skins the scrollbar to NitroSync color schema

## User Interface API

***

`NitroSync.UI.GetTabs() returns all the tabs setup (Profile, Rewards, Admin...)`

`NitroSync.UI.GetTab([string] table) returns the tab table`

`NitroSync.UI.AddTab([string] name, [string] desc, [number] orderBy, [color] color, [IMaterial] material, [function] callback(mainPanel)`

## Imgur Lib

***

`ImgLib.DownloadImage([string] imgurID, [string] name (optional), fncCallback(panel)`

## NitroSync Permanent Weapons API

***

`NitroSync.PermaWeapons.Database.SavePlayer(pPlayer) saves the player's current PermaWeapon datatable to database`

`NitroSync.PermaWeapons.Database.LoadPlayer(pPlayer) clears player's datatable and memory and loads from database.`

`NitroSync.PermaWeapons.Player.AddPermaWeapon(pPlayer, [string] weapon class (must be valid), [number] time (optional: when to remove the weapon from the datatable)`

`NitroSync.PermaWeapons.Player.RemoveWeapon(pPlayer, [string] weapon class, [bool] savenow=true (optional)) removes a weapon from the datatable and saves it if savenow was passed as false`

`NitroSync.PermaWeapons.Player.GiveAllWeapons(pPlayer) gives the player all their weapons in their datatable`