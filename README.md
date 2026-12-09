# Simitçi

A cosy sort puzzle about stacking simits on a street vendor's poles.

> 🇹🇷 Aynı simitleri aynı sırığa diz. Kaybetmek yok, çocuklar için tasarlanmış bir sıralama bulmacası.

**▶ Play in the browser:** https://cetinkomog.github.io/simitci/ (best on a phone)

![Simitçi gameplay and visual tutorial](docs/preview.png)

| | |
|---|---|
| Genre | Sort puzzle |
| Target audience | Kids |
| Levels | 120 (6 cities × 2 districts × 10) |
| Languages | Turkish, English, French |
| Tech | HTML5 Canvas 2D, Web Audio API, vanilla JavaScript |

## How to play

Tap a pole to pick up its top simits, tap another pole to drop them. Fill a pole with one kind to sell it.
- From level 20, **hidden** simits (paper-wrapped "?") reveal themselves when uncovered.
- From level 30, **big** simits only fit the thick pole; from level 45, **tiny** ones only the thin skewer.

## Design decisions

- Targeted at **kids**: no fail state (a free extra pole appears when stuck), at least 2 stars every win, idle hint after 6 s, big touch targets.
- **Parental gate** (number sequence written in words) in front of settings; break reminder (15/20/30 min); no rating prompt, no analytics forwarding, no interstitial ads (Google Play Families policy).
- 14 simit kinds rendered as **ray-marched 3D tori** (per-pixel lighting, AO, rim light, procedural toppings), baked on idle; a sticker **album** collects every kind discovered.
- Level generation runs a DFS **solver** to guarantee solvability.

## Technical highlights

- **Zero dependencies.** A single self-contained `index.html` (HTML5 Canvas 2D + Web Audio API). No framework, no build step at runtime, works offline once loaded.
- **Sprite cache renderer.** Every object is baked once into an off-screen canvas at device resolution (`spr(key,w,h,fn)`) and blitted each frame; the per-frame JS draw cost stays under 1 ms.
- **Adaptive resolution.** The game starts at full device pixel ratio and only steps it down if frame time stays above ~21 ms for 4 seconds of play; the decision is remembered per device. Low-memory devices start at DPR 2.
- **Procedural audio.** All music and sound effects are synthesized at runtime (oscillators, filtered noise, a feedback-delay reverb and a compressor). Consecutive correct moves climb a pentatonic scale for that "chain" feeling.
- **Juice.** Hit-stop on completions, CSS-transform screen shake (no redraw cost), particles, squash animations, coin count-up.
- **Deterministic, bot-validated levels.** 120 levels are generated from per-level seeds. A difficulty curve (`Dm/Dh`) ramps progressively with a sawtooth pattern (every 5th level is hard, followed by a breather). Every level was played by an automated "smart" bot and a "random-tap" bot; seeds that the smart bot could not clear were rejected and re-rolled.
- **Adaptive difficulty (DDA).** After repeated losses on the same level, that level is quietly regenerated with a slightly easier configuration.
- **Visual tutorials.** Each new rule is taught with a small animated demo (the item tries the wrong target → ✗, then the right one → ✓) instead of text. An idle-hint hand appears if the player is stuck.
- **Meta systems.** Map with 6 cities × 2 districts, chests, daily gift, win streak, weekly event, cosmetic shop, rank, local analytics and an exportable playtest log.
- **Accessibility.** Colour-blind symbol mode, large-text mode, haptics toggle, bilingual (Turkish / English).
- **Monetization-ready.** Rewarded ads (continue, double coins), frequency-capped interstitials and a "remove ads" purchase behind a bridge interface (`window.AdBridge` / `window.IAPBridge`) for a native wrapper; a web mock is used in the browser.

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Source

The shared engine and build pipeline are in [`source/`](source/) (`python3 source/build.py`).

## Status

Playtesting phase. Next: native Android packaging (Capacitor), real ad/IAP SDKs, new mid-game mechanics.

---

© 2026 Komog Interactive ([@CetinKomog](https://github.com/CetinKomog)). All rights reserved.
