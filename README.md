# UDNPCS

UDNPCS is a Spigot/Paper/Folia NPC plugin fork based on [Pyrbu/ZNPCsPlus](https://github.com/Pyrbu/ZNPCsPlus).

It creates packet-based fake entities that players can interact with to run actions such as commands, messages, and server switching.

## Status

This initial fork renames the plugin identity from ZNPCsPlus to UDNPCS:

- Bukkit plugin name: `UDNPCS`
- Main class: `com.udnpcs.UDNPCSBootstrap`
- Java package: `com.udnpcs`
- Plugin jar base name: `UDNPCS`
- API artifact: `udnpcs-api`
- Primary command: `/npc`
- Aliases: `/udnpc`, `/udnpcs`, `/npcs`
- Permission root: `udnpcs`

## Requirements

- Java 21+
- Minecraft 1.8 - 26.2
- Spigot, Paper, Folia, or compatible server software

Optional:

- PlaceholderAPI

## Build

```bash
./gradlew build
```

On Windows:

```bat
gradlew.bat build
```

The shaded plugin jar is produced by the `plugin:shadowJar` task.

## Credits

UDNPCS is derived from ZNPCsPlus and remains under the GPL-3.0 license included in this repository.

- [ZNPCsPlus](https://github.com/Pyrbu/ZNPCsPlus) - Original project
- [PacketEvents 2.0](https://github.com/retrooper/packetevents) - Packet library
- [Minecraft Wiki Protocol](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Main_Page) - Minecraft protocol documentation
- [gson](https://github.com/google/gson) - JSON parsing library
- [Mineskin.org](https://mineskin.org/) - Raw skin file uploads
- [adventure](https://docs.advntr.dev/) - Minecraft text API
- [DazzleConf](https://github.com/A248/DazzleConf) - Configuration library
- [Director](https://github.com/Pyrbu/Director) - Command library
- [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) - Placeholder library
