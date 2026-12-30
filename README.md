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

## Gold Experience: toward v0.2.0-preview (30 December 2026)

The public download remains **v0.1.1-preview**, a source/developer preview targeting VIP 1.1-A. The current private Gold Experience native candidate targets **VIP 2.0-C**; it is **not a downloadable release or installer yet**.

![Gold Experience Career Journal preview showing Bishop's actual earnable reward family and original rival contacts](docs/images/gold-experience-career-journal-preview.png)

*Optional simplified Journal preview, rendered offline by the native UI renderer. The next action and reward are prominent; deeper requirements and odds remain available on demand. This is not a completed race or an installed update.*

![Gold Experience Forge preview showing a blueprint's exact price, material requirements and rarity odds](docs/images/gold-experience-forge-preview.png)

*Controlled test inventory used to show the three-column Forge view and the cost/odds before confirmation; not a player's earned inventory.*

![Original graphical cues for the Earth Roar and Torque Relay techniques](docs/images/gold-experience-technique-feedback-preview.png)

*Original feedback artwork, rendered by the host. Real native race performance and ability feel remain to be playtested.*

### What is being qualified

| Area | Latest evidence | Still required |
|---|---|---|
| Career and Forge | Controlled native reward/fit/craft/cold-reopen tests, original contact Journal, material odds, blueprint requirements and clear first-use Forge guidance. Five interrupted paid-transaction recovery boundaries and inventory/refusal controls qualified in disposable copies. | Legitimate owner win, payout, Forge, and save/reopen; no additional custom rival retirement until stock flag capacity is safe. |
| Cars | Owner previously loaded an additive car and raced. 145 original registry bodies in a simpler car-first local Garage. A separate disposable fleet contains Maxima, three distinct Zonda spoilers and newly opened Cien front- and rear-bumper categories; native data and launcher preflight passed. | In-game material, fit, lighting, LOD and compatible fleet tests; the new native options are staged, not gameplay-qualified. |
| Maps and courses | Rooftop routes and ramps previously had playable sections. Ground-route package read back across nine weather variants; course editor export and isolated saved-card round-trip verified offline. | Native road visibility, traffic, collision, comparative frame time and memory; new course and city connections not installed or claimed playable. |
| Creator tools | Local shared car presets, real class and name sorting, compatible module choices, separate verified saved-course data. Native menu focus has an isolated reversible proof; dynamic in-game sorting is still research. | Runtime integration and safe optional-package installation/rollback. |
| Separate PC research | Independent original-code Rust and engine research are separate workstreams. | Not a released full game or recompilation. |

A read-only own-copy admission rehearsal matched the full supported VIP-C input tree and safely created and parked a new blank test layout; no game files or owner saves were copied. A separate fresh native test candidate now passes launcher admission checks with a new blank card and no seeded history; it still needs a real first save, cold profile binding, reward and clean reopen before distribution. The planned v0.2.0-preview should follow a genuine end-to-end stock-compatible Career pilot and a reliable own-copy installation path. We are prioritizing the complete playable reward loop over expanding an untested roster or city network.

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
