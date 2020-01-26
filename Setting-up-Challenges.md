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


