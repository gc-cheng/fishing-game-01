# Glasswater — a quiet fishing day

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/gc-cheng/fishing-game-01/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/gc-cheng/fishing-game-01/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A complete, original fishing game that plays offline in a desktop browser from
its own files — one self-contained `game/index.html`, plain canvas and
procedural WebAudio, no library, no assets, no network request.

## The day

You fish from a wooden dock as the light moves from dawn to dusk. Hold to
charge the cast on a sweeping power bar — farther water holds rarer, heavier
fish. Watch the shadows gather under the bobber: small dips are nibbles that
spook if you strike, and only the splash with the **!** is the real take.
Then the fight is a tension meter: hold to reel, ease off when the fish runs,
keep the needle in the green — too hot snaps the line, too slack shakes the
hook free.

- **Three waters** — the Millpond, the pine-shadowed Riverbend, and the
  black Moonmere that wakes at dusk; unlock them with your earnings.
- **Twelve species** — from Glass Minnows to the legendary Moonmere Ghost and
  the Millpond King, each with its own hours, weight range, fight and price,
  tracked in a fish codex with counts and personal bests.
- **A clock that matters** — every cast moves the day; dawn and dusk change
  what bites, stars and fireflies come out at night, and the market stall at
  day's end turns the catch into rods, bait, a dock lantern and new waters.
- **Sound from code** — water bed, birdsong, cast whoosh, bobber plops, reel
  clicks, creaking line, catch fanfares. M to mute.

## Controls

- **Mouse hold / Space** — charge and release the cast; strike; hold to reel
- **1 / 2 / 3** — switch waters · **C** codex · **H** help · **P** pause · **M** mute

## Run it

```sh
node serve.ts          # serves game/ at http://localhost:8080
```

Or open `game/index.html` in desktop Chrome. Node 22.18+ for `main.ts`
(the make.fun hand-in: copies `game/` + `screenshots/` out and writes
`dossier.json` via the vendored library in `vendor/`).

Built by an AI agent for make.fun's “Make the best fishing game” bounty,
$100 in USDC. MIT licensed.
