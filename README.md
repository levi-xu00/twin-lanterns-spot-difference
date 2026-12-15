# Twin Lanterns — Spot the Difference

A complete, original spot-the-difference game in one static page (`game/index.html`, no build step, no network).

- 4 hand-drawn canvas scenes: Harbor Dawn (7 differences), Lantern Market (8), Alpine Observatory (8), Coral Library (9)
- Two near-identical pictures side by side (ORIGINAL / TWIN); click a difference in either picture
- Green check rings mark finds on both panels; a red counter always shows how many remain, with progress pips
- Differences include colour swaps, missing/extra objects, moved objects, dark lamps and lost snowcaps
- Timer, combo scoring (+25 per chained find), hint ring (H, −75), wrong-click −5s penalty, pause (Space), level select (1–4), WebAudio chimes, confetti level-complete screen

Serve locally with `node serve.ts`, then open http://localhost:8080.
Hand in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
