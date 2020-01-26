## This page is a collection of rewards, and the API functions to use them.

## Examples

***

## Functions

***

**DarkRP Cash**
```lua
NitroSyncReward:AddDarkRPCash(intAmount)
```
***
**Add PermaWeapon**
```lua
NitroSyncReward:AddPermaWeapon(strWeapon -- weapon class)
```
***
**Serverguard Rank**
```lua
NitroSyncReward:ServerguardRank(string strRankUnique)
```
***
**xAdmin Rank**
```lua
NitroSyncReward:xAdminRank(strRankUnique)
```
***
**Basic Usergroup** (does not save unless you have a mod that detects it and saves)
```lua
NitroSyncReward:SetUsergroup(strUsergroup)
```
***
**BWhitelist**
```lua
NitroSyncReward:BWhitelistJob(intTeamIndex, strTeamName -- for menu display)
Example: 
NitroSyncReward:BWhitelistJob(TEAM_MAYOR, "Mayor")
```
***
**Bricks Credit Store**
```lua
NitroSyncReward:AddBrickCredits(intAmount)
```
***
**Pointshop1 Credits**
```lua
NitroSyncReward:AddPS1Credits(intAmount)
```
***
**Pointshop2 Credits**
```lua
NitroSyncReward:AddPS2Credits(intAmount)
```
***
**Pointshop 2 Premium Credits**
```lua
NitroSyncReward:AddPS2CreditsPremium(intAmount)
```
***
**Nutscript Currency** (If you modified nut-script then this will not work.)
```lua
NitroSyncReward:AddNutscriptCash(intAmount)
```
***
**Custom Lua Run**
```lua
NitroSyncReward:CustomLua(fnc, strInfo)

Example: NitroSyncReward:CustomLua(function(pPlayer) pPlayer:Kick("Suprise! It's your reward"), "You get kicked!")
```
***
**Add Simple Weapon**
```lua
NitroSyncReward:AddWeapon(strWeapon -- weapon class)
```
***

More to be added on request!
