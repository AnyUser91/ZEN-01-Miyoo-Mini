# ZEN-1 for the Miyoo Mini Plus

![ZEN-1 on the Miyoo: the Sakura scene](img/sakura-knobs.png)

**ZEN-1 (禅) is ambient firmware that turns a small screen into a living window.** A cherry tree drops petals on a
river, koi circle a pond, fireflies blink over a stream under a real moon, and every movement you see is a note you
hear. Switch it on, set it down, and let it play. When you want to, reach in: the buttons play along with the scene and
shape every part of it. FuMi-1's koto instrument is kept as a mode.

ZEN-1 was made by **[aceyprime](https://github.com/aceyprime/zen-1)** for the M-VAVE FM-1. This is an unofficial port of
it to the **Miyoo Mini Plus running OnionOS**: the engine, the three scenes, the koto and the screen are theirs,
unchanged (none of ZEN-1's own source files is edited). Only the controls are new: the FM-1's 27 keys, 14 buttons and
7 knobs become the Miyoo's D-pad, face buttons, shoulders, START and SELECT.

![Koi](img/koi.png) ![Hotaru](img/hotaru.png)

## Status

First release. It is tested on a computer, where the app and the front end run against a stand-in for the Miyoo's
screen and buttons (113 checks: every control, the keys and the koto, saving and power cuts, the battery, the sound,
and the screen's orientation). It is built for the Mini Plus's ARM CPU with the Miyoo toolchain. **[CONFIRM before
publishing: what you have tried on your own unit, e.g. "the picture, the buttons and the sound work on my Mini Plus,
OnionOS ___"]** Other Miyoo Minis are untested.

## Install

1. Download `ZEN-1-miyoo-mini-plus.zip`
2. Unzip it at the root of the SD card. It holds `App/ZEN-1/`, so it lands in `/mnt/SDCARD/App/ZEN-1` by itself.
3. Open it from OnionOS's Apps. The first launch shows the controls; any button closes them (hold SELECT for a second
   to see them again).

It keeps your settings and the volume in `zen.sav` in its own folder, and writes `log.txt` there (the last run's
messages: please attach it to a bug report). Changes are saved by themselves, without a break in the sound, and leaving
with MENU saves too.

## Controls

| | |
|---|---|
| D-pad LEFT / RIGHT | Pick one of the four knobs. The first press only shows the knob bar, so nothing changes that you can't see |
| D-pad UP / DOWN | Turn it; hold to go fast |
| L / R | Previous / next page of knobs: Scene, Volume, Nature, Music, Key |
| A | A new picture |
| B | The look: painted or pixel art |
| X | The sleep timer: each press sets the next time |
| Y | Info. Held for a moment: the koto instrument; held again in the koto's panel, back to the scenes |
| START | Save; held for 3 s: reset everything |
| SELECT held, then | LEFT / RIGHT: the mood; UP / DOWN: the activity; L / R: the scene (Sakura, Koi, Hotaru); B / START: volume down / up (16 steps); Y / A: octave down / up |
| SELECT tapped | The keys: the buttons play notes. Tap again to go back |
| SELECT held for 1 s | The help screen |
| MENU | Save and quit |

![The keys](img/keys.png) ![The help screen](img/help-2.png)

The right panel always shows what the buttons do right now, and changes when SELECT is held, in the keys and in the
koto. The app uses no MENU combinations, so OnionOS's own system hotkeys are not touched by it.

**The keys** (SELECT tapped). The D-pad plays notes 1 to 4 (LEFT, DOWN, RIGHT, UP) and Y, B, A, X play notes 5 to 8,
white keys that fit the music, and the scene reacts. L / R move the range lower or higher (three ranges); with a note
held, L / R bend its pitch. With SELECT held, the same eight buttons play the black keys, which do something special in
each scene; SELECT + L / R is the volume. START still saves.

**The koto** (hold Y in the panel). It starts on its keys, as above. SELECT tapped goes to its panel: L / R choose the
view (Home, Sound, Bend, Tuning), the D-pad picks and turns the four knobs on it, and A / B / X are mono/poly, black keys
and vibrato. With SELECT held, LEFT / RIGHT is the scale, UP / DOWN the strings, L / R the voice, and X the trill. Hold Y
in the panel to come back to the scenes.

![The koto](img/koto.png) ![The koto's panel](img/koto-panel.png)

## What is not here

- The FM-1's USB, MIDI in and out, and its firmware update mode: the Miyoo has none of those ports.
- The FM-1's welcome card is replaced by this port's help screen. The names of some knobs and modes still come from the
  FM-1's panel.
- The battery in the info display is read from the kernel's power supply; if the Miyoo does not publish one there,
  none is shown.
- Loudness: the engine's own output is quiet (about 20 dB below AMB-1's), so the port adds 24 dB of make-up gain
  (`MM_MAKEUP`). In my test renders a scene peaks at about -8 dBFS at the default volume and -4 dBFS at full volume,
  with no clipping.

## Support

ZEN-1 itself is aceyprime's work, and if you like the instrument, [their repository](https://github.com/aceyprime/zen-1)
is where to say so. This port is free. If it was useful to you and you would like to thank me for the port work, you
can support me https://paypal.me/AnyUser91. It is entirely optional; it does not buy support or
features.

## Building

This repository is ZEN-1's own source tree with the Miyoo port added in `miyoo/`.

Needs the Miyoo Mini toolchain ([union-miyoomini-toolchain](https://github.com/shauninman/union-miyoomini-toolchain):
its Docker image, or its tarball, `miyoomini-toolchain-buildroot` release v0.0.3) unpacked at `/opt/miyoomini-toolchain`
(or `MIYOO_TOOLCHAIN=...`), and Python 3 with Pillow (with raqm), which makes the font header as ZEN-1's own build does:

```
miyoo/build.sh              # miyoo/build/ZEN-1/, and the release zip miyoo/build/ZEN-1-miyoo-mini-plus.zip
sh miyoo/test/run_tests.sh  # the front end, on this computer (Python 3 with numpy)
```

How it works: `zen_miyoo.c` is a front end for ZEN-1's host simulator (`host/zen_host.c`, the one its tests and its
browser emulator use), in the way `web/emu/zen_web.c` is. It includes the simulator with `main` renamed and the audio
call wrapped, so ZEN-1's own files stay as they are. The simulator runs the app; the front end draws the 240 x 240
screen at 2x beside a panel, turns buttons into the FM-1's inputs, and plays the sound through SDL 1.2 from a ring the
main thread fills (SDL's audio thread only copies from it). The saved settings are the FM-1's flash image, kept in
`zen.sav` as it is, which is why a save does not interrupt the sound.

The Mini Plus's panel shows SDL's picture upside down, so everything is drawn upright into a buffer and copied to the
screen turned 180 degrees (`MM_ROTATE180`, in the code; `miyoo/test` checks it). `glibc_compat.c` makes the program ask
for the oldest `powf` there is, so it does not need a newer glibc than the device's.

## Credits and licence

- **ZEN-1**: [aceyprime](https://github.com/aceyprime/zen-1). It is built on [FuMi-1](https://github.com/cartesive/fumi-1)
  by cartesive, on [FoMni](https://github.com/charlesvestal/fm1-fomni) by Charles Vestal, and on the platform of
  [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita (Hügelton Instruments); its 6-operator FM core is
  msfa (Dexed: Google and Pascal Gauthier, Apache-2.0). The nature recordings are CC0, and the moon is NASA's, in the
  public domain. See `LICENSING.md`.
- **OnionOS**: [the Onion team](https://github.com/OnionUI/Onion); the button codes are from its `keymap_hw.h`.
- The Miyoo front end was written with the help of Claude (Anthropic).

GPL-3.0-only, as ZEN-1 (see `LICENSE` and `LICENSING.md`). If you pass the app on, pass on its source too: this
repository is it, and `SOURCE.txt` in the app's folder says where. This port is not an official part of ZEN-1, and is not
affiliated with or endorsed by aceyprime, M-VAVE, Miyoo or OnionOS.
