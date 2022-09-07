**Skleep** is a [Skript](https://github.com/SkriptLang/Skript) addon that allows you to control more with sleeping in Minecraft.

## Getting Started

We'll start reading our syntax. If you don't know how to read Skript Syntax. We highly suggest you read this tutorial. - [https://skripthub.net/tutorials/21](https://skripthub.net/tutorials/21)
<br/><br/>
`(force|make) [the] %player% [to] sleep at [the] %location%`<br/><br/>
What this syntax does is force the player to sleep at a set location. You can use a certain location using the location function or you can also set a variable to the wanted location. You are also able to sleep in something other than a bed, to give off a different scenario. Such as being homeless, etc.

The `PlayerBedEnterEvent` and `PlayerBedLeaveEvent` is a good way to detect if a player or entity has entered or left a bed. You can easily change the behavior of beds this way such as making a player wait longer before it eventually skips to day, canceling the `PlayerBedEnterEvent` entirely, etc.

`%location% (is|does) [the] bed work[s]`<br/>
This condition checks if the bed will allow the player to sleep or will explode.

## Writing Code

We can start off by forcing a player to sleep at a location once they trigger the `PlayerJoinEvent`.<b/><b/>
```
on join: # This will run once a player joins the server.
    force the player to sleep at {var} # This will force the player to sleep at the set variable location, which in this case is a bed.
```

## Advanced Syntax

`set [the] time to sleep to %timespan%`<br/>
Sets the time a player has to sleep before the player can skip the night

## Troubleshooting
Coming Soon

## Support/FAQ
Coming Soon