# ServerHub

A Windows desktop app for installing and running Minecraft servers on your own PC.

## Features

- Official server install for Minecraft Java and Bedrock
- Start, stop and restart, with a live console
- RAM and Java settings for Java servers
- Editor for common `server.properties` options
- Player count and CPU/RAM usage
- World backup and restore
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

## Joining

| Edition | Default port |
|---|---|
| Java | 25565 |
| Bedrock | 19132 |

On the same network, connect using the host PC's local IP address. Playing over the internet usually needs port forwarding on your router. Only share your address with people you trust.

## Where files are stored

- Servers: `Documents\ServerHub\Servers`
- Backups: `Documents\ServerHub\Backups`
- Server list: `%AppData%\ServerHub\servers.xml`

## Limitations

Terraria, Valheim and Garry's Mod can be added to the list, but official install and launching are not supported yet.

## Disclaimer

ServerHub is not affiliated with or endorsed by Mojang or Microsoft.
