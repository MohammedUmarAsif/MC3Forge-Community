# MC3Forge Community

**Race for parts. Put together a build. Tune how your car drives.**

MC3Forge is an independent loot and equipment project for the PS2 version of **Midnight Club 3: DUB Edition Remix** with **VIP 1.1-A**. It adds race rewards, saved parts, and an equipment menu where you can compare and tune a build.

![MC3Forge equipment study showing a selected Exotic engine, an unread rare part, six affixes, and controller prompts](docs/images/equipment-v2-development.png)

*Equipment study rendered offline using synthetic items. The render shows the equipment layout, including selected and unread rows, fixed detail cards, and centered controller prompts. The displayed stats are sample values.*

## Get started

| I want to… | Start here |
|---|---|
| Download the source preview | [v0.1.1 developer preview](https://github.com/MohammedUmarAsif/MC3Forge-Community/releases/tag/v0.1.1-preview) |
| Check what runs on my setup | [Installation and compatibility](docs/INSTALL.md) |
| Build or contribute | [Build the runtime](docs/BUILD.md) · [Architecture](docs/ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) |
| Read the research | [Methods, measured results, and literature](docs/RESEARCH.md) |
| See what was tested | [Testing](docs/TESTING.md) · [Performance and limits](docs/PERFORMANCE.md) |

The public download contains source and developer tools. It requires a compatible custom PCSX2 build and your own supported game, BIOS, and VIP inputs. The screenshot above is an interface study, not the downloadable player experience.

## Gold Experience | playtest report, 30 December 2026

**What changed for a player:** on a fresh Career profile, the owner saved, closed the game, loaded the profile again, opened the Gold Experience menus, then raced and received parts. This was a private **VIP 2.0-C** test, not the downloadable VIP 1.1-A build.

| Area | What actually worked | Scope of the result |
|---|---|---|
| Career and Workshop | The new profile reopened with Forge and Career Journal accessible. A genuine Career race awarded parts. | This run confirms menu access and the reward, not a paid craft or a full Career playthrough. Controlled native tests separately exercised equipment, crafting, saving, and interrupted transactions. |
| Rival encounters | Bayfront Phantom appeared during Career, led the player to the start, and the race began. | Encounter and entry confirmed; a series victory or its final reward was not demonstrated in that playtest. |
| Cars and parts | The added Nissan Maxima appeared under its own name in the garage and raced. In separate shop tests the owner saw the carbon hood, the Murciélago splitter, and the Cobra wing. | These are visibility/function checks, not finished art: material tint and fit varied, and the Cobra wing stacked with the stock wing. |
| Maps | The owner drove the Hillcrest rooftop route through its checkpoints and reported working guardrails. The stock mover also worked in both directions between San Diego and Atlanta. | Hillcrest remained dark, narrow and bumpy. The mover uses the normal load screen; this is not seamless travel. |
| Local Garage Studio | Browse 145 installed VIP-C bodies, sort by class or name, inspect a car, change supported part or paint choices, and save or reimport a shared build. | A local browser tool, not a replacement for the in-game showroom. Preview, true-black paint and a saved-build round trip were checked in browser tests. |

### Interface gallery

![Original Career Journal test render with Bishop's contact and earnable reward](docs/images/gold-experience-career-journal-preview.png)

*Career Journal: a controlled render of the simplified layout. The owner tested access to the Journal, not this particular optional skin.*

![Original Forge interface showing a selected blueprint, its cost and rarity odds](docs/images/gold-experience-forge-preview.png)

*Forge: a controlled test inventory illustrates the cost and odds before confirmation. This is not a screenshot of the fresh profile's loot.*

![Original Earth Roar and Torque Relay feedback artwork](docs/images/gold-experience-technique-feedback-preview.png)

*Technique feedback: original host-rendered cues. This image is not gameplay footage or evidence of a world-space particle effect.*

**Availability:** the public download is still [v0.1.1-preview](https://github.com/MohammedUmarAsif/MC3Forge-Community/releases/tag/v0.1.1-preview), a source/developer preview for VIP 1.1-A. No public VIP 2.0-C installer or new release tag accompanies this report. This independent fan project is not affiliated with Rockstar or the VIP team. Supply your own compatible game, BIOS and VIP inputs. No original game data, music or player saves are distributed here.

## What the public preview includes

- Race rewards, saved equipment, eight part slots, and additive Power.
- A C++ equipment overlay with part comparison and free Keep/Apply reroll offers.
- Experimental Drift Dynamo and race-money effects.
- An optional overpowered DEV test pack for exploring the effect limits.

The [original source preview screenshot](docs/images/equipment-preview.png) shows the interface that ships in the developer preview. Follow the [controls and testing guide](docs/TESTING.md) for that build.

The project owner leads game design and drives playtests. AI assists with implementation, analysis and documentation. Original code is [GPL-3.0-or-later](LICENSE). See [credits and compatibility](docs/CREDITS.md) for VIP, PCSX2, Dear ImGui, and community work. The equipment study uses original panel design and text rendered with Rajdhani and Font Awesome.
