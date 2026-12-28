# Brush Map

A guided-brushing page for the rechargeable Colgate hum toothbrush, made to replace the Colgate Connect app after it was retired in December 2026. It is a single web page, `index.html`, with no account, server or build step.

This is a personal project. It isn't affiliated with or endorsed by Colgate.

## What it does

- Connects to the brush over Bluetooth, then starts, pauses and saves with the brush's motor
- Guides you through 16 areas on a 3D mouth you can turn; each area fades from orange to white, and is pure white only at 100%
- Shows coverage and duration after each brushing
- Keeps history, streaks and settings in your browser, with copy, save and restore for backups
- Angle check: only time at a fitting tilt counts. It starts with built-in angles, and one careful brushing teaches it yours

## Status

Tested against a simulated brush only. It hasn't been confirmed on a real brush or iPhone yet.

## Use it

**On a computer:** open `index.html` in Chrome or Edge. Wake the brush with its button and click **Connect brush**.

**On an iPhone:** Safari and Chrome on iPhone can't use Bluetooth from a web page. Host the page at an `https` address (GitHub Pages works) and open it in the free Bluefy browser.

Only one app can be connected to the brush at a time, so close anything else that uses it. If it won't connect, the log is under **Settings → Brush trouble?**

## Limits

- Without the angle check, coverage measures time spent, not where the brush was.
- With it, coverage measures time at a fitting tilt. Several areas share similar tilts, so it can't prove which teeth were brushed.
- History stays in one browser on one device. Use a backup to move it.

## How it talks to the brush

The page listens for motor status and asks for the battery level. While the angle check is on, it also turns on the motion stream. It doesn't change the brush's settings, clock, firmware or stored recordings.

## Credits

- **3D teeth:** adapted from [Z-Anatomy](https://www.z-anatomy.com/) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)), based on [BodyParts3D](https://lifesciencedb.jp/bp3d/), © The Database Center for Life Science ([CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/)), by way of [dental-knowledge-base](https://github.com/Madmin27/dental-knowledge-base). Changes: crowns only, simplified, surfaces labelled, jaws opened, recolored. The adapted model data inside `index.html` is shared under CC BY-SA 4.0.
- **Bluetooth details:** worked out from the notes in [hum-local](https://github.com/qayshp/hum-local). The built-in starting angles are a simplified fit to the ranges that project measured from Colgate's app. No code or data tables from it are included.
