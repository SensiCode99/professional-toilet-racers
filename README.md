# 🚽 Professional Toilet Racers

**Start your engines… flush.**

An original **top-down** arcade racer in a single HTML file — vanilla
JavaScript + canvas, zero dependencies, zero external assets. A dead-serious
Formula 1 spoof: six big professionals in snug racing suits and polished
helmets, piloting custom-painted porcelain machines — in an **endless race
day** that only stops when you do.

Play it live (with its sister games) at
**[games.sensicode99.com](https://games.sensicode99.com)**

> **v3 note:** v1/v2 were pseudo-3D, and the playtest verdict was brutal —
> the rider sprite filled the screen and you couldn't see a race. V3 is a
> full rebuild as a top-down racer (Micro Machines energy): small racers,
> wide sightlines, whole corners and the whole field visible at once.
> The porcelain deserves an audience.

## The sport

They have eaten all day for this race. Nobody has used the men's room.
That is not a problem — that is the powertrain.

- **Pressure is speed.** Food on the track — 🌶️ chili, 🫘 beans, 🌯 burritos,
  ☕ coffee, 🍖 holiday ham — builds your **PRESSURE** gauge.
- **Boost** vents pressure into pure velocity, in a dignified green cloud
  with stars. The lid rattles. The booth approves.
- **Overfill and you BLOW OUT.** Sit above 85% pressure too long without
  venting and it's a spin, a cloud, and a very slow lap.
- **FLUSH is nitro.** One full swirl of speed — but only two per race.
  The TP crew does not work for free.
- 🔊 **You can hear the whole field.** Every racer toots modestly along,
  all race long — synthesized cartoon toots (low sawtooth + sputter),
  faster and more desperate as pressure climbs, nearer rivals louder and
  panned to the correct ear. It is the soundtrack of elite sport.
- 🎨 **Custom porcelain.** Every machine is painted a different bright
  color — bowl, tank and lid — and every rider is a substantial gentleman
  whose suit is doing its best. From above, the belly is wider than the
  bowl. As is tradition.

## The tracks

Three closed-loop circuits, drawn as real winding courses — hairpins,
chicanes and long sweepers, red-and-white curbs, tire-stack barriers,
grass that slows you, and walls that bounce you (rudely).

1. **Bramble Downs Circuit** — *Porcelain Grand Prix.* A countryside
   roller with a nasty hairpin kink on the east side.
2. **Fairground Speedway** — *Holiday Ham 500.* A kidney loop with an
   S-chicane that punishes the greedy.
3. **Downtown Flush Night Bowl** — *Beans Co. Night Bowl.* Angular,
   tight, and raced under lights that flatter no one.

## Endless race day

There is no championship and no final race. There is only racing.

- Race after race keeps coming — Bramble Downs → Fairground → Night Bowl
  → and around again, forever. Three laps each.
- **Points and standings never reset mid-session.** F1-style points —
  25/18/15/12/10/8 — keep stacking, race after race.
- **Every race is a little quicker than the last.** The field sharpens
  and your ceiling creeps up. Small steps, capped.
- Results are a quick pit-stop: a short interstitial, then the next
  race starts on its own. The loop never stalls.
- **Quit whenever you want** — Q key, the END SESSION button, or the
  button on the results screen — and get your session summary: races
  run, wins, podiums, best podium streak, final standings.
- Five rival professionals share the track — Mikhail Vladislavich, Santiago,
  Silas Bogaty, Frank, and PaparayJr — each with their own
  pace, racing line, pressure management, and the occasional
  catastrophic blowout. Light rubber-banding keeps the field close
  and the comedy closer.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Accelerate | ↑ or W | GAS button |
| Brake / reverse | ↓ or S | BRK button |
| Steer | ← → or A / D | ◀ ▶ buttons |
| Boost (vent pressure) | SPACE | BOOST button |
| Flush (nitro) | F or SHIFT | FLUSH button |
| Pause | P | — |
| End session (summary) | Q | ⏹ END SESSION button |
| Mute | M | 🔊 button |

## Tech

- One self-contained `index.html`. Top-down canvas renderer: Catmull-Rom
  spline circuits rasterized as curbed asphalt ribbons, smooth
  look-ahead camera, arcade driving model with drift-lite rear slide,
  racer-on-racer bumps and spins.
- Racer sprites are drawn rider-first, porcelain-over: the rider sits
  at the back of the bowl and the bowl, white seat ring and water
  render on top of his front, with a porcelain lid panel on the tank
  and a team-colour ground ring under every machine — so each toilet
  reads clearly at race scale, even mid-pack. (The belly is still
  wider than the bowl. Some traditions are load-bearing.)
- All sound is synthesized WebAudio — the cartoon fart is a low
  sawtooth burst (≈95→50 Hz) with a 19–29 Hz square-LFO gain flutter
  for the sputter, plus a band-passed noise puff; flush is a filtered
  noise sweep-down with a swirl whistle; pickups gulp; walls thud;
  a soft crowd murmur sits under everything. No audio files, nothing
  gross: boosts are green clouds and stars.
- `localStorage` personal best (best session points), plus the shared
  SensiCode99 hub stats + anonymous global tracker and Top-10
  leaderboard name claim used across the studio's games —
  fire-and-forget: if the tracker is unreachable, the game plays
  identically. (The game id `professional-toilet-racers` must be
  registered in the tracker Worker before board posts are accepted
  server-side; until then they fail silently by design.)
- Works on desktop and mobile (touch buttons, responsive canvas,
  DPR-aware rendering).

## License

MIT — see [LICENSE](LICENSE). Fork it, remix it, flush it forward.
Built something better with your AI? Open a pull request.
