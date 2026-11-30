# Primordial Paradox: Muse Ember hackathon repository

This repository holds the work for the Meta Global AI Developer Hackathon 2026 (Muse Ember scope). You can review it commit by commit.

It is a local history of the game Primordial Paradox. It is a GameMaker NES style RPG with a bullet-hell dodge and talk-for-mercy battles.

The original project README is kept as `README-PROJECT.md`. The main repository is github.com/NayilRArana/primordial-paradox.

## Hackathon scope

* **Event and credit.** Meta Global AI Developer Hackathon 2026, Muse Ember scope. The Muse Ember credit is 10 USD (stated by the project owner; not recorded in the repo).

* **Window.** Work in this history starts on 2026-11-28. Earlier Muse Ember edits tagged 2026-11-25 and 2026-11-26 (balance, TALK and dialogue changes with `.bak-20261125-ember` and `.bak-20261126-ember2` backups, described in `knowledge/ember_sweep_2026-11-25/CHANGES.md`) are inside the first commit, which is the baseline tree.

* **How to review.** The first commit (`7ad37c6`) is the baseline. The next commits are one per lane: ai-cache, credits, tests-tools, police, saves, calm-world-pedestrians, morality-equipment-gun, patterns, dialogue, other, and gitignore and housekeeping. Review with `git diff 7ad37c6..HEAD` or one commit at a time. Commit author dates are all 2026-11-30, so they record when the history was assembled, not when each edit was made.

* **Plan and logs.** The plan is `knowledge/POLISH-PLAN-2026-11-28.md`. Each lane's Muse Ember calls, with what was adopted and rejected, are in `knowledge/polish_ember_log_*.md`. Node routing is `knowledge/NODE-ROUTING-2026-11-30.md`; credits and models are in `data/credits.json` and `knowledge/MODELS-USED.md`.



## Muse Ember usage and trace

The full account of Muse Ember usage is in [knowledge/EMBER-USAGE-TRACE.md](knowledge/EMBER-USAGE-TRACE.md), with the per call detail, and the short version is in [knowledge/EMBER-TRACE-SUMMARY.md](knowledge/EMBER-TRACE-SUMMARY.md). Ember-only spend since the competition start (2026-11-28, UTC, as logged): 2777 live muse-ember-1.0 calls, 1,192,899 prompt tokens (74,892 cached) and 2,214,969 completion tokens, which is 1.2196 USD at list price against the 10 USD cap, leaving 8.7804 USD by that count. That is logged tokens times list price, not the Meta dashboard balance, and failed calls are not logged, so the true figure can only be higher. Spend by other Meta models (Spark, Image, sam) and Ember use before 2026-11-28 is listed separately in the summary and is not counted against the cap.

Two older figures exist today. `knowledge/META-SPEND.md` (generated 2026-11-26) records 103 live Muse Ember calls costing 0.0304 USD at list price up to that date. `knowledge/ember_sweep_2026-11-25/ember_usage_ledger.jsonl` is the per call ledger of the 2026-11-25 sweep.

Calls from 2026-11-28 onward are logged lane by lane in the `knowledge/polish_ember_log_*.md` files.

What Muse Ember did in this repository: drafted dialogue and attack pattern ideas, wrote pedestrian, police and substance copy, critiqued the offline TALK scoring rules, and scored sprite candidates and gameplay screenshots by vision. A person or Claude chose and edited what it drafted.

## The game

Primordial Paradox is a retro role playing game in the style of the 8-bit NES. It is built in GameMaker (LTS2026 runtime) at 256 by 240 pixels.

Greek gods are reincarnated in modern England. A hurricane batters Southampton's Town Quay.

Percy (Poseidon reborn) and Captain Morgan are possessed and are causing it. Zander (Zeus), Konrad (Kronos) and Hadrian (Hades) have to stop them.

The opening is set in "SOUTHAMPTON, ENGLAND. OCTOBER 2027." (`data/intro_text.json`). The project starts on the map `ship_small` (`data/project.json`).

