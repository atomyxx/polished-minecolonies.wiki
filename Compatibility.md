## Supported versions

Both ends of each MineColonies range are included. We recommend the release at the start of each range.

| Minecraft | Loader | Recommended MineColonies | Latest supported snapshot | Recommended Structurize |
| --- | --- | --- | --- | --- |
| 1.20.1 | Forge 47.4.0+ | 1.20.1-1.1.1318 | 1.20.1-1.1.1330-snapshot | 1.0.826 |
| 1.21.1 | NeoForge 21.1.268+ | 1.1.1420-1.21.1 | [1.1.1445-1.21.1-snapshot](https://www.curseforge.com/minecraft/mc-mods/minecolonies/files/10125844) | 1.0.840 |

We test the endpoints of each range. Intermediate snapshots may have differences we have not tested. See [Installation](Installation) for the matching JAR and optional mods.

## Minecraft 1.20.1 checks

| Configuration | Checks |
|---|---|
| Forge 47.4.0, MineColonies 1.1.1318, Structurize 1.0.825-snapshot | Automated tests and dedicated-server fixtures |
| Forge 47.4.0, MineColonies 1.1.1330-snapshot, Structurize 1.0.825-snapshot | Same tests and fixtures, same addon binary |
| Forge 47.4.10, MineColonies 1.1.1318, Structurize 1.0.826 | Single-player gameplay review |

## Minecraft 1.21.1 checks

Both checks used NeoForge 21.1.268 and Structurize 1.0.840.

| MineColonies | Checks |
| --- | --- |
| 1.1.1420-1.21.1 | Automated tests, client testing and dedicated server startup |
| 1.1.1445-1.21.1-snapshot | Automated tests, dedicated server startup and reload of a test world created with 1.1.1420 |

The reload check covered citizen history, stock settings and a bound Colony Map 2. It did not cover upgrading a Minecraft 1.20.1 world to 1.21.1.

## Installation sides

Install matching addon versions on server and clients for the full feature set. Client-only use on a server without the addon provides limited interface features. A server with the addon requires clients to have its registered content.

Server-backed actions follow server permissions and configuration. A client cannot enable a feature disabled by the server.

## Optional integrations

JEI supports recipe autofill; it is not needed for recipe ordering. Simple Storage Network provides Warehouse inventory access and needs its own dependencies. MineColonies Compatibility and Tweaks are not required.

See [Known Issues](Known-Issues) for testing limits and troubleshooting.
