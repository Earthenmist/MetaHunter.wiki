# Expansion Modules

Meta Hunter uses separate data modules for each supported expansion.

This keeps the addon lightweight by loading achievement data only when you actually select an expansion.

## How Expansion Modules Work

Each supported expansion has its own module folder installed alongside the main Meta Hunter addon.

For normal use, you do not need to manage these modules yourself.

When you select an expansion in Meta Hunter:

1. Meta Hunter checks whether that expansion's module is already loaded.
2. If needed, the module is loaded automatically.
3. The achievement data for that expansion is then displayed.

Once an expansion module has loaded, it remains available for the rest of that game session.

If a module is missing, disabled, or cannot be loaded, Meta Hunter will display a warning in chat.

## Supported Expansions

### Midnight

Folder:

```text
MetaHunter_Midnight
```

Midnight currently focuses on expected preparation achievements while its final expansion-wide meta achievement is still being established.

Current coverage includes major Midnight progression and completion goals such as:

* Light Up the Night
* Glory of the Midnight Delver
* Major raid completion targets
* Glory of the Midnight Hero
* Glory of the Midnight Raider

The Midnight module may change as additional achievements and the final expansion-wide meta become available.

### The War Within

Folder:

```text
MetaHunter_TheWarWithin
```

The War Within tracks **Worldsoul-Searching** as its main expansion meta.

Coverage includes relevant achievement branches such as:

* Raids
* Zones
* Pathfinder
* Delves
* Seasons
* K'aresh content
* Dungeon and raid Glory achievements

Additional notable achievements may also be included where they form part of broader completion goals.

### Dragonflight

Folder:

```text
MetaHunter_Dragonflight
```

Dragonflight tracks **A World Awoken** as its main expansion meta.

Coverage includes major achievement branches relating to:

* Raids
* Mythic dungeons
* Loremaster and questing
* Reputations
* Pathfinder
* Forbidden Reach
* Zaralek Cavern
* Emerald Dream
* Dragonriding
* Dungeon and raid Glory achievements

### Shadowlands

Folder:

```text
MetaHunter_Shadowlands
```

Shadowlands tracks **Back from the Beyond** as its main expansion meta.

The module also includes major Shadowlands dungeon and raid Glory achievements.

Where more than one achievement can represent the same completion requirement, Meta Hunter can recognise valid alternatives.

### Battle for Azeroth

Folder:

```text
MetaHunter_BFA
```

Battle for Azeroth tracks **A Farewell to Arms** as its main expansion meta.

Coverage includes major achievement branches relating to:

* Raids
* Dungeons
* Campaign content
* Island Expeditions
* Warfronts
* Mechagon
* Nazjatar
* Horrific Visions
* Heart of Azeroth
* Black Empire content
* Dungeon and raid Glory achievements

Battle for Azeroth uses slightly different progress handling to better represent the structure of its main meta achievement.

### Legion

Folder:

```text
MetaHunter_Legion
```

Legion does not currently use a single modern expansion-wide meta in Meta Hunter.

Instead, the module focuses on major expansion completion goals including:

* Broken Isles Pathfinder
* Legion dungeon Glory achievements
* Legion raid Glory achievements

### Warlords of Draenor

Folder:

```text
MetaHunter_WarlordsOfDraenor
```

Current coverage includes:

* Draenor Pathfinder
* Glory of the Draenor Hero
* Glory of the Draenor Raider
* Glory of the Hellfire Raider

### Mists of Pandaria

Folder:

```text
MetaHunter_MistsOfPandaria
```

Current coverage includes:

* Glory of the Pandaria Hero
* Glory of the Pandaria Raider
* Glory of the Thundering Raider
* Glory of the Orgrimmar Raider

### Cataclysm

Folder:

```text
MetaHunter_Cataclysm
```

Current coverage includes:

* Glory of the Cataclysm Hero
* Glory of the Cataclysm Raider
* Glory of the Firelands Raider
* Glory of the Dragon Soul Raider

### Wrath of the Lich King

Folder:

```text
MetaHunter_Wrath
```

Current coverage includes:

* Glory of the Hero
* Glory of the Raider
* Glory of the Ulduar Raider
* Glory of the Icecrown Raider

Where applicable, both 10-player and 25-player versions are included.

### The Burning Crusade

Folder:

```text
MetaHunter_TBC
```

Current coverage includes:

* Outland Dungeonmaster
* Outland Dungeon Hero
* Outland Raider

### Classic

Folder:

```text
MetaHunter_Classic
```

Current coverage includes:

* Classic Dungeonmaster
* Classic Raider

## Older Expansion Coverage

Older expansion data continues to be reviewed and refined through in-game testing.

Where World of Warcraft exposes individual requirements as separate achievements, Meta Hunter can usually display them as child rows.

Some achievements instead use checklist-style criteria that are not separate achievements. In those cases, Meta Hunter may currently show the parent achievement without displaying every individual checklist item beneath it.

## Missing or Disabled Modules

If an expansion does not appear correctly or fails to load, check that its `MetaHunter_<Expansion>` folder is installed and enabled.

For more help, see [FAQ & Troubleshooting](FAQ-and-Troubleshooting).
