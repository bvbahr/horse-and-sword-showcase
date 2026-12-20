# horse-and-sword — Showcase

Visual showcase, screenshots, and art-direction galleries for [**horse-and-sword**](https://github.com/bvbahr/horse-and-sword) — a co-op campaign-map and real-time-battle game built around instanced rigid-block art so thousands of soldiers, settlements, and props stay fast to render even on integrated laptop GPUs.

Screenshots and visual studies live in this repository rather than in the main code repo to keep development clones lightweight.

---

## Highlights (`gritty_lowfi` on `main`)

![1,000 soldiers and cavalry arrayed across a rolling northern valley](art-style-sketches/images/01-battle-valley-1k.webp)

*1,000 soldiers, heavy cavalry, banners, and common folk across a rolling valley with an S-curving cart road (`gritty_lowfi`, 1920×1080, 4× MSAA, 2048² PCF shadows).*

### Battlefield Scale, Terrain & Weather

| 5,000-Agent Valley Pass | Cart Road, Dry-Stone Wall & Woodland |
| :---: | :---: |
| ![5,000 soldiers and riders arrayed through the valley pass](art-style-sketches/images/13-scale-5k-pass.webp) | ![Dry rutted cart road, dry-stone wall, birch and oak trees, split-rail fence, and common folk](art-style-sketches/images/02-roadside-overcast.webp) |
| **`gritty_sunbreak` — Warm Low Sun, Dry Ruts** | **`gritty_dark_iron` — Storm Mist & Rut Puddles** |
| ![Sunbreak roadside with warm low shadows and dry cart ruts](art-style-sketches/images/08-weather-sunbreak-road.webp) | ![Dark iron stormy roadside with rainwater puddles reflecting the sky inside wheel ruts](art-style-sketches/images/10-weather-dark-iron-road.webp) |

*Explore 10 curated shots in [**Battlefield, Terrain & Weather**](battlefield-and-terrain.md).*

### Soldiers, Heraldry & Combat

| PBR Forged Steel, Riveted Mail & Weathered Face | Woven Formation Standard (`Surface.Standard`) |
| :---: | :---: |
| ![Macro view of forged steel helm, riveted 4-in-1 chainmail, stitched twill tabard, scarred shield, and 16x16 weathered face](art-style-sketches/images/15-materials-macro.webp) | ![Woven heraldic formation standard flying over a block of swordsmen](images/soldiers-and-combat/01-formation-standard.webp) |
| **Co-op Captain Avatars & Formation Ranks** | **Directional Sword & Shield Combat Poses** |
| ![Four seated player captains with distinct cloaks, crests, and trim standing before their line](images/soldiers-and-combat/03-four-captains.webp) | ![Swordsmen demonstrating directional wind-up, strike, landing, guard, and rest poses](images/soldiers-and-combat/04-blow-poses-sword.webp) |

*Explore 10 curated shots in [**Soldiers, Heraldry & Combat**](soldiers-and-combat.md).*

### Diverse Faces & Common Folk

| Non-Gruff Medieval Ensemble Beside a Warrior | Five Common-Folk Archetypes |
| :---: | :---: |
| ![Woman, youth, tavern bard, elder, noble lady, tonsured monk, and warrior lined up side by side](images/faces-and-folk/01-ensemble-lowfi.webp) | ![Five common-folk archetypes: beggar, thrall, farmer, craftsman, and peddler](art-style-sketches/images/19-common-folk-lineup.webp) |
| **Women's Headwear (Bare Hair, Kerchief, Wimple)** | **Tavern Bards & Townsmen** |
| ![Six townswomen showing bare hair, linen kerchiefs, and pleated wimples](images/faces-and-folk/02-women-headwear-lowfi.webp) | ![Tavern bards with lutes and feathered caps beside townsmen](images/faces-and-folk/03-bards-townsmen-lowfi.webp) |

*Explore 11 curated shots in [**Faces & Common Folk**](faces-and-folk.md).*

### Medieval Buildings & Settlements

| Rural Hamlet (Cottage, Well & Hearth-Lit Tavern) | Market Town (Jettied Townhouses & Slate Town Hall) |
| :---: | :---: |
| ![Rural hamlet with thatched cottage, stone well, and warm hearth-lit tavern longhouse](images/buildings-and-settlements/01-hamlet.webp) | ![Market town with jettied half-timber townhouses, market stalls, and slate-roofed civic hall](images/buildings-and-settlements/02-market-town.webp) |
| **War Camp & Striped Command Pavilion** | **Stone Gatehouse, Curtain Wall & Watchtower** |
| ![War camp with ridged striped command pavilion, guy-roped tents, lean-to, and campfire hearth](images/buildings-and-settlements/03-war-camp.webp) | ![Dressed ashlar stone gatehouse with battlements and portcullis beside a timber watchtower](images/buildings-and-settlements/06-fortifications.webp) |

*Explore 11 curated shots in [**Buildings & Settlements**](buildings-and-settlements.md).*

---

## Category Galleries

| Gallery | Shots | What It Covers |
| --- | :---: | --- |
| [**Battlefield, Terrain & Weather**](battlefield-and-terrain.md) | 10 | Rolling valley terrain, S-curving cart lane, woodland props, ridge clashes, 1,000–5,000-agent scale, flat-prototype comparison, and orthogonal weather presets (`gritty_lowfi`, `gritty_sunbreak`, `gritty_dark_iron`). |
| [**Soldiers, Heraldry & Combat**](soldiers-and-combat.md) | 10 | Forged steel & 4-in-1 riveted chainmail PBR macro, infantry & heavy cavalry closeups, backlit gonfalons, woven formation standards, seated co-op captain avatars, and directional sword/spear melee blow poses. |
| [**Faces & Common Folk**](faces-and-folk.md) | 11 | Extensible 70-tile 2D face atlas (`GL_R8UI`), named `face_groups`, women's headwear, tavern bards, youths, elders, nobles & tonsured monks, `Surface.Hair` rear silhouettes, mixed civilians, and 5 common-folk archetypes. |
| [**Buildings & Settlements**](buildings-and-settlements.md) | 11 | Five-tier medieval settlement spectrum (war camp, raider lair, rural hamlet, market town, fortifications), pitched slab roofs (38° lowland vs 50° northern), `roll_deg` rotation, and 7 architectural surfaces (`Plaster` through `Ember`). |
| [**Early Art Style Sketches (Archive)**](art-style-sketches/README.md) | 25 | Full archive of the initial 5-style exploration (`painted_diorama`, `crisp_voxel`, `ink_banner`, `heraldic_pastel`, Pass 1 `gritty_lowfi`), terrain/haze progression, and early hardware benchmarks. |

---

## Rendering Pipeline & Performance Snapshot

Everything is drawn from instanced rigid blocks over an OpenGL 3.3 pipeline (`2048²` 9-tap PCF shadows, 4× MSAA MRT G-buffer, Cook-Torrance GGX PBR + procedural sky/horizon/ground IBL, 25 procedural surface classes, 3 LOD tiers, per-roster instance sizing):

| Scenario | Hardware (`1920×1080`, 4× MSAA, `gritty_lowfi`, tiered) | Frame p50 / p99 | Peak Blocks |
| --- | --- | ---: | ---: |
| `building_grammar` (89 agents, all 5 settlement tiers) | RTX 3080 Ti | **1.03 / 1.72 ms** (973 / 583 fps) | 1,971 |
| `render_gate_melee` (1,000 agents, live battle + standards + blow poses) | RTX 3080 Ti | **0.96 / 1.84 ms** (1,041 / 544 fps) | 12,746 |
| `render_bench` (5,000 soldiers) | RTX 3080 Ti | **0.94 / 1.60 ms** (1,066 / 624 fps) | 41,006 |
| `gfx_bench_5k` (5,000 agents incl. pavilions & props) | RTX 3080 Ti | **1.53 / 2.51 ms** (655 / 399 fps) | 66,391 |
| `gfx_bench_1k` (1,000 agents, 16 surfaces, `1916×1041`) | Intel Iris Xe iGPU | **11.17 / 15.99 ms** (89 / 63 fps) | 21,401 |

---

## License

All images and documentation in this repository are licensed under [CC-BY-SA-4.0](LICENSES/CC-BY-SA-4.0.txt), matching the art and content license of [horse-and-sword](https://github.com/bvbahr/horse-and-sword).
