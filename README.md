# Dawn Harbour: Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/joshwilsonwill-boop/dawn-harbour-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/joshwilsonwill-boop/dawn-harbour-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

A complete spot-the-difference game in one self-contained page. Two near-identical
procedurally drawn pictures sit side by side; find every change before the clock runs
out. All art is original and drawn in code on a canvas. No images, no libraries, no
network requests, system fonts only, so it plays fully offline in desktop Chrome.

## Scenes

1. **Dawn Harbour** - a lighthouse, market stalls, harbour houses and fishing boats at sunrise.
2. **The Glasshouse** - a fern house with hanging baskets, shelves of pots, a pond and a bench.
3. **Snowy Village** - cottages, a decorated pine, a snowman and a gift sled under a winter moon.

Each scene hides nine authored differences (a changed colour, a missing flag, an extra
gull, a frog that was not there before, and so on). Difficulty picks how many are in
play: Easy 5 with 4 minutes and 4 hints, Normal 7 with 3 minutes and 3 hints, Hard 9
with 2 minutes 30 seconds and 2 hints.

## How to play

- Click a difference on **either** picture; the mirrored spot counts on both. Found
  differences get a green ring and tick on both panels, the progress pips fill in, and
  the red counter at the top always shows how many differences remain.
- A wrong click costs 25 points and 5 seconds and flashes a red cross where you clicked.
- A correct find scores 100. Clearing a scene adds a time bonus of 2 points per second left.
- **Hint** rings one remaining difference for a few seconds and costs 30 points.
- Clear a scene to move to the next; clear all three to finish. Run out of time and the
  scene can be retried.

## Controls

- Mouse: click either picture; buttons for hint, pause, restart, sound, difficulty and scene.
- Arrow keys or WASD: move the keyboard crosshair (hold Shift to move faster).
- Enter or Space: mark the crosshair spot, or confirm on the win, lose and pause screens.
- Tab: switch the crosshair between the two pictures.
- H: hint. P or Escape: pause. R: restart scene. M: mute. 1, 2, 3: jump to a scene.
- Sound is short WebAudio oscillator tones only, and can be muted.

## Running it

Open `game/index.html` in a desktop browser, or serve the folder with any static file
server. There is nothing to install and nothing is fetched.

For the make.fun entry, `node main.ts` (Node 22+) copies `game/` and `screenshots/`
to `/output`, or to `MAKEFUN_OUTPUT_DIR` when set, and writes `dossier.json` there
using the vendored `vendor/makefun-game.ts` library.

Screenshot staging: `game/index.html?shot=cover`, `?shot=play`, `?shot=scene` and
`?shot=end` paint a fixed deterministic state and set `window.__shotReady`.

## Licence

MIT, see `LICENSE`. The vendored `vendor/makefun-game.ts` is the make.fun kit file,
included unchanged as the entry rules require.
