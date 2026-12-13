# 🚽 Professional Toilet Racers

**Start your engines… flush.**

An original pseudo-3D arcade racer in a single HTML file — vanilla
JavaScript + canvas, zero dependencies, zero external assets. A dead-serious
Formula 1 spoof: six big professionals in snug racing suits and polished
helmets, piloting custom-painted porcelain machines with spoilers and gold
fixtures — in an **endless race day** that only stops when you do.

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
- 🔊 **You can hear the whole field.** Every racer toots modestly along,
  all race long — louder and faster as their pressure climbs, nearer
  rivals louder in your ears. It is the soundtrack of elite sport.
- 🎨 **Custom porcelain.** Every machine is painted a different bright
  color — bowl, tank and lid — and every rider is a substantial gentleman
  whose suit is doing its best. Big Ron does not skip leg day or lunch.

## Endless race day (v2)

There is no championship and no final race. There is only racing.

- Race after race keeps coming — Bramble Downs Circuit (Porcelain Grand
  Prix) → Fairground Speedway (Holiday Ham 500) → Downtown Flush Night
  Bowl (Beans Co. Night Bowl) → and around again, forever.
- **Points and standings never reset mid-session.** F1-style points —
  25/18/15/12/10/8 — keep stacking, race after race.
- **Every race is a little quicker than the last.** The field sharpens
  and your ceiling creeps up. Small steps, capped — race 20 feels spicy,
  not impossible.
- Results are a quick pit-stop: a short interstitial, then the next race
  starts on its own. The loop never stalls.
- **Quit whenever you want** — Q key, the END SESSION button, or the
  button on the results screen — and get your session summary: races
  run, wins, total points, and your best podium streak.
- **The tracks have teeth now.** Long sweeping bends, S-curves and real
  hairpins (curve ±5 and beyond, held for dozens of segments). You steer
  constantly, or you visit the scenery. Each venue has its own roadside
  world — countryside, fairground, downtown night.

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
| End session (summary) | Q | ⏹ END SESSION button |
| Mute | M | 🔊 button |

## Tech

- One self-contained `index.html`. OutRun-style segmented-road
  pseudo-3D projection on canvas, day / sunset / night palettes,
  sponsor boards, grandstand hills, start-line checkers, fog.
- All sound is synthesized WebAudio — engine hum, a soft crowd bed,
  pickup blips, the flush swirl, and modest cartoon puffs from **all six
  racers**, pitch rising with pressure, volume and stereo position
  following proximity to the player. No audio files, nothing gross:
  boosts are green clouds and stars.
- `localStorage` personal bests (best session points, best race finish),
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
