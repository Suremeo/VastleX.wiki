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

[Debug]
  Logging = false
  Profiling = false

[Fallback]
  Enabled = true
  Host = "127.0.0.1"
  Port = 19133

[Listener]
  Host = "0.0.0.0"
  Port = 19132

[Lobby]
  Enabled = true
  Host = "127.0.0.1"
  Port = 19133

[Minecraft]
  Auth = true
  MaxPlayers = 0
  Motd = "§l§cVastle§r§r§l§fX§r§r"
  ShowVersion = false

[Proxy]
  Secret = "da4efebfc38814e75a5d1f1e46d911e342f82da15e919ea0b4206fc5e41c7e50"
```

Let's break down every single config option.

The `Fallback` handles the server to which the player gets to when their current server goes down, or something magically happened. You should leave the `Listener` option as default since it serves as an entrance for players, the default 19132 port. The `Lobby` should reflect the server you wish players to get sent to on the first join. The `Minecraft` covers options like Auth, which verifies their login before allowing them to enter, setting that to false will allow crack players to join, which is dangerous.... 

## One last thing
The `Secret` will not be the same for everyone, it uses crypto/rand, I recommend you leaving it as-is... Unless you know what you are doing