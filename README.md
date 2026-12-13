# 🚽 Professional Toilet Racers

**Start your engines… flush.**

An original pseudo-3D arcade racer in a single HTML file — vanilla
JavaScript + canvas, zero dependencies, zero external assets. A dead-serious
Formula 1 spoof: six professional racers in racing suits and polished helmets,
piloting custom porcelain machines with spoilers and gold fixtures, in a
three-race championship for the Porcelain Cup and the golden plunger trophy.

Play it live (with its sister games) at
**[games.sensicode99.com](https://games.sensicode99.com)**

## The sport

They have eaten all day for this race. Nobody has used the men's room.
That is not a problem — that is the powertrain.

- **Pressure is speed.** Food on the track — 🌶️ chili, 🫘 beans, 🌯 burritos,
  ☕ coffee, 🍖 holiday ham — builds your **PRESSURE** gauge.
- **Boost** vents pressure into pure velocity, in a dignified green cloud
  with stars. The lid rattles. The booth approves.
- **Overfill and you BLOW OUT.** Sit in the red zone too long without
  venting and it's a spin, a rattle, and a very slow lap.
- **FLUSH is nitro.** One full swirl of speed — but only two per race.
  The TP crew does not work for free.
- ⚠️ **Wet-floor signs** are exactly as dangerous as they look.
- 🏆 **The Cup:** Bramble Downs Circuit (Porcelain Grand Prix) →
  Fairground Speedway (Holiday Ham 500) → Downtown Flush Night Bowl
  (Beans Co. Night Bowl). F1-style points — 25/18/15/12/10/8 — decide
  the champion. Official sponsors: Beans Co., Plunger Pro, TP Racing Fuels.

Five rival professionals share the track — Big Ron, Duchess D,
Capt. Courtesy, The Plumber, and Lord Lavatory — each with their own pace,
aggression, pressure management, and the occasional catastrophic blowout.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Steer | ◀ ▶ arrows or A / D | Hold left / right half of the screen |
| Boost (vent pressure) | SPACE (or ↑ / W) | BOOST button |
| Flush (nitro) | F or SHIFT | FLUSH button |
| Pause | P | — |
| Mute | M | 🔊 button |

## Tech

- One self-contained `index.html`. OutRun-style segmented-road
  pseudo-3D projection on canvas, day / sunset / night palettes,
  sponsor boards, grandstand hills, start-line checkers, fog.
- All sound is synthesized WebAudio — engine hum, pickup blips, modest
  cartoon puffs whose pitch rises with pressure, and the flush swirl.
  No audio files, nothing gross: boosts are green clouds and stars.
- `localStorage` personal bests (best cup points, best race finish),
  plus the shared SensiCode99 hub stats + anonymous global tracker and
  Top-10 leaderboard name claim used across the studio's games —
  fire-and-forget: if the tracker is unreachable, the game plays
  identically. (The game id `professional-toilet-racers` must be
  registered in the tracker Worker before board posts are accepted
  server-side; until then they fail silently by design.)
- Works on desktop and mobile (touch steering + buttons, responsive
  canvas, DPR-aware rendering).

## License

MIT — see [LICENSE](LICENSE). Fork it, remix it, flush it forward.
Built something better with your AI? Open a pull request.
