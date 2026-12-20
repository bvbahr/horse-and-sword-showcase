# Art Style Sketches

Visual exploration and prototype passes from the [`art-style-sketches`](https://github.com/bvbahr/horse-and-sword/tree/art-style-sketches) branch of [horse-and-sword](https://github.com/bvbahr/horse-and-sword) (captured at commit `f7e99a4`).

*Back to [Showcase Overview](../README.md).*

---

## Summary of the Locked Look (`gritty_lowfi`)

Everything is rendered from instanced rigid blocks using an OpenGL 3.3 pipeline designed to keep 1,000–5,000-soldier battles smooth even on integrated laptop GPUs:

- **Lighting & Shadows:** 2048² 9-tap PCF shadow map, 4× MSAA MRT G-buffer, Cook-Torrance GGX PBR shading with procedural sky/horizon/ground IBL, and post-process tonemapping.
- **Materials (16 surface classes):** forged brushed steel helms and blades, 4-in-1 riveted chainmail, scarred riveted wood shields, scuffed oiled leather, diagonal wool twill with stitched appliqué heraldry, flax linen, raw burlap, braided straw, skin, bark, botanical leaf clusters, and rough dry-stone rubble.
- **Weathered Warrior Faces:** 18 hand-authored 16×16 face masks packed into a single `GL_R8UI` atlas (`texelFetch`), paired with per-agent skin tone shared across exposed hands, arms, and ankles.
- **Rolling Terrain & Countryside:** CPU-precomputed static `112×112` terrain mesh with analytical normals, exact per-instance grounding (`ground_y`), analytical-gradient ground biomes (pasture, heather, sedge, slope-driven slate scree), S-curving rutted cart road, and 8 landscape prop kinds (`oak`, `pine`, `birch`, `bush`, `stump_log`, `boulder`, `stone_wall`, `wood_fence`) across 3 LOD tiers.
- **Orthogonal Weather Presets:** Clear horizon fog and dry ruts in `gritty_lowfi` and `gritty_sunbreak`; low valley mist and sky-reflecting rainwater puddles in the ruts under `gritty_dark_iron`.

---

## 1. Before & After: Flat Prototype vs `gritty_lowfi`

Same scenario and camera angle — flat unshaded prototype `baseline` on the left, final `gritty_lowfi` with rolling terrain, shadows, foliage, and atmosphere on the right.

| Flat Prototype (`baseline`) | Final Look (`gritty_lowfi`) |
| :---: | :---: |
| ![Unshaded flat baseline prototype](images/07-baseline-vs-valley.webp) | ![Rolling valley vista in gritty_lowfi](images/06-valley-vista.webp) |

---

## 2. Rolling Terrain, Cart Road & Medieval Foliage

![Roadside vignette with dry cart road, dry-stone wall, birch and oak trees, common folk, and split-rail fence](images/02-roadside-overcast.webp)

*Dry overcast `gritty_lowfi` along the S-curving medieval cart lane: cobbled ruts, irregular grassy verges, mossy rubble dry-stone wall, silvery-barked birches, furrowed oaks, and split-rail pasture fencing.*

| Woodland Grove & Grounded Props | Column Marching Along the Cart Lane |
| :---: | :---: |
| ![Birch, oak, pine, hedgerow bush, mossy boulders, and fallen log](images/03-woodland-grove.webp) | ![Crimson cavalry and infantry marching along the rutted cart road](images/04-road-march.webp) |

![Hillside ridge clash between crimson and azure formations](images/05-ridge-clash.webp)

*Formations grounded on the rolling hillside slopes with fluttering 3-lappet gonfalons and clear northern-overcast horizon depth.*

---

## 3. Weather & Atmosphere Presets

Weather atmosphere (sky, fog range, and rain-gated cart-rut puddles) is kept orthogonal to the base visual style:

| `gritty_sunbreak` — Sunlit Break, Dry Ruts | `gritty_dark_iron` — Storm Mist & Rainwater Puddles |
| :---: | :---: |
| ![Sunbreak roadside with warm low shadows and dry cart ruts](images/08-weather-sunbreak-road.webp) | ![Dark iron stormy roadside with rainwater puddles reflecting the sky inside wheel ruts](images/10-weather-dark-iron-road.webp) |
| ![Sunbreak valley vista with clear distant horizon](images/09-weather-sunbreak-vista.webp) | ![Dark iron valley vista under low storm mist](images/11-weather-dark-iron-vista.webp) |

---

## 4. Battlefield Scale (1,000 & 5,000 Agents)

![1,000 agents across the valley pass](images/01-battle-valley-1k.webp)

*`gfx_bench_1k`: 1,000 agents exercising all 16 material classes (spearmen, mail-clad swordsmen, bannermen, heavy cavalry, 5 common-folk archetypes, and landscape props).*

![Close formation behind spears and 3-lappet gonfalons](images/12-scale-1k-banners.webp)

*Eye-level inside the 1,000-agent battle line looking past forged spearheads and woven heraldic banners toward the opposing ranks.*

| 5,000 Agents — Valley Pass | 5,000 Agents — Wide Overview |
| :---: | :---: |
| ![5,000 agents arrayed in the valley pass](images/13-scale-5k-pass.webp) | ![Wide sweeping view of 5,000 agents across the rolling hills and cart road](images/14-scale-5k-overview.webp) |

---

## 5. Materials, Weathered Faces, Banners & Common Folk

![Macro closeup of forged steel helm, 4-in-1 riveted chainmail, stitched diagonal wool twill, scarred plank shield, and 16x16 weathered face](images/15-materials-macro.webp)

*Macro material pass: brushed forged steel, 4-in-1 riveted mail links, diagonal wool twill with whip-stitched appliqué heraldry, iron-rimmed plank shields with battle scars, and a baked 16×16 weathered warrior face.*

| Infantry Lineup (Both Factions) | Heavy Cavalry & Horse Chamfrons |
| :---: | :---: |
| ![Infantry closeup across crimson and azure factions](images/16-infantry-closeup.webp) | ![Heavy cavalry riders with forged steel chamfrons, lances, and clear helm eye-line](images/17-cavalry-closeup.webp) |

![Sun-backlit translucent 3-lappet gonfalons and tapered cavalry lance pennons](images/18-banners-backlit.webp)

*Seam-continuous wind-animated 3-lappet gonfalons and two-segment cavalry lance pennons with backlit cloth translucency (`gritty_sunbreak`).*

| Five Common-Folk Archetypes | Cloth & Gear Detail |
| :---: | :---: |
| ![Beggar, thrall, farmer, craftsman, and peddler lined up on the cart road](images/19-common-folk-lineup.webp) | ![Closeup on farmer's braided straw hat, blacksmith's oiled leather apron and flax linen shirt, and peddler's broadcloth tunic](images/20-common-folk-detail.webp) |

*Left to right in the lineup: **beggar** (patched peat-ash burlap & hood), **thrall** (raw hemp sackcloth & iron collar), **farmer** (olive homespun wool, braided straw hat & pitchfork), **craftsman** (flax linen sleeves, oiled leather smith's apron, hammer & tongs), and **peddler** (forest-spruce broadcloth, wool shoulder-cloak & felt cap).*

---

## 6. Early Style Exploration

Before locking and deepening `gritty_lowfi`, five distinct art styles were prototyped side by side on the same infantry formation:

| Painted Diorama | Crisp Voxel |
| :---: | :---: |
| ![Early painted diorama candidate](images/21-explore-painted-diorama.webp) | ![Early crisp voxel candidate](images/22-explore-crisp-voxel.webp) |
| **Ink Banner** | **Heraldic Pastel** |
| ![Early ink banner candidate](images/23-explore-ink-banner.webp) | ![Early heraldic pastel candidate](images/24-explore-heraldic-pastel.webp) |

![Early Pass 1 gritty_lowfi before PBR metal, weathered faces, twill cloth, haze tuning, and rolling terrain](images/25-explore-gritty-pass1.webp)

*Pass 1 of `gritty_lowfi` (chosen direction) prior to adding GGX metallic steel & chainmail, the 16×16 weathered face atlas, twill cloth/banners, horizon-only fog, and rolling terrain.*

---

## 7. Hardware Performance Snapshot

Measured in release builds with 4× MSAA, 2048² shadows, and the default `+25%` LOD reach (`full <= 75 m`, `mid <= 200 m`):

### Laptop Integrated GPU — Intel Iris Xe (Tiger Lake GT2, i7-1185G7, Mesa 25.0.7, `1916×1041`)

Measured on the full 16-surface graphics stack (`gritty_lowfi`, pre-terrain flat quad; rolling terrain adds `+0.05 / +0.15 ms` on desktop GPU and awaits an updated iGPU re-check):

| Scenario | Detail | Frame p50 / p99 (fps) | GPU p50 / p99 | Peak Blocks |
| --- | --- | ---: | ---: | ---: |
| `gfx_bench_1k` (1,000 agents, all 16 surfaces) | `tiered` | **11.17 / 15.99 ms (89 / 63 fps)** | 10.81 / 15.70 ms | 21,401 |
| `gfx_bench_1k` (1,000 agents, all 16 surfaces) | `full` | **13.14 / 16.65 ms (76 / 60 fps)** | 12.81 / 16.38 ms | 22,670 |
| `crush_1k` (1,000 agents, live battle sim) | `tiered` | **10.19 / 15.20 ms (98 / 66 fps)** | 9.83 / 14.88 ms | 10,750 |

### Desktop GPU — NVIDIA GeForce RTX 3080 Ti (`1920×1080`, final rolling terrain)

| Scenario | Detail | Frame p50 / p99 (fps) | GPU p50 / p99 | Peak Blocks |
| --- | --- | ---: | ---: | ---: |
| `terrain_showcase` (407 agents, all 8 prop kinds) | `tiered` | **0.66 / 1.23 ms (1,516 / 814 fps)** | 0.73 / 1.00 ms | — |
| `gfx_bench_1k` (1,000 agents, all 16 surfaces) | `tiered` | **0.92 / 2.17 ms (1,083 / 461 fps)** | 0.93 / 1.40 ms | 21,511 |
| `gfx_bench_1k` (1,000 agents, all 16 surfaces) | `full` | **1.22 / 2.08 ms (822 / 481 fps)** | 1.21 / 1.52 ms | 22,795 |
| `gfx_bench_5k` (5,000 agents, all 16 surfaces) | `tiered` | **1.85 / 4.01 ms (540 / 250 fps)** | 2.05 / 2.92 ms | 66,311 |
