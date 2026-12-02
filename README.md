# Allan Kerry — Reaching Hand Portfolio Button

A one-page portfolio entry: a glossy black "see my portfolio" button sits on an off-white page. When the cursor comes near, a sketchy hand-drawn arm, a web of thin strands, shoots out from under the button, chases the cursor and closes into a fist when it catches it. The button tilts and tugs toward the hand.

![Hand reaching for the cursor](screenshot.png)

## Features

- Arm and hand drawn on a full-screen `<canvas>` (30 wriggling Bézier strands, spring physics), no libraries.
- Works with mouse and touch; the hand returns to rest when a finger lifts.
- Selected work: four concept/demo website cards (not client work) and a "let's collaborate" email button.
- Responsive down to 375px, with a hamburger menu under 720px.
- `prefers-reduced-motion`: the hand stays at rest, fade-ins are off and scrolling is instant.

## Run it

Open `reach.html` in a browser. No build step. Fonts (Instrument Serif, Satoshi) load from Google Fonts and Fontshare.

## Customise

- Contact address: search `allankerry100@gmail.com` in `reach.html`.
- The `#about` and `#process` nav links are placeholders until those sections exist.

## Deploy

```bash
bash deploy.sh
```

Asks for a repo name and commit message, then pushes (needs Git and the GitHub CLI, signed in with `gh auth login`).

Contact: [allankerry100@gmail.com](mailto:allankerry100@gmail.com) · © 2026 Allan Kerry. All rights reserved.
