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

```lua
NitroSync.Config.Main.GetCurrencySymbol() return [string] currency symbol (default: "$")
```

## Notify

***

```lua 
PLAYER:nitroNotify([string] message, [number] length (optional)
```

```lua 
NitroSync.Notify.MessageAll([string] message, [number] length (optional) sends a message to all players [serverside only]
```

## Utility

***

```lua 
NitroSync.Util.IncludeShared([string] filePath)
```

```lua 
NitroSync.Util.IncludeClient([string] filePath)
```

```lua 
NitroSync.Util.IncludeServer([string] filePath)
```

## Utility UI/UX

***

```lua 
NitroSync.UI.Colors {DARK, DARK_2, DARK_LIGHT, DARK_LIGHT_2, GREY, PURPLE}
```

```lua 
NitroSync.UI.GlowMaterial [IMaterial]
```

```lua 
NitroSync.UI.GlowMaterial2 [IMaterial]
```

```lua 
NitroSync.UI.Gradient [IMaterial]
```

```lua 
NitroSync.UI.GradientR [IMaterial]
```

```lua 
NitroSync.UI.RandomFlatColor() returns a random flat [color] object
```

```lua 
NitroSync.UI.SkinScrollBar([panel] scrollbar) skins the scrollbar to NitroSync color schema
```

## User Interface API

***

```lua 
NitroSync.UI.GetTabs() returns all the tabs setup (Profile, Rewards, Admin...)
```

```lua 
NitroSync.UI.GetTab([string] table) returns the tab table
```

```lua 
NitroSync.UI.AddTab([string] name, [string] desc, [number] orderBy, [color] color, [IMaterial] material, [function] callback(mainPanel)
```

## Imgur Lib

***

```lua 
ImgLib.DownloadImage([string] imgurID, [string] name (optional), fncCallback(panel)
```

## NitroSync Permanent Weapons API

***

```lua 
NitroSync.PermaWeapons.Database.SavePlayer(pPlayer) saves the player's current PermaWeapon datatable to database
```

```lua 
NitroSync.PermaWeapons.Database.LoadPlayer(pPlayer) clears player's datatable and memory and loads from database.
```
```lua 
NitroSync.PermaWeapons.Player.AddPermaWeapon(pPlayer, [string] weapon class (must be valid), [number] time (optional: when to remove the weapon from the datatable)
```

```lua 
NitroSync.PermaWeapons.Player.RemoveWeapon(pPlayer, [string] weapon class, [bool] savenow=true (optional)) removes a weapon from the datatable and saves it if savenow was passed as false
```


```lua 
NitroSync.PermaWeapons.Player.GiveAllWeapons(pPlayer) --gives the player all their weapons in their datatable
```

## Challenges API

***
```lua
NitroSync.Challenges.AddChallenge(tblChallenge)
```

```lua
NitroSync.Challenges.GetChallenge(string uniqueID) --return challenge table or false
```
```lua
NitroSync.Challenges.GetChallengeMeta(string uniqueID) --return challenge's meta table (rewards) or {}
```

```lua
NitroSync.Challenges.GetAllChallenges() --returns table of all challenges
```

```lua
NitroSync.Challenges.GetAllDailyChallenges() --returns all daily challenges
```

```lua
NitroSync.Challenges.GetAllChallengesCategory() --returns challenges sorted by their category (deprecated)
```

```lua
 NitroSync.Challenges.LoadAllChanges() --loads all challenges into memory (replacing any that exist beforehand)
```

```lua
NitroSync.Challenges.isLoaded -- true/false if challenges have been through the full initial loading process.
```

## Challenges Player API

***

```lua
NitroSync.Challenges.Meta.GetCompletedChallenges(pPlayer) -- returns table of completed challenges or {}
```

```lua
NitroSync.Challenges.Meta.GetRecentCompletedChallenges(pPlayer, intSize) -- intSize: index count. Amount of indexes to fetch off the top

returns a table of the newest **INTSIZE** completed challenges
```

```lua
NitroSync.Challenges.Database.LoadPlayer(pPlayer, bNoNetwork) -- dumps player's challenge save table and fetches from database.
-- can pass false as second argument to not network these changes
```

```lua
NitroSync.Challenges.Database.SavePlayer(pPlayer) -- saves the current savetable into the database (json-text)
```
