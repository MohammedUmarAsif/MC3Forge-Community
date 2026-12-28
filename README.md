# MC3Forge Community

**Race for parts. Put together a build. Tune how your car drives.**

MC3Forge is an independent loot and equipment project for the PS2 version of **Midnight Club 3: DUB Edition Remix** with **VIP 1.1-A**. It adds race rewards, saved parts, and an equipment menu where you can compare and tune a build.

![MC3Forge v2 development preview showing a selected Exotic engine, an unread rare part, six affixes, and controller prompts](docs/images/equipment-v2-development.png)

*V2 development preview rendered offline using synthetic items. The render shows the V2 equipment layout, including selected and unread rows, fixed detail cards, and centered controller prompts. The displayed stats are sample values.*

## Get started

| I want to… | Start here |
|---|---|
| Download the source preview | [v0.1.1 developer preview](https://github.com/MohammedUmarAsif/MC3Forge-Community/releases/tag/v0.1.1-preview) |
| Check what runs on my setup | [Installation and compatibility](docs/INSTALL.md) |
| Build or contribute | [Build the runtime](docs/BUILD.md) · [Architecture](docs/ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) |
| Read the research | [Methods, measured results, and literature](docs/RESEARCH.md) |
| See what was tested | [Testing](docs/TESTING.md) · [Performance and limits](docs/PERFORMANCE.md) |

The public download contains source and developer tools. It requires a compatible custom PCSX2 build and your own supported game, BIOS, and VIP inputs. V2 is in development. Its screenshot above is a preview, and there is no v2 player package yet.

## Development status: 29 December 2026

The public download is still the **v0.1.1 source preview** for the setup above. The separate Gold Experience experiments target VIP 2.0-C and are **not included in this download**.

- **Career:** A new additive rival appeared naturally, led the player to its race and started the event. Full named-rival victory, its special reward and end-to-end progression are still being qualified.
- **Cars:** An additive car loaded and raced; paint, wheels and carbon hood were observed. Material, trim, UV and body-part quality are unfinished. Some native modular parts appeared, but fit and selector/material behavior remain under test.
- **Maps:** New race paths and a roof ramp were driven. Road texture visibility, widths, safe landings, traffic and performance remain release blockers. Connected-city travel is a research target, not a released feature.
- **Authoring:** A local rival/car authoring tool is being expanded around an explicit vehicle registry, portable saved presets and validated native race recipes.
- **Experimental PC engine:** A separate Rust driving slice is being developed for performance and mod-friendly interfaces. It is not a Midnight Club recompilation or a public standalone game.

### Direction

Gold Experience is intended as a distinct, optional Career expansion: equipment builds, rival-specific rewards, crafting, skill and ability progression, reusable content tools, and eventually additional New Game cycles, new races and connected-city routes. Every feature must pass a real native or standalone test appropriate to its target before release. Existing VIP content and original saves are protected.

Release artifacts will remain separate from local research/exported game data. Players must supply their own legitimate compatible game, BIOS and other required inputs. Credits and applicable licenses will accompany authorized content; no unreviewed copyrighted game data or music is bundled. This is an independent fan project, not an official Rockstar or VIP release.

No new installation, save migration or emulator setting is required for the existing public preview.

## What the public preview includes

- Race rewards, saved equipment, eight part slots, and additive Power.
- A C++ equipment overlay with part comparison and free Keep/Apply reroll offers.
- Experimental Drift Dynamo and race-money effects.
- An optional overpowered DEV test pack for exploring the effect limits.

The [original source preview screenshot](docs/images/equipment-preview.png) shows the interface that ships in the developer preview. Follow the [controls and testing guide](docs/TESTING.md) for that build.

The project owner leads game design and drives playtests. AI assists with implementation, analysis and documentation. Original code is [GPL-3.0-or-later](LICENSE). See [credits and compatibility](docs/CREDITS.md) for VIP, PCSX2, Dear ImGui, and community work. The v2 preview uses original panel design and text rendered with Rajdhani and Font Awesome.
