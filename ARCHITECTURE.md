# ARCHITECTURE — AmigaHorse_X86

> Native desktop. UI-laag bovenop AmigaHorse_Core (submodule). Cross-OS via SDL2-binding van Core.

## Diagram

```
┌──────────────────────────────────────────────────────┐
│  Desktop (Linux / Windows / macOS)                   │
│                                                      │
│   UI-laag (Qt6 of GTK4 of ImGui — keuze v0.0.2)      │
│     │                                                │
│     ▼                                                │
│   AmigaHorse_Core (submodule, SDL2-binding)          │
│     - SDL2 input + audio + video                     │
│   ↕                                                  │
│   OS-filesystem ~/.local/share/AmigaHorse/           │
└──────────────────────────────────────────────────────┘
```

## Storage-paden

| OS | Path |
|---|---|
| Linux | `~/.local/share/AmigaHorse/` |
| macOS | `~/Library/Application Support/AmigaHorse/` |
| Windows | `%APPDATA%\AmigaHorse\` |

## Niet-scope v0.0.x

- Installer (gewoon portable)
- Code signing / notarisation
- Auto-update
- WHDLoad-bundles (v0.1.x)

## Open vragen v0.0.2

1. UI-framework: Qt6 vs GTK4 vs Dear ImGui
2. AppImage vs Flatpak voor Linux-deploy
3. JIT-mode aan-zetten (X86-host kan dat)
