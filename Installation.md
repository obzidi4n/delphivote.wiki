## Requirements

- Minecraft Server: Spigot or Paper 1.21 or higher
- Java: Java 17 or higher
- Dependencies:
  - NuVotifier: Required for vote listening
  - HeadDatabase (optional): For custom head rewards

## Installation

1. Download the latest version of DelphiVote from the SpigotMC resource page.
2. Place the DelphiVote.jar file in your server's `plugins` folder.
3. Restart your server or run the command `/reload confirm` if your server supports it.
4. The plugin will generate default configuration files in the `plugins/DelphiVote` folder.
5. Edit the configuration files as needed (see Configuration section).
6. Restart your server again or use the `/vote reload` command to apply changes.

## Permissions

- `delphivote.player`: Grants access to basic voting commands
  - Default: true (all players)
- `delphivote.admin`: Grants access to all DelphiVote admin commands
  - Default: op
  - Includes all player permissions