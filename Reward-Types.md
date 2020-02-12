## This page is a collection of rewards, and the API functions to use them.

## Examples

Using DarkRP Cash
```lua
CHALLENGE.Rewards = NitroSync.Reward():AddDarkRPCash(5000)
```
***

Using DarkRP Cash & PermaWeapon
```lua
CHALLENGE.Rewards = NitroSync.Reward():AddDarkRPCash(5000):AddPermaWeapon("weapon_ak472")
```
***

Using DarkRP Cash & Perma Weapon & Pointshop Points
```lua
CHALLENGE.Rewards = NitroSync.Reward():AddDarkRPCash(5000):AddPermaWeapon("weapon_ak472"):AddPS1Credits(500)
```
***
Using BWhitelist and DarkRP Cash
```lua
CHALLENGE.Rewards = NitroSync.Reward():AddDarkRPCash(5000):BWhitelistJob(TEAM_CLONE_COMMANDER, "Clone Commander")
```
***
Using every Reward as of (1/25/2020)
```lua
CHALLENGE.Rewards = NitroSync.Reward()
:AddDarkRPCash(5000)
:BWhitelistJob(TEAM_CLONE_COMMANDER, "Clone Commander")
:ServerguardRank("superadmin")
:xAdminRank("owner")
:SetUsergroup("vip-donor")
:AddBrickCredits(500)
:AddPS1Credits(1750)
:AddNutscriptCash(175)
:CustomLua(function(pPlayer)
	pPlayer:nitroNotify("You will die soon :( ")
	pPlayer:Kill()
end, "Death is a magical thing")
```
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
***
**SantosRP Item**
```lua
NitroSyncReward:AddSantosItem(string strItem, int intAmount)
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
