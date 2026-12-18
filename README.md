# Gilded Tides

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/aoteman653749-oss/makefun-card-game-20261218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/aoteman653749-oss/makefun-card-game-20261218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A complete, original card game that plays offline in a desktop browser from its own files.
No network requests, no external assets — open `game/index.html` and play.

## The game

You are the Tidecaller, duelling **the Lantern Keeper** for the last lit harbour.

- Spend **lantern-light** (energy) to play cards from your hand: strikes, guards, mends, hexes and surges.
- Four suits — ♥ Ember, ♠ Tide, ♣ Thorn, ♦ Gilt — each with its own flavour of card.
- Play the **same suit in a row** to kindle a combo: every link adds **+1 damage** to your next strike or hex.
- Shield absorbs damage before life does; hexes shatter the foe's shield first.
- Light refills each round and grows as the duel deepens. The Keeper plays its own hand with its own judgement — it heals when hurt, hexes big shields, and takes lethal when it sees it.
- Bring the Keeper's life to zero to win; if yours goes dark first, you lose. Score rewards damage, combos, survival and a healthy finish.

## Controls

- **Mouse:** click a card to play it, click END TURN to pass.
- **Keyboard:** `1`–`7` play a card, `←`/`→` + `Enter` choose, `E` end turn, `R` restart, `M` sound on/off.
- Sound is synthesized live with WebAudio; the ▶▶ button cycles animation speed.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS in one file, works from `file://`).
- `screenshots/` — real captures of the game running in Chrome.

## License

MIT — see `LICENSE`.
