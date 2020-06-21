This mod only tested on tModloader Windows x86, but DiscordRPC said it can work for 64bit and Unix.  
## Rich Presence disappeared for 5s when changing biome or fighting boss
It is the limitation of [DiscordRPC](https://github.com/Lachee/discord-rpc-csharp), When new status need different Discord App, it needs at least 5 seconds to destroy and reinitialize new connection to new Discord App.

## DiscordRP isn't working
Known causes for this:
* Using BetterDiscord
* Discord has Admin privileges
* You currently hide game activity in Discord
* Having other application use Discord Rich Presence
* Installing Discord from Ubuntu Snap
* No internet connection