# UltimateChat API

The API is available for all plataforms. With API you can listen to pre messages and post/formatted messages before send to player, and modify the message, add/remove player to receiver a message, send messages direct to channels, add placeholders, etc.

### MAVEN Repository:

Example to use with **pom.xml**:
```
<repositories>  
  <repository>  
    <id>ultimatechat-repo</id>  
    <url>https://raw.github.com/FabioZumbi12/UltimateChat/mvn-repo/</url>  
  </repository>  
</repositories>  

<dependencies>  
  <dependency>  
    <groupId>br.net.fabiozumbi12.UltimateChat</groupId>  
    <artifactId>UltimateChat-[Check below for dependency names]</artifactId>  
    <version>[Plugin Version]</version>  
    <scope>provided</scope>  
  </dependency>   
</dependencies>  
```

Example to use with **gradle**:

```
repositories {
    maven { url = "https://raw.github.com/FabioZumbi12/UltimateChat/mvn-repo/" }
}

dependencies {
    compile 'br.net.fabiozumbi12.UltimateChat:UltimateChat-[Check below for dependency names]:[Plugin Version]'
}
```

**Check the dependency names and APIs: [Click Here](https://github.com/FabioZumbi12/UltimateChat/tree/mvn-repo/br/net/fabiozumbi12/UltimateChat)**

## Listening Events
The chat events are:  
**SendChannelMessageEvent** - To listen to chat before formats. In this event you can add/remove custom tags for tags replecement, listen to receivers and the message, and get the default builder.  
Example for add a replecement:
```
public void uchatListener(SendChannelMessageEvent event){
   event.addTag("{pvpmaster}","&cPvP&f-&4MASTER&r")
}
```

**PostFormatChatMessageEvent** - To listen to formatted messages, and for the message will be sent for each player on the channel. This event listen for tell and console messages too.  

## API Methods
You can get some information about channels and UChat using this instance API classes.

**UChat.get().getAPI()** - Main api class to get player channels, loaded channels or register new channels.  
Usage Examples:  
```
UCChannel channel = UChat.get().getAPI().getPlayerChannel(player);
UCChannel channel = UChat.get().getAPI().getChannel(chName);
Collection<UCChannel> channels = UChat.get().getAPI().getChannels();
```

**UCChannel** - To change some aspects of channel or send messages to members of this channel.  
Usage Example:  
```
UCChannel channel = UChat.get().getAPI().getPlayerChannel(sender);
if (channel != null){
   channel.sendMessage(sender, message, true);
   channel
}
```

Note: Try to do not use other methods from **Uchat.get()** because this can change or be removed and break your plugin.