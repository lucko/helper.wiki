A `BungeeCord` is a interface which allow inreract you with BungeeCord proxy wrapped into helper's [Promises](https://github.com/lucko/helper/wiki/helper:-Promise)

* This is really easy to use, just load BungeeCord service instance using helper's `Services`
```java
BungeeCord bungeeCord = Services.load(BungeeCord.class);
```
Then you able to use one of default BungeeCord features described [here](https://www.spigotmc.org/wiki/bukkit-bungee-plugin-messaging-channel/)

**Some usage examples**

Connect player to other server
```java
Player player = //
bungeeCord.connect(player, "your-server-name-here");
```

Create command, which show all players count using helper [Commands](https://github.com/lucko/helper/wiki/helper:-Commands) future
```java
Commands.create()
    .assertPlayer()
    .assertPermission("some.example.command.permission")
    .handler(context -> {
        bungeeCord.plauerCount(BungeeCord.ONLINE_SERVERS)
            .thenAccept(online -> context.reply("Online: " + online);
    })
```

Or online at specified server
```java
Commands.create()
    .assertPlayer()
    .assertUsage("<server>")
    .assertPermission("some.example.command.permission")
    .handler(context -> {
        String serverName = context.arg(0).parseOrFail(String.class);
        bungeeCord.plauerCount(serverName)
            .thenAccept(online -> context.reply("Online at server " + serverName ": " + online);
    })
```

This is just a part of the possibilities that BungeeCord servie provides you. 




