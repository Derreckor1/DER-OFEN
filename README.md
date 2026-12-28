# DER OFEN

A modular industrial furnace for Minecraft **1.21.1** on **NeoForge** by Derreckor.

[Report a bug](https://github.com/Derreckor1/DER-OFEN/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/Derreckor1/DER-OFEN/issues/new?template=feature.yml) · [Spielanleitung](Spielanleitung.md) · [Changelog](CHANGELOG.md)

## Support

English and German are welcome. [Search existing reports](https://github.com/Derreckor1/DER-OFEN/issues?q=is%3Aissue) before opening a new issue. Issues are public. Remove personal information, server addresses and secrets from logs and screenshots.

Fehler und Ideen kannst du auf Deutsch oder Englisch melden. Bitte suche zuerst nach vorhandenen Meldungen. Entferne persönliche Daten, Serveradressen und Zugangsdaten aus Logauszügen und Bildern.

## Installation

1. Back up your world and configuration. Stop the game and server.
2. Use Java 21 and NeoForge 21.1.268 for Minecraft 1.21.1 (tested setup).
3. Replace any previous DER OFEN JAR in the instance's `mods` folder. Install the same version on the server and each client.
4. Start the game and check the Mods menu. JEI adds guides. Mekanism changes crafting progression. Both are optional.

## First furnace

Build a 5 × 5 × 5 shell with 44 frames along the edges, 52 casings, one controller and one energy input port. Leave the 27 interior spaces empty or install modules. Activate the controller with an empty hand, connect FE and try raw iron. For fuel power, install a Combustion Module inside and replace a casing with a fuel port.

Use Shift + scroll with the Configurator to choose a mode. Set directions on empty, unlinked ports. In Port mode, right-click ports to select them and left-click a selected port to confirm. Each group shares one input inventory and one output inventory. Active transfer works with adjacent inventories. Passive transfer uses external automation. Smart Blocking for alloys requires active import.

## Distribution

This repository hosts support and documentation only. Official releases are planned on CurseForge. The source code is private. See the [license and modpack permission](LICENSE).
