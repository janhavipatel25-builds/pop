# Design spec

Source of truth for the butterfly feel: `explorations/butterfly/butterfly-prototype.html` (built into `web/index.html`). The bubble idea is parked; its notes and Figma frames below are kept for reference.

## Butterfly states (web demo, 2026-12-07)
1. **Idle / working**: no butterfly. The countdown shows the time left (e.g. `18m`, then seconds in the last minute).
2. **Enter**: timer hits 0. The butterfly flies in from a random corner, over the page. Screen readers hear "Time for a break." No visible text in the centre.
3. **Fly**: erratic, gentle flight, mostly across the screen so the side view shows. Wings always beating.
4. **Perch**: lands head-up on a left or right wall, wings folded upright, a few small flaps, then still. Takes off again after 5 to 8 seconds.
5. **Leave**: **Close for now** (or Space / Enter / Esc) makes it speed up and exit the nearest edge in about 1.4 to 3.2 seconds. If ignored it leaves by itself after 10 minutes.
6. **Start again**: the start screen returns with **Start again** focused. No auto-restart.

## Look
- Flat ink look, one butterfly built from about 1,600 dots. Ink colour is red-orange; filled buttons use `#c43d20` (white text 5.2:1).
- The button sits at the bottom-centre with a deep red fill, white ring and a small "space" key-cap (hidden on touch screens).
- Reduced motion: calmer flap, no cursor push.

## Timings known
- Flap about 16 rad/s, flap-then-glide removed (always beating). Speed about 160.
- Fly 8 to 13 s, perch 5 to 8 s. Exit 1.4 to 3.2 s. Auto-leave 10 min (10 s with `?fast=1`).

## Still open
- Final colours and fonts, legibility on busy backgrounds in the Mac app.

---

# Bubble exploration (parked)

> Source of truth for that feel: `explorations/bubble/pop-prototype.html`.

## Figma
Bubble states (menu bar, forming, full, pop, rest prompt): https://www.figma.com/design/1rfXQob7GLFszrt3aOKpDI

**Draft 3 (2026-11-11), current:** (backgrounds are realistic work scenes: a design tool for the main flow, plus a dark code editor and a document to test the bubble over other apps) draft 1's soft, glassy big bubble and pop, plus the realistic thin-film look for the small bubbles on the rest-prompt slide. Jahnavi felt the realistic big bubble (draft 2) didn't look right. Draft 2 is kept on a separate Figma page, "Draft 2 - realistic (archived)". Photos in `explorations/bubble/inspiration/` guided the small bubbles (clear centre, colour bands at the rim, sharp highlights).

## Decided (2026-11-04)
- **Monitor:** the screen you're using (where your mouse / active window is).
- **Position:** centre of that screen.
- **Look direction:** soft and glassy (translucent, iridescent soap-bubble; light and calm). Exact colours and fonts are still to design in Figma.

## Still open
- **Look details:** colours, fonts, bubble style (Figma).
- **Pop animation and prompt reveal timings:** tune in the prototype.

## Rest prompts (v1 draft, approved 2026-11-08)
Rules: 8 words or fewer, kind and playful (never bossy), doable in under 5 minutes. Shown in a different order each time.

**Eyes**
1. Find 5 things that are 20 feet away.
2. Look out a window for a minute.
3. Soften your eyes and look far away.
4. Blink slowly ten times.

**Body**
5. Take a small walk.
6. Stretch like a cat.
7. Roll your shoulders back, slowly.
8. Stand up and shake out your hands.
9. Reach for the ceiling, then the floor.

**Water and fuel**
10. Time to hydrate.
11. Refill your water, then sip it.
12. Grab a snack that makes you happy.

**Breathing and calm**
13. Take three slow breaths.
14. Unclench your jaw and drop your shoulders.
15. Close your eyes for ten seconds.

**A little delight**
16. Say hi to someone, or something, nearby.
17. Step outside for a breath of fresh air.
18. Look at something green.
