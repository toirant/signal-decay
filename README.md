# SIGNAL DECAY

**▶ Play it here: https://toirant.github.io/signal-decay/**

A twin-stick arena survivor built for the **Chroma Awards Season 2 — Game division (Arcade & Party)**.

You are **ECHO**, the last signal of an AI being shut down. The system is deleting you sector by sector. Survive the 5-minute purge, recover your memory fragments, destroy **THE PURGE** when it arrives at 4:30, and transmit yourself out before the timer ends.

## How to run

Open `index.html` in any modern browser — or serve the folder statically:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Single self-contained file. No build step, no external assets or libraries (Google Fonts is loaded with a system-font fallback). All art is drawn in canvas; all audio is procedural WebAudio.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Move (weapons auto-fire at the nearest daemon) |
| Space / Shift | Dash (brief invulnerability, short cooldown) |
| 1 / 2 / 3 or click/tap | Choose an upgrade on level-up (time dilates to 18% instead of pausing; you can still move/dash and take no damage while choosing; the first card auto-picks after 8 seconds) |
| Esc / P | Pause |
| M | Mute |
| R | Restart from the end screen |
| Touch: drag left half | Virtual joystick |
| Touch: DASH button / double-tap | Dash |

## Features

- **5-minute runs** with an escalating deletion: five daemon types (Chaser, Weaver, Splitter, Firewall, Spitter), elite daemons, a closing deletion wall, and a boss — **THE PURGE** — with radial bullet patterns, telegraphed charge attacks, and minion summons.
- **12 stackable upgrades** across five weapon systems (Pulse Bolt, Orbit Blades, Nova Burst, Chain Lightning, Seeker Fragments) plus mobility/survival picks, chosen from 3-card drafts in a bottom-of-screen slow-motion picker that never stops the action. Extra levels queue up behind the current pick.
- **24 memory fragments**: elites and the boss drop pieces of the life ECHO witnessed. Each shows as an in-run toast, is listed on the end screen, and persists in a Memory Log (localStorage) across runs.
- **Juice**: particles, hit-flash, damage numbers, screen shake, hit-stop on elite/boss kills, shockwave rings, spawn telegraphs, pickup pitch-ladder chimes, hurt vignette, additive glow, parallax data motes.
- **Procedural audio**: synthwave sequencer (bass pulse + arpeggio + hats) that layers intensity as the timer falls and dips through a lowpass filter during level-up slow-motion, plus synthesized SFX for every event. Mute persists.
- **Screens**: title with story intro, how-to-play, memory log, HUD (integrity/XP/timer/build icons/dash cooldown), pause, victory/defeat with run stats and recovered memories.
- **Performance**: delta-time simulation, capped particles (600) and enemies (220), devicePixelRatio capped at 2, offscreen culling, auto-pause when the tab hides. Desktop and mobile (portrait/landscape) supported.
- Best survival time, kills, wins, and memory collection persist in localStorage.
