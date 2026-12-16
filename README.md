<p align="center">
  <a href="https://www.roblox.com/games/78230383558184/Away-From-PEAK"><picture><source media="(max-width: 600px)" srcset="assets/tile-away-from-peak-m.webp"><img src="assets/tile-away-from-peak.webp" alt="Away From Peak, a 3D multiplayer escape game made in Roblox Studio with Luau: rush down a crumbling Mount Krakatau before it erupts. Looping gameplay footage. Play it on Roblox." width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/tps-lone-hero"><picture><source media="(max-width: 600px)" srcset="assets/tile-lone-hero-m.webp"><img src="assets/tile-lone-hero.webp" alt="Lone Hero, a 3D third-person stealth and action shooter made with Unity 2022.3 and C#: stranded in an alien arena, find the key items and the exit. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <br>
  <a href="https://www.roblox.com/games/78230383558184/Away-From-PEAK"><picture><source media="(max-width: 600px)" srcset="assets/btn-away-from-peak-play-m.svg"><img src="assets/btn-away-from-peak-play.svg" alt="Play Away From Peak on Roblox" width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/tps-lone-hero"><picture><source media="(max-width: 600px)" srcset="assets/btn-lone-hero-play-m.svg"><img src="assets/btn-lone-hero-play.svg" alt="Play Lone Hero on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/3D-TPS_LoneHero"><picture><source media="(max-width: 600px)" srcset="assets/btn-lone-hero-code-m.svg"><img src="assets/btn-lone-hero-code.svg" alt="Lone Hero source code on GitHub" width="24.5%"></picture></a>
</p>
<p align="center">
  <a href="https://oliverrr100.itch.io/shape-survivor"><picture><source media="(max-width: 600px)" srcset="assets/tile-shape-survivor-m.webp"><img src="assets/tile-shape-survivor.webp" alt="Shape Survivor, a 2D survival game made with Unity and C#: last as long as you can against a horde of zombies that keep duplicating. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <a href="https://oliverrr100.itch.io/cat-runner"><picture><source media="(max-width: 600px)" srcset="assets/tile-cat-runner-m.webp"><img src="assets/tile-cat-runner.webp" alt="Cat Runner, a 2D endless runner made with Unity and C#: keep the cat running and chase the high score as the world speeds up. Looping gameplay footage. Play it on itch.io." width="49%"></picture></a>
  <br>
  <a href="https://oliverrr100.itch.io/shape-survivor"><picture><source media="(max-width: 600px)" srcset="assets/btn-shape-survivor-play-m.svg"><img src="assets/btn-shape-survivor-play.svg" alt="Play Shape Survivor on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/ShapeSurvival_Project"><picture><source media="(max-width: 600px)" srcset="assets/btn-shape-survivor-code-m.svg"><img src="assets/btn-shape-survivor-code.svg" alt="Shape Survivor source code on GitHub" width="24.5%"></picture></a>
  <a href="https://oliverrr100.itch.io/cat-runner"><picture><source media="(max-width: 600px)" srcset="assets/btn-cat-runner-play-m.svg"><img src="assets/btn-cat-runner-play.svg" alt="Play Cat Runner on itch.io" width="24.5%"></picture></a><a href="https://github.com/Oliverr100/CatRunner"><picture><source media="(max-width: 600px)" srcset="assets/btn-cat-runner-code-m.svg"><img src="assets/btn-cat-runner-code.svg" alt="Cat Runner source code on GitHub" width="24.5%"></picture></a>
</p>

<details>
<summary><b>Away From Peak</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- One escape run across four chapters on Krakatau in 1883: the plane crash site, the erupting volcano, the fog forest and the tsunami coast.
- Survival systems: running drains energy, camps heal you and save your progress, and hazards like lightning strikes and crumbling bridges keep you moving.
- Race mode for 2 to 4 players with sabotage, a spectator mode for watching live runs, three difficulty paths, 13 feats and graded results, with layouts that work on phones.
- Made with friends, who built parts of the map and the health and energy bars.

</details>

<details>
<summary><b>Lone Hero</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- Enemies patrol a NavMesh route, chase you once you come within range and go back to patrolling when you get away.
- Physics-based movement with a ground check before each jump, projectile shooting, and a mouse-look camera with a clamped vertical angle.
- Item and health tracking that reveals the exit once every item is found.

More in the [project README](https://github.com/Oliverr100/3D-TPS_LoneHero).

</details>

<details>
<summary><b>Shape Survivor</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- An abstract `Character` base class shared by the player and the enemies, each with its own `TakeDamage()`.
- A spawner that rings the player with enemies and cuts the delay between spawns from 2 seconds to 0.3, so the pressure keeps rising.
- Cursor aiming through the Input System, and a best time that is saved between sessions.

More in the [project README](https://github.com/Oliverr100/ShapeSurvival_Project).

</details>

<details>
<summary><b>Cat Runner</b> &nbsp;·&nbsp; how it's built</summary>
<br>

- An endless level built from 20-unit chunks, spawned ahead of the cat and removed behind it.
- Patrolling and flying enemies that get faster every 3 coins, and a saved high score.
- Game feel: Cinemachine camera shake, sound effects synthesised in code, score pops, scene fades and a slow-motion death.

More in the [project README](https://github.com/Oliverr100/CatRunner).

</details>
