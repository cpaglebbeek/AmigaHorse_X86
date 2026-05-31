# AmigaHorse_X86

**Variant 2** van [AmigaHorse](https://github.com/cpaglebbeek/Meta_AmigaHorse): native desktop voor Linux + Windows + macOS.

## Status

- **Fase:** v0.0.1 skeleton — geen build
- **Codenaam:** Shadow of the Beast
- **Volgende stap (v0.0.2):** UI-framework-keuze (Qt6 vs GTK4 vs Dear ImGui) + FS-UAE-basis-bevestiging + CMakePresets per host

## Targets

- Linux x86_64 (Ubuntu 22.04+ / Fedora 38+ / Arch / SteamOS — laatste herverpakt door AmigaHorse_SteamDeck)
- Windows x64 (10/11)
- macOS arm64 + x86_64 (≥12 Monterey)

## Distributie (v0.x)

- Linux: AppImage
- Windows: portable `.exe` (geen installer in v0.x)
- macOS: `.app` bundle, niet ad-hoc-notarised in v0.0.x (Gatekeeper-warning OK)

## Open keuze v0.0.2: UI-framework

| Optie | Voordeel | Nadeel |
|---|---|---|
| Qt6 | Mature cross-platform, native look | Grote runtime (~30 MB) |
| GTK4 | Native Linux, modern | Slechte Windows/Mac support |
| Dear ImGui | Klein, embed-friendly, gamedev-stijl | Niet-native look |

## Licentie

AGPL-3.0 — zie [LICENSE](LICENSE).
