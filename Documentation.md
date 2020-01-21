### Some developer documentation and API functions for NitroSync.


***


## Meta Functions 

`PLAYER:IsBoostingDiscord() return [bool]`

`PLAYER:GetDiscordID() return [string] player's discord ID (not the username)`

`PLAYER:DiscordID() return [string] player's discord ID (not the username)`

`NitroSync.Meta.GetDiscordData(pPlayer) return [table] player's discord data
{memberID [string], premiumSince [unix time], avatarHash [string] joinedAt [unix time] (discord server join)}`

`NitroSync.Meta.GetBoostingTimeStamp(pPlayer) return [unix time] date when player boosted server`

`NitroSync.Meta.GetDiscordAvatar(pPlayer) return [string] hash of player's discord avatar`

`NitroSync.Meta.GetDiscordID(pPlayer) return [string] player's discord member id`

`NitroSync.Meta.GetDiscordAvatarUrl(pPlayer, [optional] size=128) return's URL of player's current discord avatar (.png)`

`NitroSync.Meta.IsNitroAdmin(pPlayer) return [bool] if player's usergroup is in the NitroSync admin config`