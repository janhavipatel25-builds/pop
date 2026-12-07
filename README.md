# Pop 🦋

> A break timer that makes pausing a little joyful.

**Status:** web demo built (v0.1). The Mac app is next.

## What it is
Pick 20, 40 or 60 minutes and start working. When time's up, a butterfly made of tiny dots flies in over the page, lands, flutters and waits. Press **Close for now** and it flies away. Tap **Start again** when you're ready; nothing restarts by itself. If you ignore it, it leaves on its own after 10 minutes.

## Why
Most break timers are forgettable or annoying, so people snooze them. In Pop, the reminder *is* the nice part: something gentle shows up, and you stay in control.

## Origin story
Pop started as a physical bubble timer that Jahnavi Patel and Abhiram Rajilan designed for the IDHA "Future By Design" competition (2019, awarded). This is the digital version, built and shipped.

## Try it
- Live demo: https://janhavipatel25-builds.github.io/pop/
- Locally: serve the repo with `python3 -m http.server` and open `http://localhost:8000/web/` (browsers block `file://` pages).
- Add `?fast=1` to the address to make 1 minute last 1 second, or press **Skip to the end** on the start screen.
- Keyboard: Tab to move, Enter to press. At the break, Space, Enter or Esc closes it.
- Reduced motion is respected: the butterfly is calmer and ignores the cursor.

## How it's built
- Web demo: one plain HTML file (`web/index.html`), no installs. The butterfly is drawn with dots on a canvas.
- Tests: `node tests/web-demo.mjs` (see [test plan](docs/test-plan.md)).
- Planned: a Mac menu-bar app (Tauri) that shows the same butterfly over any app.

## Docs
- [Product brief](docs/product-brief.md)
- [Design spec](docs/design-spec.md)
- [Decisions](docs/decisions.md)
- [Test plan](docs/test-plan.md)

## License
MIT © 2026 Jahnavi Patel
