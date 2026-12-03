---
description: Every Kiban module, what it does, and where to read more.
icon: puzzle-piece
---

# Modules

Kiban loads each module when the server starts. Get one from your plugin with
`Kiban.getInstance().getModule(...)`, as explained in [Core concepts](../getting-started/core-concepts.md).

| Module | What it does |
| --- | --- |
| [Boss Bars](boss-bars.md) | Global and per-player boss bars, including timed and countdown bars |
| [Commands](commands.md) | Annotation-based commands with sub-commands, flags and custom argument types |
| [Entities](entities/README.md) | [NPCs](entities/npcs.md) (Mannequins) and [holograms](entities/holograms.md) (TextDisplay and ItemDisplay) |
| [Items](items/README.md) | Clickable hotbar [items](items/item.md) and [item layouts](items/item-layout.md) |
| [Menus](menus/README.md) | Chest, paginated, box and confirm menus, plus [buttons](menus/buttons.md), native [dialogs](menus/dialogs.md) and the [item editor](menus/item-editor.md) |
| [Nametags](nametags.md) | Per-viewer prefixes and suffixes, with Lunar Client (Apollo) support |
| [Scoreboard](scoreboard.md) | A flicker-free sidebar with animated titles |
| [Tablist](tablist.md) | A fully custom 4 × 20 tablist |
| [Timers](timers/README.md) | [Player timers](timers/player-timers.md) and server-wide [custom timers](timers/custom-timers.md) |
| [Visibility](visibility.md) | Decide which players can see each other |
