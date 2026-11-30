# Research and methods

MC3Forge asks whether race-earned parts can support distinct, useful driving builds in an existing arcade racer. The research compares reward rules, equipment choices and measured driving behavior. Player testing is needed to tell whether the differences make builds worth pursuing.

## How we test a change

1. **Simulate rewards offline.** Fix the seed, part level, draw count and constraints. Compare how often each bonus appears and how many distinct sets of affixes are drawn.
2. **Check one runtime effect at a time.** Run baseline, change and restored-baseline trials with matched inputs on a disposable profile. Record the build, car and test conditions. Compare the measured response and verify restoration.
3. **Test the player experience.** For a release candidate, finish a stock-course race, equip the reward, restart and verify that the result persists. Check controller navigation, discard behavior and live set effects with the intended build. Pair telemetry with the driver's observations.

[Public test commands and known results](TESTING.md) · [Architecture and persistence](ARCHITECTURE.md) · [Performance and limits](PERFORMANCE.md)

## Development evidence

| Comparison | Observation | Limit |
| --- | --- | --- |
| Four-affix Exotic draft vs. wider candidate pool | At level 25, 4,096 draws with seed 2381 yielded 9 observed layouts and 76.37% Power in the draft. Adding Launch Traction and Brake Strength as eligible candidates yielded 55 layouts and 52.88% Power. | Both are offline designs. Candidate effects were pooled and slot restrictions will reduce variety. The simulation measures roll diversity. |
| Brake coefficient probe | A 25% front/rear increase reduced the distance travelled during a 60-frame braking window by 6.06%. | One stock Scion and one short test window. Full stopping distance and equipped gameplay still need testing. |
| Static tire friction probe | A 25% front/rear increase raised 121-frame launch displacement by 5.46%. | One straight launch setup. Cornering, other cars and live affix balance still need testing. |

These are summaries of internal development trials. The public preview can reproduce its software fixtures with the linked test commands. The two runtime measurements and the wider-pool sweep are published here with their conditions and limits. Their raw recordings and development harnesses are outside the source preview.

## Literature and design references

- Hunicke, LeBlanc and Zubek describe how rules give rise to play patterns and player experience. We use this distinction to pair counts from loot simulations with driving and build-choice feedback. [MDA](https://users.cs.northwestern.edu/~hunicke/MDA.pdf)
- Team Ninja's equipment model and Blizzard's Loot Reborn design are precedents for item identity, meaningful rolls and build choices. MC3Forge tests whether those ideas translate to cars and races. [Nioh 2 official manual](https://www.gamecity.ne.jp/manual/t2wNiSht/ps/usa/) · [Diablo IV Loot Reborn](https://news.blizzard.com/en-us/article/24077223/galvanize-your-legend-in-season-4-loot-reborn)
- PCSX2's patch format is a starting point for stock-emulator experiments. The published developer preview requires the custom integration documented in the install guide. [PCSX2 patch documentation](https://pcsx2.net/docs/advanced/writing-patches/) · [Install and compatibility](INSTALL.md)

## Planned telemetry research

Use repeatable race runs to study lap time and podium probability across cars, tracks and builds. Start with simple regression baselines and hold out cars and courses during evaluation. If a model improves prediction on the held-out runs, test whether it helps choose the next affix range under a fixed playtest budget. D-class and A-class comparisons need paired playtests before drawing conclusions about comparable endgame performance.
