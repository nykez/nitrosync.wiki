## Some Developer Hooks that are called in NitroSync

***

```lua
function NitroSync.PlayerReady -- hook called when player is ready for data. (fully valid)
```

```lua
function NitroSync.Challenges.FullyLoaded -- hook called when challenges have cycled through the full loading process
```

```lua
function DatabaseConnected -- hook called when database has been connected
```

```lua
function DatabaseConnectionFailed(reason) -- hook called when database failed to connect -> string errorReason
```

```lua
function NitroSync.PlayerStartedBoosting(player pPlayer, number (unix) TimeBoosted [this is discord timestamp) -- hook called when player started boosting server
```

```lua
function NitroSync.PlayerStoppedBoosting(player pPlayer) -- hook called when player has logged in and we noticed he has stopped boosting the discord
```
