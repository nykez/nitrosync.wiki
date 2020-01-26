## This page is designed to teach you how to setup and use challenges. This has been made as simple as possible for your convenience. If you're having trouble or getting stuck: **please make a ticket, but read all the guides first. **

By default a couple of challenges are included inside `challenge/challenges/default.lua`

These are very basic challenges using DarkRP money & hl2 weapons. Although these are ready to use and go, you want to create nice challenges to give rewards & incentives for your players. **So let's get started.**

This is the very basic structure of a challenge table

```lua
local CHALLENGE = {}
CHALLENGE.Unique = "special_booster" -- if you change this value, players may lose their programs! This is the key-saver for the database.
CHALLENGE.Name = "Regular Booster"
CHALLENGE.Description = "Boost the server for a continuous 7 days."
CHALLENGE.TimeRequired = 86400*7 -- 14 days in 
CHALLENGE.Icon = "6j9KpBa" -- imgur id or IMaterial
CHALLENGE.Rewards = NitroSync.Reward():AddPermaWeapon("weapon_ak472")
NitroSync.Challenges.AddChallenge(CHALLENGE)
```
Most of this is self-exploratory but I will go through it all for you :)
***

`CHALLENGE.Unique` - this is the unique ID given to the challenge. This is saved into the database, and used as a way to identify the challenge. If you change this ID after players have claim it nothing bad will happen, **but they will lose their progress or rewards! **

***

`CHALLENGE.Name` - this is the name that is shown in various parts of the UI and UX. Give it a nice meaningful name!

***

`CHALLENGE.Description` - this is the description shown in the menu. _It's a good idea to explain how to earn this reward and the time need.
***

`CHALLENGE.TimeRequired` - this is the unix timestamp (seconds) needed to claim the reward. I`t's much easier to do this in days (86400) is one day so 86400*7 = 7 days (quick maths)`. You can change this to whatever timestamp you want, but I recommend keeping it in days per days for easily use.

```lua
86400*7 = 7 days
86400*14 = 14 days
86400*16 = 16 days
86400*21 = 21 days

You get the gist I hope by now.
```
***

`CHALLENGE.Icon` - this is the icon shown in the menu. This can be a [ImgurIDs](https://github.com/nykez/nitrosync/wiki/Using-Imgur) or IMaterials. I will show you a example of both.

