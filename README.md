# gearathon-pack

Resource packs for the Gearathon DiamondFire plot. The plot's `event.Join` sends one of these by its raw link; each
file is named by the first 10 characters of its SHA-1, so every version has its own URL and clients never keep a
stale cached copy.

Built from [3fod/Gearathon](https://github.com/3fod/Gearathon) (private) with `rp/build.py`. Don't edit files here by
hand: rebuild, add the new zip, and point the plot at it (see `updates/wilderness.md` section 3.2 in that repo).

| File | SHA-1 | Notes |
|---|---|---|
| `gearathon-rp-e2ef22208f.zip` | `e2ef22208f63a90bacbc7ece02ea5dd9a12dbed1` | 2026-11-08: mesa sand streaks on the real ground only, much scarcer; adds `textures/effect/height.png` |
| `gearathon-rp-98a19d97e4.zip` | `98a19d97e4a3672278d740aa8a4812c2933de4d1` | 2026-11-08: mesa sand: always-on sparse lines; heat shimmer toned down |
| `gearathon-rp-eed04aeebe.zip` | `eed04aeebe2473e820ed0ba427ecc3c48b6cb0e0` | 2026-11-08: mesa sand: fainter, thinner, pointed wisps of varied length, a bit slower; blight: perlin ground fog |
| `gearathon-rp-0f7546b8fc.zip` | `0f7546b8fc00031039d776735745fb7b166f01ec` | 2026-11-08: blight ground fog: faint, settles in hollows, soft top, near only (fixes the wash-out in eed04aeebe) |
| `gearathon-rp-9edf837eff.zip` | `9edf837eff6ff0eb4832f6afd0795a0a8889b762` | 2026-11-08: blight ground fog: recalibrated to be visible (~30% flat, ~50% hollows, lighter tint) |
| `gearathon-rp-09886eb6ad.zip` | `09886eb6ad06dfea1dae9aafcd3a299f3415d9de` | 2026-11-08: blight ground fog: haze-coloured murk (no spotlight look), soft edges at steps, thinner layer |
| `gearathon-rp-4fa7788389.zip` | `4fa77883890fff134de04c2edcb957f3a2cb25a7` | 2026-11-08: TEST: blight ground fog pixels 1/4 block (revert to 09886eb6ad if it looks bad) |
| `gearathon-rp-78fb6c585b.zip` | `78fb6c585bcd26745e84e0f90325863d7e162c8a` | 2026-11-08: tumbleweed redo (1.5-block twig ball + invisible carrier), probe check tolerances, chunkier blight fog pixels kept |
| `gearathon-rp-05b78beb96.zip` | `05b78beb9619ed8e767448f67f706a7c3c8e68c7` | 2026-11-08: foliage in our own style: leaf fringes and tufts (purple pale oak), dead bush bones, sand pebbles |
| `gearathon-rp-98d57ac380.zip` | `98d57ac3808554000f6717a4369a7d8bc3fe3ae4` | 2026-11-08: pixel clouds, Bare Skies style sky, our sun and moon, low border fog |
| `gearathon-rp-28a0da767f.zip` | `28a0da767f5514f675215fd4af322962449094cc` | 2026-11-08: higher clouds, darker nights, moon fix |
| `gearathon-rp-5bff49fb8c.zip` | `5bff49fb8cf53071703379d71a30c1755a2f2ef4` | 2026-11-08: foliage batch 2, softer clouds |
| `gearathon-rp-b4e832cd9e.zip` | `b4e832cd9e33a01ad22e713f6dc65b6af108fa49` | 2026-11-08: plains bugs: ladybugs, beetles, moths, gnats |
| `gearathon-rp-5dc8696359.zip` | `5dc869635957287d4d57ae549239fae9c77b8c3c` | 2026-11-08: Goose's Foliage (MIT), steady fog tint, continuous night fade |
| `gearathon-rp-43ea73895f.zip` | `43ea73895f338dec4452667f50c05ce63a61a73e` | 2026-11-08: without Goose's lily pads, cacti and dead bush plants |
| `gearathon-rp-60d026151f.zip` | `60d026151fe218ad44bd348f3fd871a4c0899ef9` | 2026-11-08: chunkier 1.5-block tumbleweed |
| `gearathon-rp-abed12dfdd.zip` | `abed12dfdd3cc074bccb52c6db198c41792e22c7` | 2026-11-15: caves rework: new mesa/frost plant art, cave-aware post effect |
| `gearathon-rp-60bbdcb0b4.zip` | `60bbdcb0b4ecff1aec32f58cdeac92e909a8bc10` | 2026-11-18: terrain v11, v11 caves (forest grotto, fossil canyons, overgrown mines, blight blend), cave-aware effects |
| `gearathon-rp-e3d57d2e96.zip` | `e3d57d2e9624aab9ebd2981ca286f3cfafd817fa` | 2026-11-23: terrain v19, HUD round 4: held-name fade fix, backpack slot under the hotbar, stripped inventory screen |
| `gearathon-rp-f1baf78da9.zip` | `f1baf78da906fb00191b16e0f048ef9d38e4d182` | 2026-11-23: terrain v19, Round 5: inventory tray, icons, model moved; loadout; rarity; pickup flight |
| `gearathon-rp-d87bbfd597.zip` | `d87bbfd5975bea865d57f28b49ff8bab0ad97f35` | 2026-11-23: terrain v19, Round 6: no dialogs, custom clicks, spinning picture, model opens loadout |
| `gearathon-rp-8d79c45d57.zip` | `8d79c45d57119524b857afa22a980bbfadd7636f` | 2026-11-23: terrain v19, Round 7: hints fit, slower spin, rarity tooltips, details colours |
| `gearathon-rp-2e909a6026.zip` | `2e909a6026906c07033918b42bcca631feef25d4` | 2026-11-23: terrain v19, Fix: text near the bottom stretched into long lines |
| `gearathon-rp-1ef674f289.zip` | `1ef674f289ca553610eef4960cdcdef8bf553ab4` | 2026-11-23: terrain v19, Fix: chat error box stretched into a line |
| `gearathon-rp-f0bfc32cf7.zip` | `f0bfc32cf7ce74c53ec89facb5043978a2679e31` | 2026-11-23: terrain v19, Minimap top right; effects moved left of it |
| `gearathon-rp-7b8df29530.zip` | `7b8df2953092b7b82022624d4b3d24758182eca5` | 2026-11-23: terrain v19, Fix: HUD font broke (5 px dots shorter than their ascent) |
| `gearathon-rp-8e2fd0bf94.zip` | `8e2fd0bf9494df6e1161f238ee5d31f62d0b679f` | 2026-11-23: terrain v19, Minimap: 4 chunks, 72 px, smooth, no gaps |
| `gearathon-rp-c7acd62381.zip` | `c7acd62381f082dae2e78b9c1f787d2a80db1fc5` | 2026-11-23: terrain v19, Minimap: no seams between tiles |
| `gearathon-rp-1ccf44c6a7.zip` | `1ccf44c6a7754bf47b2457476d79a119c3afee87` | 2026-11-23: terrain v19, Effects in the inventory: cards with a bar and the time left |
| `gearathon-rp-2cfa812d0b.zip` | `2cfa812d0bf02640cc15d4c3962ce36329cc0cde` | 2026-11-23: terrain v19, Effects list across the top; underground minimap |
| `gearathon-rp-7c22248043.zip` | `7c2224804323a5e684597848dfa7e7db286a1d55` | 2026-11-23: terrain v19, Effects back to the game's list, restyled; steadier place titles |
| `gearathon-rp-4fbf7989bd.zip` | `4fbf7989bd4939f164c3b9d097349d557b76851b` | 2026-11-23: terrain v19, Weapon slots: hotbar 1-2 crimson |
| `gearathon-rp-550c0edbd5.zip` | `550c0edbd5480006cef2d239ecc61cdbf112a61f` | 2026-11-23: terrain v19, Forging @forge test: furnace, bellows pump frames, striker, tongs (gearathon:forge/*) |
| `gearathon-rp-f1342b59ac.zip` | `f1342b59ac02f44ffbf745ce16161d46d3e108cc` | 2026-11-23: terrain v19, Forge vanilla pass: furnace + bellows restyled, striker turned in hand, tongs z-fighting fixed |
| `gearathon-rp-050c773018.zip` | `050c773018b8e5cff93750d1fc2e89d19eaf6189` | 2026-11-23: terrain v19, Forge lighting: furnace states (empty/loaded/smoulder/lit), tongs reach/open frames |
| `gearathon-rp-068bde5338.zip` | `068bde53381cbab2f3d3131c9d587ef1197a80dd` | 2026-11-23: terrain v19, Forge lighting polish: custom sounds, tool frames without bob, fire flicker |
| `gearathon-rp-5c7a228b34.zip` | `5c7a228b34b024262b444c8d2f3b7e5df577ff66` | 2026-11-24: terrain v19, forge working body: skin shader |
| `gearathon-rp-89bd1add75.zip` | `89bd1add756c2d0740ef9477f1a437d82fed7894` | 2026-11-24: terrain v19, Forge working body round 2 + backpack round 8 + minimap custom block colours |
| `gearathon-rp-40fb206829.zip` | `40fb206829233053eb012640daeb53983e55ef8e` | 2026-11-24: terrain v19, Forge fuel gauge: gauge font, text shader distance fade |
| `gearathon-rp-60a9301a4a.zip` | `60a9301a4a9c43a2f8432e586853264d2f2407d0` | 2026-11-24: terrain v19, Forge round 3: gauge font fix (ascent <= height), forearms |
| `gearathon-rp-bb8b7d3204.zip` | `bb8b7d32047473f3339066d94a61ad12571f4ff7` | 2026-11-24: terrain v19, Forge round 4: HUD fuel panel and top fuel bar, gauge orbit |
| `gearathon-rp-a675a77118.zip` | `a675a77118cb2299b309ff756fd21894fcb7b1d0` | 2026-11-24: terrain v19, Forge round 5: body lit by sky only, gauge fade 6-7 blocks |
| `gearathon-rp-27e5379caf.zip` | `27e5379cafd44c6b1c6a2668382e3499497b50aa` | 2026-11-25: terrain v19, Viewmodel stage 1: gearathon:vm_sword (skin arms rebuilt by entity.vsh) + Test 1 clock bands |
| `gearathon-rp-d113d831b0.zip` | `d113d831b0c5bb7788a4b52c65fdc2c0de869fd8` | 2026-11-25: terrain v19, Viewmodel stage 1b: arms at vanilla's first-person arm pose |
| `gearathon-rp-8f0fb7b04f.zip` | `8f0fb7b04f011136f61c5c303ef30f8ff0e61bb2` | 2026-11-25: terrain v19, Viewmodel stage 1b: vanilla first-person arm pose; viewmodel keeps off the probe strip |
| `gearathon-rp-db4e379cce.zip` | `db4e379cce6d1ecdda89c4c81000a9610e8e6344` | 2026-11-25: terrain v19, Viewmodel round 1c (probe investigation) |
| `gearathon-rp-a92f1df9c3.zip` | `a92f1df9c35a0d222c392a58663cf74c600440d3` | 2026-11-25: terrain v19, Viewmodel stage 2: sword in the model, 3-hit Epic Fight style combo |
| `gearathon-rp-04bb53ef1a.zip` | `04bb53ef1ad1e243f789188cf4bd03ecd5cbad7b` | 2026-11-25: terrain v19, Viewmodel stage 2b: ready stance, higher lunging swings |
| `gearathon-rp-9cfc4a463d.zip` | `9cfc4a463dc632d27aa8f50fb27dd0231ea5d3f0` | 2026-11-25: terrain v19, Viewmodel stage 2c: bigger overhead, centred chop, backhand on screen |
| `gearathon-rp-b9b2d45528.zip` | `b9b2d45528ddb9daead9a19cfa700b3ef8570f3f` | 2026-11-25: terrain v19, Viewmodel stage 2d: overhead top eased back |
| `gearathon-rp-7a18eced21.zip` | `7a18eced2116e31a1d1faca80e86deba7bf6b2da` | 2026-11-25: terrain v19, Combat body (stage 3) sword model; viewmodel without vanilla swing |
| `gearathon-rp-3e13b2cb1f.zip` | `3e13b2cb1f6cfeb45d84a6b3ce0be568e4a445ca` | 2026-11-25: terrain v19, Combat animation round 2: cleaner first-person combo with a wrist track |
| `gearathon-rp-e9a80c28ee.zip` | `e9a80c28eef091740995c4f344140ec06573ece7` | 2026-11-25: terrain v19, Combat body follows you (stage 3); viewmodel item empty in third person; first-person round 2 tuning |
| `gearathon-rp-c7bccfd99f.zip` | `c7bccfd99f013c1e822628b1b2f791da45234aa4` | 2026-11-25: terrain v19, The plot's world origin found by the shaders (probe tint + strip cells, minimap fine bits) |
| `gearathon-rp-71bb1b568d.zip` | `71bb1b568d4ab8b792d1dd3f74ab1d1d63d43913` | 2026-11-29: terrain v19, Underwater overlay transparent: the probe strip stays readable in water (no purple border fog while swimming) |
| `gearathon-rp-cdaca3bfb1.zip` | `cdaca3bfb1f7bba5fe4fb48cbf527c471702ca02` | 2026-11-29: terrain v19, Clouds: old sky back over the map (fixed shift for the plot move) |
| `gearathon-rp-63fbb3e2aa.zip` | `63fbb3e2aa299a6b6c4da01399429eedee398077` | 2026-11-29: terrain v19, Clouds: shift uses the MEGA plot origin |
| `gearathon-rp-f289b31c30.zip` | `f289b31c307945f5a0577d39f9c8140a46daf880` | 2026-11-29: terrain v19, Clouds back to the 8 Nov sky.fsh (shift reverted, Hobmoves: sky wobbled) |
| `gearathon-rp-cb7edc8f8f.zip` | `cb7edc8f8f232c77fcdf232f891a2e8b05405c59` | 2026-11-29: terrain v19, Shifted clouds back + sky direction measured from the bobbed eye (Hobmoves: view bobbing wobble) |
| `gearathon-rp-268ae2b6fa.zip` | `268ae2b6fa6f2085389fbb3fe38a7caa83236681` | 2026-12-01: terrain v19, Smelting: bloom/raw/giant ore art, bloom cooling, Craftsman pass (Pull/Load/Pump) |
| `gearathon-rp-c65fa41dfe.zip` | `c65fa41dfeab006ae18b57df980ff8d8249771b6` | 2026-12-01: terrain v19, Smelting-fixes pack moved back from the temporary host Hobmoves/df-packs (same content as 344f5642c3) |
| `gearathon-rp-de7c4f6599.zip` | `de7c4f6599f92c98f63dd3d8957de90706c9f274` | 2026-12-01: terrain v19 |
| `gearathon-rp-93e719835a.zip` | `93e719835ac73a8da68eb73a8229f384157d83cf` | 2026-12-01: terrain v19, smelting round 2: quality gauge, smelt picker, Space to leave |
| `gearathon-rp-6e6139898c.zip` | `6e6139898c1cc39c67b3c6702cf62f93e0dc1f71` | 2026-12-01: terrain v19, loading screen |
| `gearathon-rp-f1acc89d1e.zip` | `f1acc89d1ee23de3188431c0ec22e32b480d573e` | 2026-12-01: terrain v19, loading screen: short flames, smoke, probe after the move |
| `gearathon-rp-a6aabdc3be.zip` | `a6aabdc3be5942bd1ffb630a20b6ba24e149494d` | 2026-12-01: terrain v19, Loading screen: no fire, glow from below, light wind-blown smoke, embers streaking left |
| `gearathon-rp-c2db8630ec.zip` | `c2db8630ec6f24098cbfa81a198d12afc9e85163` | 2026-12-02: terrain v19, Anvil + bloom set (7 stages hot/cold, spot, ring) in the forge models |
| `gearathon-rp-31395b1afa.zip` | `31395b1afa08218f7ee68d7d6075429f47fce866` | 2026-12-02: terrain v19, Step 3 anvil: plot logic, bars, VFX models, sounds |
| `gearathon-rp-085248eeb0.zip` | `085248eeb048024193d3b63ef4978cdf63dd4d28` | 2026-12-02: terrain v19, Anvil rings round 3: flat rhythm rings, quick bloom reheat |
| `gearathon-rp-a5a45bd3e0.zip` | `a5a45bd3e0f360681c3e67753816d4123bd15f26` | 2026-12-02: terrain v19, Anvil round 4: pixel-art ring glyph |
| `gearathon-rp-cdcdad45cb.zip` | `cdcdad45cb1acc290b11113514feeefbd3799706` | 2026-12-02: terrain v19, Perf pass: cheaper biome post effect (textureLod in branches, fog/gust skips), volcanic glow at 480x270 |
| `gearathon-rp-fc659138aa.zip` | `fc659138aaea5800db59942146ca2bbbd536c470` | 2026-12-03: terrain v19, Perf pass 2: half-res fog, cave glow and gust mask |
| `gearathon-rp-e4b0276eec.zip` | `e4b0276eecc8bb9e516cde2c61f2793637d19a01` | 2026-12-03: terrain v19, Settings menu: graphics quality Low/Medium/High and fog on/off (6 post effect variants) |
| `gearathon-rp-6e8d590dfe.zip` | `6e8d590dfe4b30cb4ea3a3a9dea49b98109e9c6d` | 2026-12-10: terrain v19, Forging step 4: SHAPE/HAMMER cards, blade menu, shaping; terrain v19 (out/ rebuilt without trees, minimap from the v19 pack) |
| `gearathon-rp-bfa1982f9f.zip` | `bfa1982f9fcff5b953c12a098f0dd5695ec20e4f` | 2026-12-10: terrain v19, Forging step 4 round 3: shaping camera, AnvTap moves, blade stage models |
