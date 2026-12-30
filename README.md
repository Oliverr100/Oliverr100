<p align="center">
  <a href="https://www.roblox.com/games/78230383558184/Away-From-PEAK"><picture><source media="(max-width: 600px)" type="image/avif" srcset="assets/tile-away-from-peak-m.avif"><source media="(max-width: 600px)" srcset="assets/tile-away-from-peak-m.webp"><source type="image/avif" srcset="assets/tile-away-from-peak.avif"><img src="assets/tile-away-from-peak.webp" alt="Away From Peak, a 3D multiplayer escape game made in Roblox Studio with Luau: run from an erupting Krakatau through lava, fog and a tsunami. Looping gameplay footage. Play it on Roblox." width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/tps-lone-hero"><picture><source media="(max-width: 600px)" type="image/avif" srcset="assets/tile-lone-hero-m.avif"><source media="(max-width: 600px)" srcset="assets/tile-lone-hero-m.webp"><source type="image/avif" srcset="assets/tile-lone-hero.avif"><img src="assets/tile-lone-hero.webp" alt="Lone Hero, a 3D stealth shooter made with Unity 2022.3 and C#: find four power cells in a forest patrolled by drones, then escape through the gate. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <br>
  <a href="https://www.roblox.com/games/78230383558184/Away-From-PEAK"><picture><source media="(max-width: 600px)" srcset="assets/btn-away-from-peak-play-m.svg"><img src="assets/btn-away-from-peak-play.svg" alt="Play Away From Peak on Roblox" width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/tps-lone-hero"><picture><source media="(max-width: 600px)" srcset="assets/btn-lone-hero-play-m.svg"><img src="assets/btn-lone-hero-play.svg" alt="Play Lone Hero on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/3D-TPS_LoneHero"><picture><source media="(max-width: 600px)" srcset="assets/btn-lone-hero-code-m.svg"><img src="assets/btn-lone-hero-code.svg" alt="Lone Hero source code on GitHub" width="24.5%"></picture></a>
</p>
<p align="center">
  <a href="https://oliverrr100.itch.io/shape-survivor"><picture><source media="(max-width: 600px)" type="image/avif" srcset="assets/tile-shape-survivor-m.avif"><source media="(max-width: 600px)" srcset="assets/tile-shape-survivor-m.webp"><source type="image/avif" srcset="assets/tile-shape-survivor.avif"><img src="assets/tile-shape-survivor.webp" alt="Shape Survivor, a 2D survival game made with Unity 6 and C#: dodge and shoot a swarm of red shapes that keeps growing, and last as long as you can. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/cat-runner"><picture><source media="(max-width: 600px)" type="image/avif" srcset="assets/tile-cat-runner-m.avif"><source media="(max-width: 600px)" srcset="assets/tile-cat-runner-m.webp"><source type="image/avif" srcset="assets/tile-cat-runner.avif"><img src="assets/tile-cat-runner.webp" alt="Cat Runner, a 2D endless runner made with Unity 2022.3 and C#: keep the cat running, grab coins and earn paw stamps while the enemies get faster. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <br>
  <a href="https://oliverrr100.itch.io/shape-survivor"><picture><source media="(max-width: 600px)" srcset="assets/btn-shape-survivor-play-m.svg"><img src="assets/btn-shape-survivor-play.svg" alt="Play Shape Survivor on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/ShapeSurvival_Project"><picture><source media="(max-width: 600px)" srcset="assets/btn-shape-survivor-code-m.svg"><img src="assets/btn-shape-survivor-code.svg" alt="Shape Survivor source code on GitHub" width="24.5%"></picture></a>
  <a href="https://oliverrr100.itch.io/cat-runner"><picture><source media="(max-width: 600px)" srcset="assets/btn-cat-runner-play-m.svg"><img src="assets/btn-cat-runner-play.svg" alt="Play Cat Runner on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/CatRunner"><picture><source media="(max-width: 600px)" srcset="assets/btn-cat-runner-code-m.svg"><img src="assets/btn-cat-runner-code.svg" alt="Cat Runner source code on GitHub" width="24.5%"></picture></a>
</p>

<details>
<summary><b>Away From Peak</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- One escape across four chapters on Krakatau in 1883: the plane crash site, the erupting volcano, the fog forest and the tsunami coast.
- Survival systems: running drains energy, camps heal you and save your progress, and hazards like lightning strikes and crumbling bridges keep you moving.
- Rooms for up to 10 players, private with a code or open to anyone. Escape side by side in Together mode, or shove and sabotage your rivals in Race mode. A spectator mode shows live runs.
- Three difficulties, results graded from D to S, 13 feats to unlock, and a UI that also works on phones.
- Made with friends, who built parts of the map and the health and energy bars.

</details>

<details>
<summary><b>Lone Hero</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- Drones patrol with NavMesh, need a clear line of sight to spot you, wind up before they attack, and go to check where they heard a shot.
- Every power cell you take sets off an alarm that makes the drones faster and sharper, with shrine guards, turret drones and a last wave at the gate.
- A URP forest with about 55,000 GPU-instanced grass clumps and a custom shader, with quality settings so it still runs in a browser.
- Music that switches to an action layer when the drones find you, and a final UI with HUD, objective markers, pause and results screens.

More in the [project README](https://github.com/Oliverr100/3D-TPS_LoneHero).

</details>

<details>
<summary><b>Shape Survivor</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- An abstract `Character` base class shared by the player and the enemies, each with its own `TakeDamage()`.
- A spawner that rings the player with enemies and cuts the delay between spawns from 2 seconds to 0.2, so the pressure keeps rising.
- Cursor aiming through the Input System, combos for quick kills, and medals at 10, 20, 30, 45 and 60 seconds.
- Game feel: a neon grid that bends around every blast, music in four layers that builds up as you survive, and a results card with your saved best time.

More in the [project README](https://github.com/Oliverr100/ShapeSurvival_Project).

</details>

<details>
<summary><b>Cat Runner</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- An endless level built from 45-unit chunks in several designs, spawned ahead of the cat, removed behind it and never the same twice in a row.
- Patrolling and flying enemies that get faster every 3 coins, shown on a speed meter.
- Paw stamps at 5, 10, 20, 30 and 50 coins, and a results card with your saved high score.
- Game feel: Cinemachine camera shake, squash and stretch, score pops, and a slow-motion death.

More in the [project README](https://github.com/Oliverr100/CatRunner).

</details>
