# Installation

## Minecraft 1.20.1

Use Forge **47.4.0 or newer**. We recommend MineColonies **1.20.1-1.1.1318**, Structurize **1.0.826** and the other mods required by MineColonies. Check [Compatibility](Compatibility) before changing versions.

## Install the addon

1. Install the Forge/MineColonies baseline and its dependencies.
2. Put one Polished MineColonies JAR in the instance's `mods` folder.
3. In multiplayer, install the same addon build on the server and its clients for the full feature set. Single-player uses the same JAR for both sides.
4. Open **Mods → Polished MineColonies → Config** to choose interface improvements. Read [Configuration](Configuration) before changing server settings.

Do not install multiple addon versions together. MineColonies Compatibility and Tweaks are not dependencies of this addon.

## Optional integrations

| Integration | Version used by the addon | Purpose |
|---|---|---|
| JEI | 15.56.0.205 | Drag an output item into a teaching screen to fill a recipe. Not required for drag ordering |
| Simple Storage Network | 1.20.1-1.13.2 | Warehouse Storage Inventory integration. Install SSN and its own dependencies on both sides |

Install flib and any other dependencies required by your version of SSN.

## Updating

1. Stop Minecraft and the server. Back up your world and configuration files.
2. Check the [requirements](Compatibility) for your Minecraft version.
3. Replace the old addon JAR in `mods/`. Use the same version on the server and all clients.
4. Start the game and check your settings under **Mods → Polished MineColonies → Config**.

See [Configuration](Configuration#turning-features-off) before disabling features.

## Restoring a backup

Restore the world, configuration and mods from the same backup to return to an earlier version.
