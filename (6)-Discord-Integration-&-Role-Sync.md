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

* First of all, you need to download the [JDA Library Loader (ignore the ssl warning message)](http://host.areaz12server.net.br:8081/job/UltimateChat/) from our jenkins and put on plugins/mods folder (same location as uchat plugin jar).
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

### Discord Role Syncronization
To sync your in game groups with discord roles, edit the file `discord-sync.yml`. This config is auto explained and easy to setup.

___
**First pass:** Inside your server, the player need to use the command `\discord-sync gen` to generate a code to connect with your discord server (check the permissions page).  
**Second pass:** On Discord, the user need to send a private message to your BOT with the message `;;connect <code>` (customizable);  
___

Some other actions:
* After discord integration configuration (bot token) you is ready to use the synchronization. 
* The option `guild-id` is your discord server ID. Just click with right click on your discord server name and on the dropdown window, is the last information `Copy ID`.
* The option `group-ids` is where you will put the `ingame-groupname: [DISCORD-ROLE-IDS]` (Array and only numbers). To get the role id, make that role MENTIONABLE on role configuration, then go to any channel and send the message `\@Rolename` and the ID will be returned.
* Add only the giveable roles because on player change the in-game group, all other roles listed there will be removed to get the new one.
* **IMPORTANT:** The bot need to have a Role with the following permissions: **MANAGE NICKNAME** and **MANAGE ROLES**, and the role assigned to your BOT need to be on the top of other Roles you want to give to your players, or in the top of hierarchy.

**Config example (its yaml, but its the same configs for Sponge):**
```yml
# Uchat Discord Syncronization file
# Author: FabioZumbi12
# We recommend you to use NotePad++ to edit this file and avoid TAB errors!
# ------------------------------------------------------------------------
#     In this file you can configure the discord roles synchronization    
#              between online players and your Discord groups             
# ------------------------------------------------------------------------

# IMPORTANT NOTE: The BOT need to have a role assigned with MANAGE ROLES and MANAGE NICKNAMES
# granted, and this role need to be UNDER other roles you want to give to your Discord members!
# Check our WIKI to see how to setup Synchronization: https://bit.ly/2F3UoRf

# Enable Discord Sync?
# You need to setup the BOT TOKEN on config.yml and enable Discord first
enable-sync: true

# The guild ID
guild-id: '287019824129900544'

# Interval in minutes to send role updates to Discord
update-interval: 1
name:
  # Change the discord nickname to IN-GAME name?
  to-discord: false
  # Should send the nickname instead real player name?
  use-display-name: true

# To get a role ID, mention the role with a \ before it in a Discord channel (e.g. \@rolename)
# The role need to be MENTIONABLE to allow you to get the id
group-ids:
  membro: 
  - 554142405922783244
  visitante: 
  - 554142191551774740
  group-example: 
  - 1234567890123
  veterano: 
  - 426208612898045954

# All stored players and pendent codes! Try to do not edit this manually!
sync-database:
  # Connected players will be here!
  sync-players:
    FabioZumbi12: '112312881038589952'
discord-cmds:
  # Private BOT command to manage user connections
  admin: ';;admin'
  # Private BOT command to admin commands
  help: ';;help'
  # Private BOT command to allow users to use the code for Discord in-game connection
  connect: ';;connect'
  # Roles allowed to use the admin commands
  admin-roles:
  - 554142405922783244

# Use permissions or just set the rank if the player is on group set on config?
require-perms: false
```

***

Additionally, you can set other channel to receive messages about player join/leave and server start/stop. Just set the channel id on uchat `config` file.  

Theres other options like enable send server commands using a discord channel, format for discord > minecraft and hover message, and the permission `uchat.discord.mention` to allow mentions on discord form minecraft.  

On Uchat configuration you can set a list of whitelist and blacklist commands too.
Change the join/leave and start/stop messages on language file.

If using server-commands option, you can set a channel to listen only for server and player commands. If you set a Discord channel to do this, you dont need to use the server-command `alias` to send commands. The server-command `alias` is only needed if you is using a uchat channels to send commands.