# Bribeluge Glass

<sub>Formerly known as Companion.</sub>

A second screen for the Synthstrom Deluge running **[BRIBELUGE (Deluge Bribes firmware)](https://github.com/thisisbribery/deluge-bribes-v1)** v1.32 or later, on a phone or tablet connected over USB.

**Open it:** https://www.thisisbribery.com/bribeluge/glass/launch/ (setup steps, credits and how it talks to the Deluge: https://www.thisisbribery.com/bribeluge/glass/)

**This repo is the source record of the app as it runs on the site** (version in the page footer, currently v66). It is generated from the site's copy by `scripts/glass_to_repo.py` in [bribery-site](https://github.com/thisisbribery/bribery-site), which drops the site shell and points links at thisisbribery.com: change the site copy, then rerun the script.

**Support:** find it useful? [Buy me a coffee on Ko-fi](https://ko-fi.com/thisisbribery).

- The Deluge's display mirrored (7SEG or OLED), with every 7-segment abbreviation spelled out in full and a menu item's name and value side by side.
- Before a Deluge is found, the acid smiley spins under a flashing WAITING TO CONNECT. On connect it takes the whole screen: it grins, the angry brows come down, it glitches apart the Spider-Verse way (a pixel mosaic, then off-register cyan and magenta blocks on twos fading out through Ben-Day dots, torn rows and moshed chunks over full-resolution dust) and BRIBELUGE CONNECTED glitches in, then it fades back to the panel. Once per Deluge connection; a tap skips it (v54, glitch v57).
- A top bar with Play, Record, tempo, Back, the select knob and SELECT.
- The track you're on: a drawing of its engine, its main settings and its engine's own controls as knobs you can tap to open on the Deluge.
- Synth and kit pickers as picture tiles, preset folders as a list you can tap to load.
- Waveforms for audio clips, sample markers and Start offset, with draggable markers and playheads.
- Song view (rows and grid) and the arranger, with each clip's steps, playheads and the pads' glows. Tap a clip's launch pad to launch it, the clip itself to open it, and SONG in the top bar to go back to song view (v44).
- A hardware-style panel for every engine, and every knob two-way: drag it here and the Deluge follows, turn it there and it moves here. The 303 panel has the Shikaka Piranha controls and the delay, and a V2 stamp with a melting smiley when the track is a 303 V2 (Bribeluge v1.81 beta and later); BROOG has rocker switches in walnut or black; BRIBERSAW is a rave flyer with a scope of its saw stack (v45). CHIP is a circuit board with a pixel screen of its wave, for Bribeluge firmware with the CHIP synth (v49; SPEED in Hz and the CHIP filter's MODE, v50; CHIP in the oscillator and LPF lists, v51, for Bribeluge v1.66). BRASH101 is laid out as the SH-101 it's after, with its levers (porta, transpose, LFO wave, range, PWM, sub osc, VCA, trigger) and grey, red or blue looks, for Bribeluge firmware with the BRASH101 synth (v55; printed-panel look and delay feedback, v56; delay time, v58; levers drag in steps, v59; BRASH101 in the LPF mode lists, v60; its card in the pickers, v61). Panels that an oscillator type opens (WAVE, BRIBERSAW) have that oscillator's Type on them, so you can always switch back (v47).
- Every envelope is a graph you can drag: the attack peak sideways, the decay corner sideways and up and down for sustain, the release end sideways, with the knobs beside it. Every synth panel has a VOICE SPREAD row (amount and ALT/KEY/RAND/PING) while the synth plays in POLY, greyed on MONO and LEGATO; the 303 has none (v52). The mode buttons need firmware after v1.66.1 (SOUND id 124).
- The Deluge's menus whole page: every open level as a column you can tap.
- Every setting of the sound below the panels (v1.50): oscillators, filters, all four envelopes and LFOs, voice, effects, EQ and drive, sidechain, arp, reverb (model, VOID's controls, HPF and LPF), stutter (mode, variation, mix, direction and quantize) and the master clip, in blocks on the NAV column down the left.
- Picture pickers for the engine (SYNTH MODE, as each engine's panel), oscillator types, and crush, saturation and master clip types.
- A notice when an oscillator is set to WAVETABLE with no table loaded, such as a WAVE preset without the BVKER wavetable pack on the card (v47).
- USB audio (v1.77+, the community firmware's multitrack): the USB audio mode, whether the computer is recording the Deluge or playing into it, a map of the four channel pairs (1-2 the main mix, 3-4, 5-6, 7-8 the buses) with the tracks on each, and every track's bus to tap. Firmware v1.55-v1.76 shows the USB status only.

## STOCK mode: no firmware change

The selector at the top switches between **STOCK** and **BRIBELUGE**. On connect the page checks which firmware it's talking to and picks for you (a green dot marks what it found); a tap overrides it. STOCK works with plain community firmware 1.3, nothing flashed:

- The Deluge's display mirrored large, 7SEG or OLED. On Bribeluge v1.71+ the OLED view never touches the Deluge's own display: a 7SEG Deluge keeps its 7SEG running and draws the OLED picture for Glass alone.
- MIDI Follow knobs for the current track, using the firmware's default CC map, with the Deluge's own values shown when MIDI Follow feedback is on. Knobs that don't apply to the track dim.
- Play, Record, Restart, Tap tempo, Undo, Redo, Loop and Fill (held) as learned MIDI commands.
- Tempo and the play light from the Deluge's MIDI clock out.

One-time setup on the Deluge (also listed in the app): set `SETTINGS > MIDI > MIDI-FOLLOW > CHANNEL A` to 15 and `FEEDBACK > CHANNEL` to A, keep `CLOCK > OUT` on, and learn each command under `SETTINGS > MIDI > COMMANDS` by holding LEARN and tapping Send in the app (commands use CCs 102 to 109 on channel 16). Both channels can be changed in the app.

It needs Chrome or Edge (Web MIDI with SysEx); Safari and iOS browsers don't have Web MIDI. To use it offline, open it once in Chrome and choose **Add to Home screen**: it then runs fullscreen, keeps the screen awake and reconnects on its own.

Full details are in the [BRIBELUGE GLASS section](https://github.com/thisisbribery/deluge-bribes-v1#27-bribeluge-glass) of the firmware's README.

## Built on the community firmware

- **[Deluge Community firmware](https://github.com/SynthstromAudible/DelugeFirmware)** (GPL-3.0). Bribeluge is a fork of it.
- **Screen over SysEx, by [bfredl](https://github.com/bfredl).** The 7SEG and OLED mirror is the community firmware's display-over-SysEx feature, first shown in [delugeclient](https://bfredl.github.io/delugeclient/app.html). Glass unpacks the same stream (7-to-8 bit packing with RLE, the inverse of the firmware's `pack_8to7_rle`).
- **[DEx](https://github.com/silicakes/deluge-extensions), by silicakes (MIT).** The best general Deluge web client, and the reference for how Glass drives the mirror (keep-alive, display swap). No DEx code is included; Glass is written from scratch.
- **MIDI Follow** (community firmware) drives every knob in STOCK mode.

## How it talks to the Deluge

Plain USB MIDI through Web MIDI with SysEx. No OSC, NRPN or custom USB protocol. SysEx uses Synthstrom's manufacturer ID, `F0 00 21 7B 01 02 ... F7` (`02` is the display command); older docs show `F0 7D`, the developer ID the community used until February 2024. The display mirror is `00 02` / `00 03` out (plus `00 05`, Bribeluge v1.71+: the OLED view with the hardware display untouched; Glass never sends the `00 04` swap) and `40` (OLED) / `41` (7SEG) in. Bribeluge's own messages are `03 <mode>` out and `42` to `5D` in (`5D` FEATURES, v1.72+, tells Glass how the firmware numbers its filter and oscillator lists; `59`, the CPU stream, and `70`, the RAM map, are for the firmware's `tools/deluge_bench.py`, not the app). The full list is at the top of the script in `index.html` and on the [Glass page](https://www.thisisbribery.com/bribeluge/glass/#protocol).

## Licence

Required Notice: Copyright 2026 Bribery (https://thisisbribery.com)

Bribeluge Glass is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md), plus two additional permissions: you can make and sell music with it, and Synthstrom Audible may use it commercially with credit. Free to use, study, change and share for noncommercial purposes; don't sell it. The Bribeluge firmware it talks to is a separate program and stays GPL-3.0.

Not affiliated with or endorsed by Synthstrom Audible.
