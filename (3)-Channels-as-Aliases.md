You can use channels to fire come commands as aliases. This will make easy to use with some plugin where the player need to repeat the commands.  

Go to plugins folder, channels/ and on a channel-name.yml, edit the options on channelAlias and set enable to true.  
​
* On **sendAs** you set if the command alias will be sent using **player** name or **console**;​
* On **cmd** you set the command alias to use in this channel;​
* After change this use /chat reload.​

Now, when a player enter in this channel using /ch {channel-name} the message will be send as command until the player is on that channel.  

Example:
```
channelAlias:
  enable: true
  sendAs: player
  cmd: lotery
```
If the player is in this channel and send a message like **20** the output will be **/lotery 20**.