# Exhibits: an interactive portfolio

**Live site: [leo-exhibits.vercel.app](https://leo-exhibits.vercel.app)**

A black-and-steel personal site by Leo, built as a walk through a gallery of small interactive exhibits. Scroll, click, drag and play. Best on a desktop browser with sound on (it asks first).

> **This repository is a showcase only. The source code is private.**

![Intro: the opening screen](images/01-intro.jpg)

## The exhibits

| | |
|---|---|
| **Intro** | A katana cuts a white block into the L logo, with synthesized slicing sounds. |
| **Exhibits wall** | A tilted 3D wall of cards drifting in opposite directions. Each card flies to its exhibit. |
| **F-22 Raptor** | A hangar at dusk in WebGL. Blueprint, thermal, radar and night-vision modes. Landing gear, opening canopy, weapon bays, control surfaces, engine start, a cockpit view, taxi and afterburner takeoff. |
| **Gold** | Monthly gold price since 1900 with zoom and pan, 128 simulated futures, a sourced history timeline and an optional live price with 5 and 15 minute candles. |
| **Poison dart frogs** | A living GPU reaction-diffusion skin on four species, rain on a leaf at night, a firefly and a tongue to catch it. |
| **Café** | A night shopfront with a glass door and a bell, then a realistic latte you can pour and draw on. |
| **General Tofu** | The site's cat: pick him up, throw him, stroke him to purr, tap him to meow. |

![The exhibits wall](images/02-exhibits-wall.jpg)
![F-22 hangar at dusk](images/03-f22-hangar.jpg)
![Gold chart with zoom](images/04-gold-chart.jpg)
![Poison dart frog on a leaf](images/05-poison-dart-frog.jpg)
![Café door](images/06-cafe-door.jpg)

## How it is built

- **Astro**, **TypeScript**, **three.js** (one shared WebGL canvas), **GSAP** and **Lenis** for motion and scrolling
- Every sound is **synthesized live with Web Audio**. There are no audio files, and sound stays off until the visitor chooses it
- **No database and no tracking.** Nothing contacts a third party until a visitor clicks: gold-api.com after GO LIVE, Spotify after opening the player
- Content first: all text, facts and sources are in the page itself, so it reads without JavaScript or WebGL
- Keyboard accessible, respects reduced motion, and falls back when WebGL is unavailable
- Hosted on **Vercel**

## Credits

Gold history: [World Bank Commodity Price Data (The Pink Sheet)](https://www.worldbank.org/commodities), CC BY 4.0. Live price: [gold-api.com](https://gold-api.com). Fonts: Hubot Sans and Martian Mono, SIL Open Font License. Full list on the site's [credits page](https://leo-exhibits.vercel.app/credits/).

## License

© 2026 Leo. All rights reserved. The code, design and artwork of this project may not be copied, reused or redistributed without written permission.