A fight is a bullet-hell dodge plus a conversation. The battle menu has five commands (`game/scripts/pp_battle_commands/pp_battle_commands.gml`): FIGHT, POWER, TALK, SPARE and ITEM.

You end a fight in one of two ways:

* TALK to the enemy and answer well to fill its MERCY meter (a measure of forgiveness), then SPARE it.
* Take its HP to zero. It is then recorded as a kill, and kills change the rest of the game (see "Game systems").

Controls (from the project's earlier README, `README-PROJECT.md` in the ember repo):

- Arrow keys move
- Z confirms
- X cancels
- Enter starts and sends in the TALK box
- Hold X to skip the credits

The intro crawl can be read three times faster by holding Z (noted in `arananet/manager/STATE.md` of the author's workspace, not re-checked in code here).

Python is tooling only. It covers data gates, art and music pipelines, the test suite and the build scripts.

The game itself is GML plus JSON data in `data/`, mirrored into the game's datafiles folder by `tools/sync_data.py`.

## Game systems

Each item below names the file that holds it and the test that pins it. "Built" means it is in the source. The author's notes record which of these have been compiled into a build and which have only been tested headlessly (see "Known failing tests and unverified areas").

* **Battle commands and TALK mercy.** You get FIGHT, POWER, TALK, SPARE, ITEM. TALK is typed text. It is judged for kindness and hostility. Tab offers suggestions. Repeated lines are refused. An insult shakes the screen. The MERCY bar eases up and shows a number (`knowledge/MERCY-V2-PROGRESS-2026-11-28.md`).

An offline keyword judge covers play with no network (`data/talk_offline.json`, `tests/test_talk_offline.py`). The live path goes through `tools/ai_bridge.py`. Muse Ember critiqued the offline scoring rules. It listed five exploits (negation gaming, kindness stacking and others) in `knowledge/polish_ember_log_mercy.md`.

* **Percy's patterns by mercy band.** Percy has three mercy bands starting at 0, 34 and 67 percent (`mercy_bands` in `data/enemies/all.json`). Speed multiplier rises per band and is capped at 1.3. The effect power rises 1, 2, 3.

His three patterns are Tide Breaker (`percy_rain`), The Tide Turns (`percy_wall`) and The Whole Sea (`percy_fan`). Each rename themselves per band (for example STORM ANSWERS, THE DEEP CALLS, ABYSSAL CROWN). Each flash a 30 step telegraph before any strike. They never keep more than 4 hazards alive (`tests/test_percy_godly.py`, `tools/gen_percy_patterns.py`, `tools/sim_attack_fairness.py`). The author's notes record the owner calling the redone attacks "pretty good".

* **Morality and kill tiers.** `data/project.json` sets `kill_tiers` [1, 3, 6] and four route labels: undecided, mercy, blooded, genocide. The kill tier (0 to 3) is read by dialogue, Percy's variants, the corruption table and the heat system. `tests/test_morality.py` checks that Percy has a variant per tier (plus a pleading one for a pacifist). It also checks that every regular enemy has three fear tiers of intro and TALK lines.

* **Fear.** As kills rise, regular enemies grow afraid. You see this in dialogue variants plus the Frightened and Terrified statuses (`data/status_effects.json`, which holds 22 status effects in total).

* **Sky Splitter unlock.** The power `sky_splitter` is locked behind the flag `all_encounters_killed`. This flag is set when every counted encounter has a `kill_<id>` flag and nothing was spared. It has power 20 against Percy's 40 hp, so it matters but is not an instant kill (`tests/test_morality.py`).

A Kirin variant (`sky_splitter_kirin`, power 22, damage cap 30) plays a lightning dragon effect. Its two sound cues are built by `tools/sfx.py` (`tests/test_kirin_calm_equip.py`).

* **Equipment.** An equipment menu lets the player equip owned weapons. Items carry `own_flag` and `equip_flag`. Dad's Good Knife is the default weapon. Master Bolt is owned from kill tier 2 (`own_kill_tier` in `data/items.json`). It is the weapon both Sky Splitter powers require.

Static Jab is Zander's own base lightning power (it replaced a borrowed Tide Step). Tide Step belongs to Percy (`tests/test_corruption.py`).

* **Flintlock ring reticle.** Percy's Flintlock is a weapon with the `reticle` action. It is taken from Percy only on the kill routes. It has 3 shots, a shrinking ring you stop over a centre ring, a critical on a near perfect overlap (9 damage against 1 to 6 normally) and an automatic miss if the ring shrinks away (`data/items.json`, `tests/test_gun.py`, which reads the ring constants out of the GML).

The first version was a sweeping bar. The ring replaced it on 2026-12-01. The knife still uses the bar.

* **Corruption scaling.** The player's weapon and power damage are multiplied by the kill tier. Weapon is x1.0, 1.15, 1.3, 1.5 and power is x1.0, 1.2, 1.4, 1.7. It is capped at 18, 24 and 30 for weapon, power and Kirin.

It never scales enemies. Tier 0 (spare route) is always x1.0 (`data/project.json`, `tests/test_corruption.py`). Flavour lines mark each tier rise.

* **Three save slots and save stars.** `pp_save_01.json` stays the original file (slot 1). Slots 2 and 3 were added. There is a slot picker on the title, a save written before the credits on the kill route, and three save stars (quay start, bridge approach, ship deck) that save and heal (`tests/test_save_slots.py`, `tests/test_save.py`).

The env var `PP_LOAD_SLOT=<1..3>` continues a slot automatically for scripted play (`game/scripts/pp_title/pp_title.gml`).

* **Calm world after all kills.** Once `all_encounters_killed` is set, the quay switches to a calm map. The storm HUD and weather go off. The Morgan and Percy navy set dressing is removed. Pedestrians appear instead of encounters (`tests/test_calm_world.py`, `tests/test_kirin_calm_equip.py`). The Percy route is left untouched.

* **Pedestrians.** There are 22 pedestrian types on the quay (`tools/ped_roster.py`, written with Muse Ember in `knowledge/polish_ember_log_calm.md`). They include students, a chip shop owner, a pub landlord, a Pompey fan lost in the wrong city, the WI lady and so on.

Each has hp, an attack pattern, an element and a signature status. Each reacts with fear by kill tier. The author's notes put 8 pedestrian markers on the map.

* **Switchable comic substances and the dealer.** Eight comic, fictional items are flagged `substance` in `data/items.json`. A dealer called Bargate Seagull Steve (shop name Quay Side Oddities) sells them. The whole feature is controlled by `substances_enabled` in `data/project.json` (currently `true`; `tests/test_calm_world.py` checks that the switch gates items, dealer and shop).

Muse Ember's own safety critique in `knowledge/polish_ember_log_calm.md` recommended renaming several of them away from drug references. The items are still there behind the switch. A Gemini review of the dealer copy was attempted and failed (see the logs), so the content decision is open.

* **Police heat.** Kills earn stars (thresholds 1, 2, 4, 7, 10 kills). Heat runs 0 to 5. It loses one level per 3600 calm steps. It applies on 5 maps (the quay, the high street and the Wessex Lane and car park maps).

Roaming police patrol, chase (never faster than the hero) and start a fight on touch. Six police types map to heat (PCSO, Constable, Dog Unit, Armed Response, Riot Squad, and a Detective Inspector boss at heat 5), with 8 attack patterns (`tools/police_roster.py`, `tools/gen_police.py`, `tests/test_police.py`). It is in the source and was built on 2026-12-01.



## Concept art to NES sprite pipeline

Every pedestrian and other newly drawn character goes through the same stages.

Each stage is a script in `tools/`:

1. **Concept art from Muse Image.** `tools/ped_sprites_gen.py concepts` asks Muse Image, through `tools/meta_client.py`, for several candidates per character. It uses a short plain brief. `tools/meta_art.py` is the older single asset version. It also asks SAM 3.1 for a cut. It writes a silhouette only when the model answer carried a box.

2. **Our own NES palette quantiser.** `ped_sprites_gen.py build` cuts the white background. It runs a palette first k-means in RGB. K-means groups pixels by colour, then keeps the chosen groups. It snaps the result to the NES colours in `data/nes_palette.json`. It adds an outline ring. It enforces 3 colours per 8x8 tile. Then it writes a strip of three frames, idle0, idle1, hit, at 64x80 pixels. `tools/quantize_concept.py` is the scene level counterpart. It maps each 16x16 attribute area onto the scene palette set. That is the only mapping a NES picture chip can draw. `tools/sprite_pipe.py` is the earlier general pipeline. It does segment, downscale, quantise, per tile solver, sheet assembly.

3. **Ember vision scoring.** `ped_sprites_gen.py judge` builds a contact sheet per character. It asks Muse Ember, vision, to score each candidate from 1 to 10. It scores readability at small size, silhouette and retro look. A sample answer is in `knowledge/polish_ember_log_sprites.md`. It returned scores and a one line reason per candidate.

4. **Install and gate.** `ped_sprites_gen.py install` copies the best strip into `game/sprites_src/enemies/<id>_big.png` with a json sidecar. The validators `tools/nes_check.py`, `tools/palette_synergy.py` and `tools/nes_audit_all.py` are the legality gates. Their rules are not restated in the generator.

5. **Pedestrian sheets.** The calm quay has 22 pedestrian types, from `tools/ped_roster.py`. The author's state notes say each has its own 64x80 battle sheet made this way. They also say each has an overworld sheet of 30 frames, `ped_ow_v1`. The overworld sheet generator is not one of the scripts I read. So treat that second part as uncertain.

Every Muse Image and Muse Ember call made by the generator is appended to `knowledge/polish_ember_log_sprites.md`.

## OpenStreetMap to map pipeline

Only the tools below exist; nothing here claims a one click "OSM to finished level".

* `tools/osm_to_map.py` fetches OpenStreetMap data once per place through the Overpass API. The data is cached under `data/osm_cache/`. It classifies roads, buildings, water, parks, railways and quays, rasterises them onto a 16x16 tile grid at about 8 m per tile, simplifies to a Final Fantasy style layout and writes a Tiled JSON map and a 3x preview PNG in flat placeholder colours. Three places are configured: Westminster (Big Ben), Winchester High Street and Southampton Town Quay. The ODbL attribution is written into every output. Google Maps data is not used.
* The shipped levels are then **authored**, informed by that draft. `tools/make_quay_town.py` reads a hand edited layout file (`tools/quay_town_layout.txt`) that carries `osm` link lines pointing at OSM door tiles, and writes provenance to `data/maps/LEVEL-PROVENANCE.json`.
* The intro car park was rebuilt on 2026-11-29 from specific OSM elements. Those elements are the surface car park way, the entrance swing gate node, three bollard nodes and a tactile paving node, all listed with ids in `knowledge/ART-OSM-CARPARK-2026-11-29.md`. `tools/make_car_park.py` paints it with the existing Wessex court tile sheet. The downloaded elements are in `data/maps/osm/montefiore_parking_2026-11-29.json`.
* Raw OSM extracts used by the levels are kept in `data/maps/osm/`. The map ids in `data/maps/all.json` today are: ship_small, ship_cabin, southampton_town_quay, quay_dock_office, drive_m4_corridor, wessex_lane_montefiore, southampton_high_street, wessex_lane_montefiore_court, halls_car_park.



## Node roles

We spread the work over several model and compute nodes. No single credit pool could stall it (`knowledge/NODE-ROUTING-2026-11-30.md`):

| Node | What it did here | How |
| --- | --- | --- |
| Muse Ember (`muse-ember-1.0`) | Dialogue and pattern drafts, enemy and pedestrian copy, vision critique of sprites and screenshots | `tools/meta_client.py`, plain text numbered lists (JSON requests failed; its English is stiff, so a person or Claude chooses and edits) |
| Muse Image (`muse-image-1.0`) | Concept art for sprites | `tools/meta_client.py` image calls, then our quantiser |
| Gemini | An independent second opinion on text and design | `tools/ai_client.py` with `PP_AI_BACKEND=gemini`; it timed out, returned 503 or (on 2026-12-01) a quota error 429 on many attempts, so several lane reviews were never obtained |
| Kaggle | GPU notebooks for batch image candidates and segmentation | `tools/kaggle_r7.py`, `tools/kaggle/`; no log I read records a Kaggle run inside the Ember window, so treat its role there as available but unproven |
| Pine (cloud Linux sandbox) | The Python test suite, sharded | `tools/run_tests.py` drives it through a `pine_offload.py` that lives in the author's workspace, not in this repo |
| Claude | Coordinator: plans, reviews, integrates and writes what Ember cannot | |
| Hermes | A set of cheap worker agents the project used earlier; unavailable now (out of credits), so the Claude subagents did that work | |

**Routing rules**

We draft with Ember first.

We run tests on Pine, not locally.

We batch art through Muse Image or Kaggle.

We ask Gemini for a second opinion with short prompts.

We log every node call in `knowledge/polish_*_log_*.md`.

## How it was tested

* **Unit and data tests (pytest).** The suite is under `tests/` and is configured by `pytest.ini`. That file defines four markers (`windows_only`, `host_png_bytes`, `needs_git_checkout`, `monorepo`). A test is skipped with a stated reason when the host cannot run it. Most game tests read the GML source and the JSON data, because the engine cannot be run headless.
* **Latest full run on Pine, 2026-12-01:** four shards (run name `final2`), 2900 passed and 0 failed; 73 known failures ran as expected failures (xfail, listed with a category in `tests/known_failures.json`) and 3 more passed. Three tests were deselected on Pine (`test_mix_check_v3` slice run and two `test_project` freshness tests). The first run that day (`final1`) found three real regressions (morgan boss band test, dash characters in `tools/ember_spend_*.py`, the README pass lines), which were fixed before this run. The raw results are `offload-final1-*.json` and `offload-final2-*.json` in the author's Pine results folder (not in this repo). On the Windows host, `tools/qa_gate.py` passes its audit stage; two environment failures remain known (`windows_tmp_drive`).
* **`tools/check_data.py`.** It runs schema, range and reference checks over every data file. It also simulates every bullet pattern with the engine's own rules: the 900 step cap, the 24 pixel spawn exclusion, and the declared hazard count. It passed on this tree when this README was written (`check_data: all files pass`).
* **Scripted playtests.** They drive the real game window with key presses and screenshots: `tools/play_quay_demo.py` (title, Continue slot 1, FIGHT a rat to the kill), `tools/play_quay_demo_calm.py` (loads a seeded save through `PP_LOAD_SLOT` and shows the calm quay with pedestrians and police), `tools/play_quay_ped.py` (walk to a pedestrian and fight it), `tools/play_quay_dealer.py` (talk to the dealer, open the shop) and `tools/play_encounter_walk.py`. These need Windows, a built game and the idle gate. I did not re-run them for this README.
* **Real bugs these caught** (from the author's notes): the police spawn code read `map.width` when the real field is `map.w`, which crashed on the first kill on the quay. `play_quay_demo.py` found it, and it was fixed in source and rebuilt. The six once-only side fights also never started because they were `battle` triggers that fire only on CONFIRM. `play_encounter_walk.py` found them, and they were fixed by making them walkable markers (`knowledge/ENCOUNTERS-PROGRESS-2026-11-28.md`).

  A user report that Percy was missing from the party after Continue was traced to a save never being written before the credits. That fix was checked by a headless roster simulation, not by scripted play. Muse Ember vision also flagged HUD clipping and an unaffordable shop in screenshots (`knowledge/polish_ember_log_playtest2.md`). Those findings were not triaged.



## Known failing tests and unverified areas

Honest status as of 2026-12-01.

**Failing on the last Pine run (77).** By file: test_bake_meta 7, test_demo_overlay 9, test_event_audio_map 6, test_project 5, test_scene_palette_set 4, test_demo_cut_180 3, test_final_battle 3, test_map_style 3, test_models_used 3, test_music_coverage 3, test_music_everywhere 3, and one or two each in test_cleanroom, test_fight_endings, test_judge_frames, test_ship_interior, test_talk_live_s5 and 18 other files. The author's notes call these pre-existing or unrelated to the Ember lanes for: the weapon sprite tests in test_final_battle, test_demo_overlay, test_scene_palette_set, test_scene_palettes, the generators_current test in test_wessex_court (the script `tools/wire_s1_approach.py` would overwrite the dialogue rewrite and is slated for retirement), test_map_style, test_event_audio_map, test_storm_wind, the enemy_phases director name check, and a build inputs test that wants two Kirin sound files (kirin_gather.wav and kirin_strike.wav under the sfx audio folder) that have not been generated. test_bake_meta fails because the baked Meta answers lack rows for newly added reachable cards (it needs a live key bake). The remaining failures were not individually triaged, and a note from an earlier Pine run says many are gaps of the slim upload (no audio, caches or generated mirrors), so confirm any one on Windows before acting.

**Unverified.**

The author's notes say most of the newest systems are in a build. They have not been played through by the project owner.

Those systems are picker and save stars, result box paging, sound effects, Sky Splitter unlock, ring gun, police heat and calm quay.

Gemini reviews were not obtained for the calm world, police and several other lanes. Full local suite re-runs after the last lanes are not recorded.

Open design items include:

- The Konrad post-boss unlock flag
- Percy still dropping Tide Step as a reward
- A fourth party slot
- Wiring the remaining Percy sound effects

## Build and run

Windows only.

You need GameMaker LTS2026 (the author uses runtime 2026.0.0.23) installed and signed in once. Command line builds need the IDE's licence (`knowledge/igor-cli.md`).

```sh
python -m venv .venv
.venv\Scripts\python -m pip install -r tools\requirements.txt
python tools/check_data.py
powershell -NoProfile -ExecutionPolicy Bypass -File tools/run.ps1
```

`tools/run.ps1` checks the data, regenerates the project files, builds with Igor and launches the game.

Its options are:

- `-Compile` builds only
- `-SkipChecks` skips the Python gates
- `-NoBridge` does not start the TALK bridge

Exit codes are:

- 0 built
- 1 a check failed
- 2 GameMaker or the licence is missing
- 3 Igor failed

A WebAssembly build is `tools/build_web.py` (see `knowledge/WEB-BUILD.md`).

Offline play needs no key. Set `PP_AI_BACKEND=mock` for the tooling and `PP_AI_MODE=replay` so TALK serves recorded answers from `data/ai_cache`.

Live calls read keys from environment variables (`MODEL_API_KEY` or `META_API_KEY` for Meta, `GEMINI_API_KEY` for Gemini). Never put a key in a file.

Regenerate generated data with the lane scripts. An example is `python tools/gen_percy_patterns.py`. Then run `python tools/sync_data.py`.

Run `python -m pytest tests -q` for the suite. Or run `python tools/run_tests.py` to use Pine.

## Layout

* `game/` the GameMaker project (`PrimordialParadox.yyp`, 33 script folders under `scripts/`, 4 objects, 3 rooms, a datafiles folder that is generated from `data/`).
* `data/` the game data as JSON (enemies, encounters, dialogue, items, powers, patterns, maps, flags, project settings, credits, recorded AI answers).
* `tools/` the Python tooling and the generators, validators and playtest drivers named above.
* `tests/` the pytest suite.
* `knowledge/` design notes, audits and the per lane Muse Ember logs (`polish_ember_log_*.md`).
* `specs/` and `docs/` specifications and the longer write ups (for example `docs/AI-BRIDGE.md`).
* `output/` and `build/` are generated and not in git.

## Credits and licences

(c) 2026 Nayil Arana (see `LICENCE`). Made for the Meta Global AI Developer Hackathon 2026.

- Press Start 2P (SIL Open Font Licence 1.1, in `knowledge/licences/`)
- Map data (c) OpenStreetMap contributors under ODbL 1.0
- GameMaker LTS2026 by YoYo Games

The in game credits roll lives in `data/credits.json`.

<!-- readme-author: muse-ember-1.0 body-sha256: cb5bdd5cd5badc1108af5d99987d628dbbddc378de2639817a50502c9f8129ae -->
