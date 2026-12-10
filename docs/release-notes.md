# Release notes

## v0.1.0: web demo (draft, not tagged yet)

The first thing you can try: a break timer in the browser with a butterfly at the end.

**What you can do**
- Pick 20, 40 or 60 minutes (20 is preselected) and press Start.
- Watch the countdown ("18m", then seconds in the last minute). Pause, Resume or Reset.
- At zero, a butterfly made of dots flies in, lands on a side wall and flutters.
- Press **Close for now** (or Space, Enter, Esc) and it flies away. Tap **Start again** for the next round.
- Ignore it and it leaves by itself after 10 minutes.
- Short on time? **Skip to the end** shows the butterfly at once.

**Accessibility**
- Everything works with the keyboard; focus moves to the right button after each screen change.
- A screen reader announces "Time for a break."
- Reduced motion makes the butterfly calmer and stops it reacting to the cursor.
- Works at phone width.

**Known limits**
- The butterfly's ink can be hard to see on red, orange or green pages. A halo is planned for the Mac app.
- Browsers slow background tabs; the timer uses the real clock, so the time stays right.
- No Mac app, sound or rest prompts yet.

**Checked with**: 82 automated checks (`node tests/web-demo.mjs`), a design QA pass and a code review.
