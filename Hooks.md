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