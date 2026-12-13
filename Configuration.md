Use **Mods → Polished MineColonies → Config** for the exposed feature checkboxes. Each tooltip explains the feature, client/server support and any additional mod requirements. The checkbox names describe features rather than internal block numbers.

## Files and authority

| Location | Purpose |
|---|---|
| `config/polishedminecolonies-client.toml` | Personal interface preferences |
| `<world>/serverconfig/polishedminecolonies-server.toml` | Minecraft 1.20.1 (Forge) settings for this world |
| `config/polishedminecolonies-server.toml` | Minecraft 1.21.1 (NeoForge) server settings. Check the `serverconfig/` folder in the world for a per-world override. |
| `defaultconfigs/` | Defaults for newly created worlds, not a replacement for existing world settings |

Server settings apply to all players in that world and take priority over clients. Hiding a client interface does not disable its server behavior. Some server settings are available only in the file.

## Applying changes

After changing a client checkbox, press Done and reopen the affected menu. For manual TOML changes, stop the game/world/server first. External writes while running may not be detected reliably.

Operators with permission level 4 can safely apply the two stock settings while the server is running:

```text
/polishedminecolonies stockconfig
/polishedminecolonies stockconfig composterStock false
/polishedminecolonies stockconfig crusherProcessing false
```

Use `true` to re-enable a setting. The first command shows current values. Reopen building menus after changes.

## Client controls

Active switches under `[blocks]` default to `true`. If `recipeReorder` is missing, it inherits the saved value of `recipeTeaching` on upgrade. You can then change them independently.

| Key | Controls | Additional requirement |
|---|---|---|
| `citizenMenu` | Citizen title and skill/profession tooltips | Native MineColonies data |
| `resourceScroll` | Resource search and pinned side panel | Native resource data |
| `recipeTeaching` | JEI output filling and brewing chain preview | JEI on client |
| `recipeReorder` | Drag ordering of learned recipes | Server addon and server `recipeReorder` |
| `composterMenu` | Per-item reserve fields | Server addon; `composterStock` controls the rules |
| `crusherMenu` | Automatic processing controls | Server addon; `crusherProcessing` controls the rules |
| `researchMenu` | University research workspace | Native research rules and permissions |
| `warehouseInventory` | SSN warehouse tab | SSN, server addon and server `warehouseInventory` |
| `townHallOptimizer` | Citizen optimization page | Server addon and server `townHallOptimizer` |
| `diningMenu` | Dish recipe previews and Dining Hall shortcuts | Native recipes and menu selections |
| `tavernGuests` | Tavern guest list | Server `tavernGuestSync` separately controls extra synchronization |
| `students` | Training progress, hiring and return to previous workplace | Server addon and `studentProgress` |
| `citizenHistory` | History screen | Server addon and recorded history |
| `deathLocations` | Graveyard coordinates | Death-message changes are a separate server option |
| `colonyMapTeleport` | Legacy client preference, ignored | Use the world/server setting instead |
| `buildingScroll` | Buildings Info opened from the Build Tool | Key retains its historical name; no Building Scroll item is required |
| `minimumStock` | Stack editing, item totals and personal row order | Native minimum-stock rules |

## Server feature switches

All keys below are under `[blocks]` and default to `true`, except `colonyMapTeleport`, which defaults to `false`. Existing saved values are retained.

| Key | Controls | What disabling preserves |
|---|---|---|
| `composterStock` | Individual composter reserve thresholds | Saved per-item values; marked existing requests use their saved general fallback; delivered items remain |
| `crusherProcessing` | Allowed automatic recipes and warehouse reserves | Saved policy and inventory; native automatic processing resumes; colony orders retain native rules |
| `warehouseInventory` | SSN rack access and equipment sorting protection | Real equipment/items remain; native sorting may move equipment into racks while disabled |
| `townHallOptimizer` | Authorized home/job optimization actions | Assignments already made are not reversed |
| `recipeReorder` | Addon recipe ordering service | Existing recipe order and native recipe controls |
| `studentProgress` | Student progress snapshots | Training and native hiring/firing continue |
| `tavernGuestSync` | Extra synchronization of removed visitors and empty guest lists | Recruitment remains; synchronization falls back to MineColonies; reopen the guest list |
| `citizenHistory` | Citizen history recording | Existing journal data; recording gaps are marked rather than invented |
| `deathLocations` | Coordinates in death messages/events | Existing event text is not rewritten |
| `colonyMapTeleport` | Colony Map 2 for everyone in the world | When disabled, upgraded maps in loaded inventories become ordinary Colony Maps, retaining count and binding. Re-enabling does not reverse conversion. Registry IDs remain registered |
| `mineGuardFireResistance` | Extend the colony's miner fire-resistance research to its mine patrol guards | Research itself is unchanged; this flag does not grant research to other colonies |
| `herderGatePassage` | Assigned herders pass workplace gates without toggling them | Gate blocks and their existing state |

In single-player, open a world before changing Colony Map 2 in Config. While disabled, the map cannot be crafted and JEI hides both the item and its recipe.

## Turning features off

Deliveries already underway can finish. Re-enabling stock controls restores your saved reserves. Turning a feature off cannot undo completed actions such as crafting, recruitment or teleportation. Removing the addon can leave items that Minecraft no longer recognizes. See [Updating](Installation#updating).

## Personal display preferences

`minimumStockDisplayOrder` is a top-level list, outside `[blocks]`. It stores local row ordering by world/building/module and does not change supply priority. Leave it to the UI rather than editing its serialized entries manually.

Under `[warehouseInventoryPreferences]`:

| Key | Default | Meaning |
|---|---|---|
| `sort` | `"NAME"` | SSN order: `NAME`, `AMOUNT` or `MOD` |
| `downwards` | `false` | Sorting direction |
| `syncJeiSearch` | `false` | Synchronize the warehouse search with JEI |
| `autoFocusSearch` | `true` | Focus the search when opening the inventory |

See the [example configuration files](https://github.com/atomyxx/polished-minecolonies/tree/main/examples).
