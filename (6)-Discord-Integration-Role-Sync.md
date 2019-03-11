Use UltimateChat together with your server discord.  

## Discord Features

* Send/receive messages between discord and uchat channels using own channel configuration and formats.
* Assign channels to listen to join/leave and server start/stop.
* Allow specific channels to receive server commands from discord. The default is `!cmd {server command}` like `!cmd say Hi!`.
* Update the `playing` status of bot with the amount of online players (customizable on lang file).  
![](https://image.prntscr.com/image/WDaKQhiASHK_uCI6Mfcy0w.jpeg)
* Syncronize your in-game player with server's Dsicord roles.

Enabling discord you will have a simple channels to send/listen messages from discord > minecraft (and inverse) with a few configurations.  

***

### To start using uchat with you discord channels follow this steps (may vary between Sponge and Bukkit)  

* First of all, you need to download the [JDA Library Loader (ignore the ssl warning message)](https://host.areaz12server.net.br:8080/job/UltimateChat/) from our jenkins and put on plugins/mods folder (same location as uchat plugin jar).
* Follow this instructions to create a bot to use with uChat: https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token
* After that, go to UltimateChat configuration and put the provided token on `discord > token` and set `use` to **true**.
* Just reload and if the token is correct you will see the message with **[JDA] Successful Login** on your console.


***

### Now you need to enable the channels you want to use together with discord:  
* Go to channels folder and open a channel file.
* On `discord` option change the `mode` to `SEND, LISTEN or BOTH` (self explanatory).
* Now go to your `discord > options > Appearance` and near the footer, enable the `Developer Mode`.
* Now go to the discord text channel you want to link with a uchat channel and right-click in the channel name and choose `Copy ID`.
* Paste this id on `channelID` of uchat channel file configuration.
* Reload uchat and start to use this channel to send;receiver messages from/to discord.

***

Additionally, you can set other channel to receive messages about player join/leave and server start/stop. Just set the channel id on uchat `config` file.  

Theres other options like enable send server commands using a discord channel, format for discord > minecraft and hover message, and the permission `uchat.discord.mention` to allow mentions on discord form minecraft.  

On Uchat configuration you can set a list of whitelist and blacklist commands too.
Change the join/leave and start/stop messages on language file.

If using server-commands option, you can set a channel to listen only for server and player commands. If you set a Discord channel to do this, you dont need to use the server-command `alias` to send commands. The server-command `alias` is only needed if you is using a uchat channels to send commands.