# ServerHub

A Windows desktop app for installing and running game servers on your own PC: Minecraft Java and Bedrock, Terraria, Valheim and Garry’s Mod.

## Features

- Official server install for all five games
- Choose your own server program for Terraria, Valheim and Garry’s Mod, and edit its launch arguments
- Start, stop and restart, with a live console
- RAM and Java settings for Java servers
- Editor for common `server.properties` options (Minecraft)
- Player count (Minecraft) and CPU/RAM usage
- World backup and restore (Minecraft)
- Rename and delete servers

## Requirements

- Windows 10 or 11
- An internet connection to download server software
- Java, for Minecraft Java servers only (for example from [adoptium.net](https://adoptium.net))

## Installation

1. Download the ZIP from the **Releases** page, under **Assets**.
2. Right-click it and choose **Extract All**.
3. Open `ServerHub.exe`. Windows may warn about an unknown publisher. If you trust the download, choose **More info > Run anyway**.

## Your first server

1. Click **Create Server**, enter a name and choose a game.
2. Open the server and click **Install Server Software**.
3. Click **Prepare Official Installation**.
4. Go back to the server and click **Start**. Java servers ask you to accept the Minecraft EULA.

## Terraria, Valheim and Garry’s Mod

| Game | Installed from | Commands | Server program |
|---|---|---|---|
| Terraria | terraria.org | ServerHub console | `TerrariaServer.exe` |
| Valheim | SteamCMD | None, runs in its own window | `valheim_server.exe` |
| Garry’s Mod | SteamCMD | In its own window | `srcds.exe` |

If ServerHub does not know where the program is, it asks you to choose it. Use ServerHub’s **Stop** button so the world has a chance to save. Valheim’s password is in the server’s **Settings**, under the launch arguments.

## Joining

| Server | Default port |
|---|---|
| Minecraft Java | 25565 (TCP) |
| Minecraft Bedrock | 19132 (UDP) |
| Terraria | 7777 (TCP) |
| Valheim | 2456–2457 (UDP) |
| Garry’s Mod | 27015 (UDP) |

On the same network, connect using the host PC's local IP address. Playing over the internet usually needs port forwarding on your router. Only share your address with people you trust.

## Where files are stored

- Servers: `Documents\ServerHub\Servers`
- Backups: `Documents\ServerHub\Backups`
- Server list: `%AppData%\ServerHub\servers.xml`

## Limitations

- Player count, backups and the settings editor are for Minecraft only.
- Valheim and Garry’s Mod output does not appear in the ServerHub console.

## Disclaimer

ServerHub is not affiliated with or endorsed by Mojang, Microsoft, Re-Logic, Iron Gate, Facepunch or Valve.
