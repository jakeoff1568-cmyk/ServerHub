# ServerHub

ServerHub is a Windows application for installing and managing game servers.

## Windows Defender Notice

Some antivirus software may flag ServerHub because it downloads,
extracts, and launches game server files.

This may result in a false positive.

If Windows Defender flags ServerHub:
1. Check the detection name in Protection History.
2. Make sure you downloaded ServerHub from the official GitHub releases.
3. Report suspected false positives for review.

Do not disable antivirus protection or create exclusions
unless the detection has been investigated and verified.

## Version 1.3

### What's included

- **FiveM support** in Create Server and Server Library.
- **FiveM installation** using the recommended Windows FXServer ZIP from Cfx.re.
- **Starter configuration** created as `server.cfg`.
- **Custom server creation** for downloads supplied as ZIP archives or direct files.
- **Custom startup options** to choose an EXE or BAT file and set launch arguments.
- **Updated About page** with the version 1.3 changelog.

## Requirements

- Windows
- Visual Studio 2019 for building the project
- .NET Framework 4.7.2

No additional NuGet packages are required for the version 1.3 update.

## Installation / Updating

1. Download or clone the ServerHub project.
2. Open the project in Visual Studio.
3. If you are updating an existing copy, make a backup of `MainWindow.xaml` and `MainWindow.xaml.cs`.
4. Replace the existing `MainWindow.xaml` and `MainWindow.xaml.cs` with the updated files.
5. Keep both files in the existing ServerHub project.
6. Preserve the namespace and class name `ServerHub.MainWindow`.
7. Build the project in Visual Studio and check for errors.

## Setting up a FiveM server

1. Create a FiveM server through Create Server or Server Library.
2. ServerHub downloads and extracts the recommended Windows FXServer package from Cfx.re.
3. Open the `server-data` folder.
4. Edit `server.cfg` and add your own Cfx.re license key.
5. Save the configuration before starting the server.

**Important:** You must provide your own Cfx.re license key. ServerHub does not provide one.

## Custom servers

Custom server downloads can be provided as either:

- A ZIP archive
- A direct file download

When configuring a custom server, select the EXE or BAT file used to start it. You can also provide the launch arguments required by that server.

## Project compatibility

The version 1.3 update is designed to work with the existing ServerHub project on **.NET Framework 4.7.2**. It does not require new NuGet packages.
