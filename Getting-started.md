### 1.) First step

Grab a release via the release section on Github that corresponds to your OS, i.e; An exe for windows..

### 2.) VastleX Plugin Engine

Grab a VastleX engine plugin, by that I mean a plugin that verifies the `secret`, which we will explain later, thus, denying any connection
that does not have the same secret/not from a proxy. The plugin also provides basic API on transferring the player to another server, etc.

For example, if you are using PocketMine-MP, use the following [plugin](https://github.com/VastleLLC/VastleX-PM).

### 3.) Configuration
You can configure VastleX by opening the `config.toml` in your favorite text editor software, we recommend NotePad++

The default config looks like this:

```toml
[Listener] # Listener is the settings for the VastleX listener.
  Host = "0.0.0.0"
  Port = 19132

[Fallback] # Fallback is the server they get transferred to when they get kicked from the server they were in (If enabled is set to false they get kicked).
  Enabled = true
  Host = "127.0.0.1"
  Port = 19133

[Lobby] # Lobby is the first server they get sent to when they join, if it is disabled they will not have a server and will eventually timeout unless you transfer them via your plugin.
  Enabled = true
  Host = "127.0.0.1"
  Port = 19133

[Debug] # Debug contains features designed for debugging the proxy.
  Logging = false # If set to true debug messages will be sent to the console.
  Profiling = false # Enables a profiling http server on port 6060 (See https://golang.org/pkg/net/http/pprof/)

[Minecraft] # Minecraft contains settings related to the Minecraft aspect of the proxy.
  Auth = true
  MaxPlayers = 0
  Motd = "§l§cVastle§r§r§l§fX§r§r"
  ShowVersion = false

[Security] # Proxy contains settings related to the security of the proxy.
  Secret = "8a589b03bef5fad612ea271d909a6f911fbb8dd39547308ba9b2233ec216e00b" # Secret is the shared secret between the Proxy and the Server to ensure unauthorized connections are coming from the proxy. (If you get the config from github please change the default secret)
```

Let's break down some of them (you may look at the comments placed within it)

The `Fallback` handles the server to which the player gets to when their current server goes down, or something magically happens. You should leave the `Listener` option as default since it serves as an entrance for players, the default 19132 port. The `Lobby` should reflect the server you wish players to get sent to on the first join. The `Minecraft` covers options like Auth, which verifies their login before allowing them to enter, setting that to false will allow crack players to join, which is dangerous.... 

## One last thing
The `Secret` will not be the same for everyone, it uses crypto/rand, I recommend you leaving it as-is... Unless you know what you are doing