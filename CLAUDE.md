# CLAUDE.md — AmigaHorse_X86

> Native desktop-variant. Verwijst naar `Meta_AmigaHorse/CLAUDE.md` voor codenaam-pool en `Meta_Master/CLAUDE.md` voor globale regels.

## Codenaam

v0.0.1 = **Shadow of the Beast**. Volgende uit pool in `Meta_AmigaHorse/CLAUDE.md`.

## Feature & Bugfix Protocol (Color-Coded)

**Feature:** Groen +0.0.1 (UI-tweak), Oranje +0.1.0 (nieuw scherm of nieuwe Core-binding), Rood +1.0.0 (UI-framework-switch of save-state-bump).

**Bugfix:** Groen (cosmetisch), Geel (functioneel binnen één OS), Rood (cycle-accuracy of cross-platform-divergentie).

**RCA:** Functioneel / Technisch / Architectonisch.

## Build (vanaf v0.0.2)

```bash
cmake --preset linux-release   # → ./build/linux/AmigaHorse
cmake --preset windows-release # → ./build/win/AmigaHorse.exe
cmake --preset macos-release   # → ./build/macos/AmigaHorse.app
```

## ROM-handling

User-Kickstart via OS-file-picker → `~/.local/share/AmigaHorse/kickstart/` (Linux/Mac) of `%APPDATA%\AmigaHorse\kickstart\` (Win). AROS-fallback bundled.

## WhatIf Protocol

Zie `Meta_Master/CLAUDE.md`. Cross-OS-keuzes (filesystem-paden, file-picker-libs) altijd 3-OS-impact benoemen.
