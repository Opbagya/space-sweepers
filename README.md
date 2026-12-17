# Space Sweepers 🛰️

**7,000+ tons of space debris are orbiting Earth — I wanted to understand how orbital debris removal actually works, so I built this game.**

<p align="center">
  <a href="https://space-sweepers.pages.dev"><strong>Play Live (space-sweepers.pages.dev)</strong></a>
</p>

<p align="center">
  <img src="assets/space-sweepers-1.png" alt="Space Sweepers Orbital Salvage Ops" width="840" />
</p>

---

## Why Space Sweepers?

Right now, more than **7,000 tons** of dead rocket stages and defunct satellites are hurtling around Earth at hypervelocity. Even a paint fleck at orbital speed hits like a bullet.

**Space Sweepers** puts you in the pilot seat of the **Sweeper-1 Harvester** in Low Earth Orbit (420 km up). Instead of reading about orbital mechanics, you feel them:
- **Real 6-DOF Zero-G Flight:** Nothing stops on its own in space. You fire thrusters to surge, strafe, pitch, yaw, and roll — matching the spin of a tumbling satellite before you can safely grab it.
- **Compliant Magnetic Capture:** Open your 4-petal soft-robotic capture paddles to cradle multi-ton derelicts like spent **PSLV 4th Stages** and defunct **RISAT radar satellites**.
- **Point Nemo De-Orbit Burn:** Once secured, ferry the debris to the atmospheric re-entry corridor above **Point Nemo** — the most remote spot on Earth, where real space agencies send spacecraft to safely burn up.

---

## How to Fly

| Action | Keys |
| --- | --- |
| **Launch / Undock / De-orbit** | `Enter` or `Space` |
| **Forward / Reverse Thrust** | `↑` / `R` (Forward), `↓` / `Ctrl` (Reverse) |
| **Strafe / Turn Left & Right** | `A` / `←` and `D` / `→` |
| **Up / Down (Heave)** | `Space` / `C` |
| **Pitch Nose Up / Down** | `W` / `S` |
| **Roll Left / Right** | `Q` / `E` |
| **Boost / Nitro** | Hold `Shift` |

---

## Run Locally

```bash
git clone https://github.com/Opbagya/space-sweepers.git
cd space-sweepers
npm install
npm run dev
```

Built with React, Three.js (`@react-three/fiber`), TypeScript, Tailwind CSS, and deployed on Cloudflare Pages.
