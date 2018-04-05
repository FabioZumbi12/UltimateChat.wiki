The permissions for "Global", "Local" and "Tell" channels are given by default;

Anyways, you can negate the permission uchat.player to remove all default permissions (for Bukkit).
Theres a permission uchat.admin to give access to reload and admin chat /ad (similar to mcmmo /a chat) and to all other commands and bypass some protections and ignore permissions.

_{} = Needed_
_[] = Optional_

## Channel Commands

> **/ch {channel} or /{channel}**  
> To focus on channel.  

> **/{channel} {message}**  
> To send a message to specific channel without focus.  

## Channel Permissions
With the read permission the player can join and listen to messages on channel, but cant send messages.  
To send messages the player need to have read and write permissions.​  

`To read channel messages: uchat.channel.<channelname>.read`  
`To send messages on this channel: uchat.channel.<channelname>.write`

## Other Commands
> **/tell {player} [message]** - _uchat.cmd.tell_  
> To lock private messages with a player or send a message direct to player.

> **/r {message}** - _uchat.cmd.tell_  
> To respond the last private message received.

> **/umsg {player} {message}** - _uchat.cmd.umsg_  
> To send a message directo player without formats. Goot to use with other plugins to send clean system messages to players.

> **/ubroad {message} [hover:{message}] [click:{cmd}] [suggest:{msg or cmd}]** - uchat.cmd.broadcast
> Send broadcast messages with optional hover message, click and suggest actions. You can change or add more aliases like /all <message> on config file. On click:<cmd> and suggest:<msg or cmd> you can use {clicked} to put the player name who clicked on command.

> **/chat clear** - _uchat.cmd.clear_  
> To clear own chat messages (not for all players);

> **/chat clear-all** - _uchat.cmd.clear-all_  
> To clear all players chat messages;

> **/chat spy** - _uchat.cmd.spy_  
> To enable/Disable spy chat. This will spy the non global chats and all private messages.

> **/chat mute {player} [channel]** - _uchat.cmd.mute_  
> To mute/unmute a player in all channels, or in a specific channel.

> **/chat ignore {channel/player}** - _uchat.cmd.ignore.player_ or _uchat.cmd.ignore.channel_  
> To ignore a channel or player and dont receive the channel/player messages.

> **/chat msgtoggle [player]** - _uchat.cmd.msgtoggle_  
> Enable/Disable private messages. Players with `uchat.msgtoggle.others` can change this for other players.  
> Players with `uchat.msgtoggle.exempt` can still sending private message if player has disabled.

> **/chat chconfig {channel} {key} {value}** - _uchat.cmd.chconfig_  
> Edit a channel config. Use TAB to see available keys to edit.

> **/chat newchannel {channel-name} {alias} {color}** - _uchat.cmd.newchannel_  
> Creates a new Channel.

> **/chat delchannel {channel-name}** - _uchat.cmd.delchannel_  
> Deletes a Channel.

> **/chat reload** - _uchat.cmd.reload_, uchat.admin_, OP or from console  
> Reload the config and language files.