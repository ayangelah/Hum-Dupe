# Brush Map

A guided-brushing page for the rechargeable Colgate hum toothbrush, made to replace the Colgate Connect app after it was retired in December 2026. It is a single web page, `index.html`, with no account, server or build step.

This is a personal project. It isn't affiliated with or endorsed by Colgate.

## What it does

- Connects to the brush over Bluetooth, then starts, pauses and saves with the brush's motor
- Guides you through 16 areas on a 3D mouth you can turn; each area fades from orange to white, and is pure white only at 100%
- Shows coverage and duration after each brushing, with a 14-day chart of either
- Optional before and after steps: floss, mouthwash, tongue scraping, whitening, retainer
- Offers whitening only when the product label's timing allows it, and not within 2 days of logging a sore, sensitive or bleeding mouth
- Logs symptoms and possible triggers, then points out what tends to come before a symptom and whether it's followed by less brushing
- Keeps history, streaks and settings in your browser, with copy, save and restore for backups
- Angle check: only time at a fitting tilt counts. An area that hasn't earned full credit holds for up to 5 extra seconds, as the original app did. It starts with built-in angles, and one careful brushing teaches it yours

## Status

Tested against a simulated brush only. It hasn't been confirmed on a real brush or iPhone yet.

## Use it

**On a computer:** open `index.html` in Chrome or Edge. Wake the brush with its button and click **Connect brush**.

**On an iPhone:** Safari and Chrome on iPhone can't use Bluetooth from a web page. Host the page at an `https` address (GitHub Pages works) and open it in the free Bluefy browser.

Only one app can be connected to the brush at a time, so close anything else that uses it. If it won't connect, the log is under **Settings → Brush trouble?**

## First tests with a real brush

1. In Chrome on a Mac, connect and check that the battery level appears.
2. Start and stop the motor. The timer should follow within about a second.
3. Do a full brushing and compare the time with a stopwatch.
4. Brush the wrong area on purpose. It should stay orange.
5. Do one careful brushing with **Settings → Teach it my angles**.
6. Repeat on the iPhone in Bluefy, and check that the screen stays on.

**Settings → Brush trouble? → Copy log and angles** has what's needed to track down problems, including the average tilt in each area.

## Limits

- Without the angle check, coverage measures time spent, not where the brush was.
- With it, coverage measures time at a fitting tilt. Several areas share similar tilts, so it can't prove which teeth were brushed.
- Patterns are things that happened together, not proof of a cause, and aren't medical advice.
- Brushings done without the page open aren't recorded.
- History stays in one browser on one device. Use a backup to move it.

## How it talks to the brush

The page listens for motor status and asks for the battery level. While the angle check is on, it also turns on the motion stream. It doesn't change the brush's settings, clock, firmware or stored recordings.

## Credits

- **3D teeth:** adapted from [Z-Anatomy](https://www.z-anatomy.com/) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)), based on [BodyParts3D](https://lifesciencedb.jp/bp3d/), © The Database Center for Life Science ([CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/)), by way of [dental-knowledge-base](https://github.com/Madmin27/dental-knowledge-base). Changes: crowns only, simplified, surfaces labelled, jaws opened, recolored. The adapted model data inside `index.html` is shared under CC BY-SA 4.0.
- **Bluetooth details:** worked out from the notes in [hum-local](https://github.com/qayshp/hum-local). The built-in starting angles are a simplified fit to the ranges that project measured from Colgate's app. No code or data tables from it are included.
