# Rivet Reach working instructions

## Current project phase

The project is in early development with an implemented Unity **6000.4.4f1 / URP** playable increment. [FIRST_POC.md](.docs/FIRST_POC.md) owns current run/build instructions and controls; [current verification](.docs/verification/README.md) distinguishes measured evidence from remaining review. Keep work scoped to the user's current request. Later roadmap groups are candidates, not an automatic queue; no Editor upgrade or live integration installation is implied.

**Save and release status (2026-10-03):** Named Save Game, Load Game and Continue Latest Save are implemented and verified in a later local Windows build. The publicly downloadable `v0.0.1` ZIP was published on September 10 before those changes; the September 11 replacement was cancelled and the archive remains session-only. Always distinguish current source/review builds from release assets in player-facing text. Check the actual release asset and [save verification](.docs/verification/SAVE_RESULTS.md), not just the latest [save specification](.docs/SAVES.md), before describing what a download includes.

The authorized and implemented scope includes terrain/FPS movement, inventory, terrain placement, generated trees and axe felling, modular personal 2×2/Workbench 3×3/Machinist’s Bench 4×4 crafting, five depth-banded ores and protected bedrock, five tool tiers, furnace/chest, potatoes and baking, farming, hunger, health/hearts and copper/iron/diamond armor. Ordinary sessions start empty-handed. The user authorized session-only Creative testing (Escape menu toggle, collision-aware flight, invincibility and a registry-backed item catalog); [GAMEPLAY.md](.docs/GAMEPLAY.md#creative-testing-mode) owns its rules. [GAMEPLAY.md](.docs/GAMEPLAY.md), [CRAFTING.md](.docs/CRAFTING.md) and [ECONOMY.md](.docs/ECONOMY.md) own the current rules, authoring and progression. The user’s October 2, 2026 clarification makes issue #1 a naming cleanup with only the separately approved Cog/Rivet recipe changes. Preserve all starter ingredient layouts and quantities exactly, including Workbench, Bucket, Furnace, tools and armor. Rivet Reach’s own recipe specification and independent acceptance fixtures are authoritative; keep readable familiar starter shapes where intentional, with original code/art. [Economy](.docs/ECONOMY.md#recipe-ownership-and-current-disposition--2026-10-02) records the current recipe decisions. Stations open through the bound Interact action or mouse Use.

The authorized day/night cycle includes moving sun/moon and nightly lunar phases. [GAMEPLAY.md](.docs/GAMEPLAY.md#day-night-and-lunar-phases) owns behavior; [SIMULATION.md](.docs/SIMULATION.md#session-world-clock-and-celestial-presentation) owns the clock/API boundary. This paragraph records the earlier day/night scope; later sections describe subsequently authorized industry and durable saves.

Player appearance must offer male and female model choices, both supporting changeable skins. Keep appearance selection separate from gameplay dimensions/capabilities and verify actual model/rendering cost before claiming performance. Treat the illustrated character as one proposed appearance, not a fixed identity. [GAMEPLAY.md](.docs/GAMEPLAY.md#15-player-skins) owns skin behaviour and the working first-step minimum; [CONTENT_PIPELINE.md](.docs/CONTENT_PIPELINE.md#6-player-skin-authoring-contract) owns model/texture constraints. The first slice includes terrain-block placement (added by the user’s POC feedback), both model variants and two local test skins; further customization remains scoped by later requests.

The user subsequently authorized varied terrain, caves and biomes. [TERRAIN_GENERATION.md](.docs/TERRAIN_GENERATION.md) owns the working surface/cave profile, materials and generation compatibility. Preserve the ore bands, protected bedrock base and coordinated survival crop hook when changing generation. [Terrain verification](.docs/verification/TERRAIN_GENERATION_RESULTS.md) distinguishes generator checks from actual Unity evidence.

The user subsequently authorized native mobs, Blender-authored enemies, AI and spawning, selecting Rustback beetle and Dusk prowler. [MOBS.md](.docs/MOBS.md) owns the working species, combat, spawning, voxel navigation and lifecycle rules; [mob verification](.docs/verification/MOB_RESULTS.md) separates measured results from remaining review. Integrate with the shared `WorldClock.IsNight`, item `attackDamage`, `Expedition.TakeDamage` and `Respawned` interfaces instead of duplicating clock or player survival state. Broader ecology, raids, mob loot and durable mob saves remain future scope.

The user subsequently authorized [world fluids](.docs/FLUIDS.md): a sea biome, rivers, buckets and block-based source/flow physics. Two-source renewal is explicitly a per-fluid boolean (`RenewsSources`), enabled for water and independently configurable for future liquids such as lava. Preserve ore bands, bedrock, dry spawn and existing farming hooks. This paragraph records the earlier water-only scope; later sections describe subsequently authorized lava, industry and durable saves.

The user subsequently authorized craftable torches and placed lighting. [GAMEPLAY.md](.docs/GAMEPLAY.md#torches) owns attachment, recovery and lighting behavior; [torch verification](.docs/verification/TORCH_RESULTS.md) records the current build and evidence. Preserve coal/charcoal-over-stick recipes, session attachments, and water displacement when changing these systems.

The user subsequently authorized [issue #2 industry](.docs/INDUSTRY.md): Azure resources, a 4×4 Machinist’s Bench, Blue Signal, separate electricity, boiler/alternator, crusher/pump/drill, tanks and initial item/fluid logistics, with original Blender assets and matching interfaces. [Industry verification](.docs/verification/INDUSTRY_RESULTS.md) records measured evidence. Keep signal, electricity, items and fluid channels independent; preserve dormant boundaries, fixed-step resource conservation and current player assets.

The user subsequently authorized [issue #3 multiblocks](.docs/MULTIBLOCKS.md): reusable validation/lifecycle, scalable hollow tanks, exact shared fluid storage, individually mineable connected Blender shells, signal valves/level sensors, and independent power/signal fittings on both item and fluid pipes. Preserve breach recovery and drain-first controller removal. [Multiblock verification](.docs/verification/MULTIBLOCK_RESULTS.md) distinguishes measured checks from review. Session chunk residency was supported at this stage; durable saves for the implemented surface world were authorized and verified later, as described below.

The user subsequently authorized [batteries and battery banks](.docs/BATTERIES.md): initially empty electrical storage, surplus charging, demand-driven discharge and solid rectangular packs using the shared multiblock lifecycle. Preserve exact per-cell energy through formation, repair and controller removal. [Player wiki sources](.docs/wiki/Home.md) are maintained here and published to the GitHub wiki with `Tools/publish_wiki.py`.

The user subsequently authorized a [hand crank](.docs/HAND_CRANK.md) for early-game electricity: a workbench recipe, direct battery-side attachment, right-click/Interact turns and held Use repetition. Preserve fixed-step generation limits, ordinary power allocation and exact battery storage. Its additive save compatibility must retain all pre-existing content checks. [Hand crank verification](.docs/verification/HAND_CRANK_RESULTS.md) records measured evidence.

The user subsequently authorized [durable saves](.docs/SAVES.md): named Save Game, Load Game, Continue Latest Save and previous-checkpoint recovery. A save-capable alpha 0.0.1 rebuild was verified locally but not published; the public ZIP is still the earlier session-only artifact. This supersedes earlier whole-world durable-save exclusions for the implemented surface world. Preserve full-state conservation, compatibility checks, atomic replacement and failed-load rollback. Creative mode/flight remain session-only; no offline production or periodic autosave is implied. [Save verification](.docs/verification/SAVE_RESULTS.md) distinguishes measured checks from remaining limits.

The user subsequently authorized [saplings and apples](.docs/GAMEPLAY.md#saplings-and-apples): occasional natural-leaf drops, replanting and broadleaf regrowth, edible apples, and schema-3 persistence of growth/provenance. Preserve player-placed wood/leaves, blocked-growth transactions, legacy-save compatibility and existing food rules. [Orchard verification](.docs/verification/ORCHARD_RESULTS.md) owns measured evidence.

## Licensing and ownership

- Rivet Reach is **proprietary, all rights reserved, and not open source**. Read `LICENSE.md` before introducing code, assets, dependencies or contribution workflows.
- Do not add, replace or suggest an open-source license for the Rivet Reach repository unless the user explicitly instructs it after being made aware that doing so grants reuse rights.
- Do not copy source code, documentation, artwork, models, textures, sounds or other protected material from third-party projects merely because it is publicly visible.
- Any dependency or third-party asset introduced later must have a license compatible with commercial distribution of a proprietary game, and its license/attribution requirements must be recorded.
- Strong-copyleft or otherwise source-disclosure-triggering dependencies must not be introduced without an explicit licensing review and user approval.
- External contributions must not be incorporated unless their ownership/licensing is clear and compatible with `LICENSE.md`; a separate contributor agreement may be required before accepting outside code or assets.
- Preserve copyright and proprietary notices. The copyright holder is currently identified as `Starbugstone`; update the notice deliberately if ownership is later assigned to a legal person/company.

## Documentation workflow

- Keep project design documents and specifications in `.docs/` (plural). The user explicitly confirmed this spelling. Preserve it when integrating other agents' or remote changes; only a new explicit user instruction changes this convention.
- Keep `README.md`, `LICENSE.md` and this `AGENTS.md` at the repository root. Use the standard uppercase `AGENTS.md` filename for agent instructions.
- Read `README.md`, `.docs/PROJECT_PLAN.md`, `.docs/DEVELOPMENT_STRATEGY.md` and the relevant specialist documents before changing the design.
- Preserve the full-game vision while building toward it through small playable increments.
- Do not treat gameplay responsiveness, scalability and final architecture as competing goals; the project explicitly requires all three to evolve together.
- Distinguish agreed direction, working decisions selected under an explicit user request to resolve designs, proposals to validate, and unresolved questions. Record delegated solutions as working specifications with rationale and remaining evidence; do not claim that each numerical default was explicitly chosen by the user or validated by tests.
- Make useful documentation changes autonomously within the user's request. Record nonblocking design questions in `.docs/DESIGN_QUESTIONS.md`; ask directly only when an answer is needed to proceed.
- Keep each detailed rule in its authoritative document; summaries elsewhere should link to it. Update affected summaries when a rule changes.
- Keep links relative and verify them after moving or adding documents.
- Always commit and push completed project modifications to the current branch's remote after appropriate checks, unless the user explicitly requests otherwise. This is standing authorization; do not ask for confirmation again. If the push fails, report the blocker and preserve the local work; do not force-push to bypass remote changes.
- Do not claim performance, gameplay quality or implementation correctness has been proven without measurements or playtests.
- Maintain the latest useful documentation and evidence for each feature. Remove superseded screenshots/reports and update their incoming links; use Git history for prior versions. Preserve dated artifact identities and remaining limits instead of implying older focused checks ran on a new build.

## Required GitHub wiki updates and visuals

- Every addition or update to an item, machine, or visual presentation must include matching player-facing GitHub wiki updates as part of the same task. Keep the relevant item pages, recipes and usage/setup guides current before considering the work complete.
- Include current visuals that show the appearance and functionality affected by the change: actual in-game screenshots or captures for placement, interactions, connections and operating states, and refreshed inventory icons when item artwork changes. Use annotated images or diagrams where they help explain setup or behavior; an inventory icon alone does not demonstrate machine functionality.
- Maintain the sources and visual assets in [.docs/wiki](.docs/wiki/Home.md), following [WIKI_AUTHORING.md](.docs/WIKI_AUTHORING.md). Refresh exported data/icons and generated pages when their inputs change, replace superseded visuals, and preserve honest capture/build dates and any remaining verification limits.
- Validate page, section and image links with `python3 Tools/publish_wiki.py --check`, review the affected pages and visuals, and publish to the GitHub wiki through the documented workflow. Verify successful deployment and live rendering of the affected content. Local documentation changes alone do not fulfill this requirement; if capture or publication is blocked, report the blocker and the outstanding wiki work explicitly.

## Document ownership

- `UNITY_SETUP.md`: pinned Editor/packages, project location, startup and initialization evidence.

- `PROJECT_PLAN.md`: vision, architecture overview, scope and milestones.
- `DEVELOPMENT_STRATEGY.md`: implementation philosophy, playable incremental development and the relationship between responsiveness, performance and final architecture.
- `SAVES.md`: implemented single-player save/load, recovery and compatibility.
- `SIMULATION.md`: proposed timing, network boundaries, persistence and technical validation contracts.
- `GAMEPLAY.md`: player experience, responsiveness, progression and full-game completeness.
- `TRANSPORT.md`: Gate/rocket/teleporter behaviour, traversal and transport exceptions.
- `LORE.md`: hidden history, environmental storytelling and ecology.
- `CRAFTING.md`: modular recipe authoring, compiled registry, transaction boundaries and crafting verification workflow.
- `ECONOMY.md`: resource conservation, finite extraction, bootstrap recipes and progression demand.
- `CONTENT_PIPELINE.md`: asset creation/import conventions and reproducibility.
- `DELIVERY.md`: complete-game scope, verification, production ownership and external dependencies.
- `DESIGN_QUESTIONS.md`: working decision register, unresolved choices and required evidence.

## Authorized machine fuel faces

The user requires rear-only item fuel input on fuel-burning machines, with usable ingredients on the other faces; fuel-free machines retain ordinary rear input. [INDUSTRY.md](.docs/INDUSTRY.md#machine-item-inputs-by-face--2026-09-12) owns orientation, dual-purpose log routing, capacity and compatibility rules. Preserve configured outputs, source conservation and existing saves.

## Working principles

Preserve other agents’ work, establish current ownership before overlapping edits, and stage only owned changes. Closed historical build/index reservations do not apply to new tasks. Current feature APIs and verification belong in their specialist documents; superseded coordination logs remain in Git history.

Protect the exploration/automation balance, capability-based progression, world-aware state, logical network simulation and persistent saves. Challenge contradictions with concrete scenarios.

Build the final architecture incrementally rather than making disposable foundational prototypes. Each major implementation stage should produce something directly playable while exercising the real data model and simulation approach intended for the final game. Performance work should enable the intended scope through better representation, sleeping systems, scheduling and measured optimization before reducing core gameplay goals.

Prefer small experiments that test risky assumptions through actual gameplay where possible. Documentation work requires review and link checks, not game tests or implementation scaffolding.

## Unity and Blender access

When a task needs Unity or Blender, use the `unity-blender-local` skill. Its versioned source is [SKILL.md](.docs/skills/unity-blender-local/SKILL.md); read this copy directly if the skill is not in the available-skills catalog. A local copy is installed at `~/.codex/skills/unity-blender-local/SKILL.md` on the current workstation. Keep both copies synchronized when updating this skill here.

Start the required application when needed without asking the user to launch it. Reuse appropriate running instances and preserve unsaved work. Verify the target project/file and distinguish executable access from a working live integration. Startup authorization does not itself authorize game scaffolding, engine upgrades or integration installation. The skill contains known installation paths, version checks and recovery guidance; revalidate machine-specific facts before use.

For actual Blender model authoring and visual-quality revisions, also use [blender-game-art](.docs/skills/blender-game-art/SKILL.md), installed locally under `~/.codex/skills/blender-game-art/`. Compare actual Blender renders and Unity imports with the approved concept before delivery. Keep its installed and versioned copies synchronized.

Player asset ownership: the earlier separate modeling handoff is complete. The user authorized the 2026-09-10 [avatar rework](.docs/AVATAR_REWORK.md), including both models, hand grips, animations and held equipment. See [PLAYER_ASSET_HANDOFF.md](.docs/PLAYER_ASSET_HANDOFF.md) before subsequent overlapping changes; preserve concurrent terrain/industry work, placement and portrait rendering.

## Authorized wooden doors

The user authorized [craftable wooden doors](.docs/DOORS.md) with right-click/Interact toggling and Blue Signal control. Preserve the two-cell footprint, single-item recovery, occupied-doorway closing protection, signal-edge/manual precedence and additive durable-save compatibility. [Door verification](.docs/verification/DOOR_RESULTS.md) owns measured evidence.

## Authorized all-face connections and wrench

The user authorized [all-face machine power and item/fluid pipe ends](.docs/INDUSTRY.md#wrench-and-configurable-pipe-ends--2026-09-12). Direction changes require a **selected craftable Wrench and right-click on a machine-facing pipe end**; empty hands, other items, Interact and pipe-to-pipe ends cannot change direction. Preserve blue arrows into machines, red arrows out, independent per-end settings, automatic all-face electricity, resource conservation, tank safety gates and explicit schema-4/legacy-save compatibility. [The pipe guide](.docs/wiki/Pipes.md) teaches setup; [connection verification](.docs/verification/CONNECTION_RESULTS.md) records evidence.

## Authorized fitted armor and ingot art

The user authorized [fitted armor and ingot presentation](.docs/EQUIPMENT_ART.md): original matching inventory/held/dropped artwork, worn armor on both explorers and the inventory portrait, and first-person bracers following the existing rig. Preserve the current avatar art, skins, gameplay dimensions, armor authority and durable-save format. [Equipment verification](.docs/verification/EQUIPMENT_ART_RESULTS.md) records measured evidence.

## Authorized pumps without electricity

The user requested pumps that consume no electricity to avoid a water/power startup dependency. [INDUSTRY.md](.docs/INDUSTRY.md) owns the 40-tick source extraction, zero electrical demand and absence of a pump power endpoint. Preserve optional signal control, water conservation, full-buffer and residency gates, and existing saved buffers/partial work. [Pump verification](.docs/verification/PUMP_RESULTS.md) records measured evidence.

## Authorized disconnected pipe ends and wrench-only arrows

The user requested an additional **No connection** state: selected-wrench right-click cycles **Input → Output → No connection → Input**. Disconnected ends transfer nothing and show no arm/arrow, while the same side remains a wrench target for reconnection. Direction arrows appear only while the wrench is selected in hand. Preserve independent ends, pipe-to-pipe routing, fitted power/signal channels and saved states. [Industry rules](.docs/INDUSTRY.md#wrench-and-configurable-pipe-ends--2026-09-12) own behavior; [verification](.docs/verification/PIPE_DISCONNECT_RESULTS.md) records measured evidence.

## Authorized cable-defined electrical grids

The user requested [separate battery input/output cable grids](.docs/BATTERIES.md#cable-defined-grids--2026-09-12), automatic recovery after cable edits, capture of all surplus without per-cell wattage caps, and doubled boiler/alternator output (**800 W**). Only physically connected cables/power fittings join grids; each machine face terminates its run. Preserve shared generation/demand budgets, exact shared cell storage, battery modes, bank lifecycle and durable-save compatibility. [Power-grid verification](.docs/verification/POWER_GRID_RESULTS.md) records measured evidence.

## Authorized equal grid sharing

The user requested equal surplus charging and deficit discharge among eligible batteries and shared flow rules for item/fluid grids. [BATTERIES.md](.docs/BATTERIES.md) and [INDUSTRY.md](.docs/INDUSTRY.md#shared-grid-allocation--2026-09-12) own the rules. Preserve the shared capped allocator, cable/pipe-defined connectivity, exact storage identity, full/empty redistribution, rotating whole-unit leftovers, resource compatibility, configured directions, processing preferences and durable-save conservation.

## Authorized lava

The user authorized [lava](.docs/FLUIDS.md#lava--2026-09-13): slower three-cell flow without source renewal, near-bedrock lakes in new worlds, bucket collection/placement, dropped-stack destruction and rapid player heat damage with burning. Preserve source-only bucket transactions, Creative immunity, water extinguishing, protected bedrock/ore bands, and [schema-7 saves with pinned legacy terrain](.docs/SAVES.md#lava-and-generator-compatibility--2026-09-13). [Lava verification](.docs/verification/LAVA_RESULTS.md) owns measured evidence; [the player guide](.docs/wiki/Lava.md) teaches use. Mixing reactions remain later scope.

## Authorized electric furnace

The user requested an [Electric Furnace](.docs/ELECTRIC_FURNACE.md) that shares normal furnace recipes and replaces item fuel with electricity. Preserve shared recipe quantities/durations, all-face power and ingredient pipes, no fuel slot, proportional powered work, exact energy/input/output conservation and additive save compatibility. [Verification](.docs/verification/ELECTRIC_FURNACE_RESULTS.md) records measured evidence.

## Authorized portable storage and generic tank liquids

The user requested mining batteries/tanks with exact stored contents, individually carried nonempty items, and Shift-left-click emptying in hand. [BATTERIES.md](.docs/BATTERIES.md#portable-stored-contents--2026-09-13) and [MULTIBLOCKS.md](.docs/MULTIBLOCKS.md#portable-tanks--2026-09-13) own recovery, stacking and liquid rules. Both small Water Tanks and multiblocks accept any registered liquid, including lava, without mixing. This supersedes the former drain-before-mining battery/controller restriction; direct removal without recovery stays protected. Preserve exact transfers through inventories, pipes, drops and [schema-8 saves](.docs/SAVES.md#portable-storage-compatibility--2026-09-13), other bank cells, shell validation, and water-only boiler/pump buffers. [Verification](.docs/verification/PORTABLE_STORAGE_RESULTS.md) records measured evidence.

## Authorized Floater

The user requested a hostile rocky sphere with a face and arms, hovering over terrain and dropping one Floater Rock on defeat. [Mob rules](.docs/MOBS.md#floater--2026-09-13) own the working defaults and surface-hover navigation. Preserve authoritative hovering collision, shared combat/spawning, single-award loot, ordinary item handling and additive schema-7 compatibility. [Verification](.docs/verification/FLOATER_RESULTS.md) records evidence; [the player guide](.docs/wiki/Floater.md) teaches encounters and pickup.

## Authorized cave-dwelling Floaters

The user requires shared hostile/passive spawning rules with Surface, Underground or Both habitats and explicit support-block whitelists (such as grass-only). Floaters must spawn only underground in caves. [Mob rules](.docs/MOBS.md#floater--2026-09-13) own covered, below-surface eligibility and bounded resident cave searches. This supersedes surface/night-only Floater spawning and the former universal surface gate. Reuse the shared site/search contract for future passive mobs while preserving their separate persistent lifecycle. Preserve shared combat, hover collision, single-rock loot, population limits and saved entities; terrain generation remains unchanged. The user also requires sufficiently lit ground to prevent hostile spawning. Shared profiles author independent light ranges; current hostile mobs require levels 0–7 above the entire supporting footprint. Use the lighting-owned regional, revision-aware `TryGetSpawnLight` query with shared `WorldClock.IsNight`; visual ambient/held glow do not count, and existing creatures remain unchanged.

## Authorized ranged liquid pump

The user requested a Floater Rock + Pump upgrade and confirmed eight blocks in every direction. [RANGED_PUMP.md](.docs/RANGED_PUMP.md) owns the inclusive 17³ reach, source-only collection, no electricity, typed buffer and bounded resident-cell searches. Preserve finite lava, no mixing, shared pipes, exact source transactions and additive save compatibility. [Verification](.docs/verification/RANGED_PUMP_RESULTS.md) records measured evidence.

## Authorized Floater Rock bridges and chunk loaders

The user authorized [named bridges and chunk loaders](.docs/BRIDGES.md): Floater Rocks power paired item/liquid/electrical connections and persistent chunk tickets. Preserve two endpoints per owner/world/channel/name, private player identities independent of display names, resident-only transfer, shared resource allocation and schema-9 ownership/tickets. [Verification](.docs/verification/BRIDGE_RESULTS.md) records evidence; [the player guide](.docs/wiki/Bridges-and-chunk-loaders.md) owns setup.

## Authorized farming, cooking and shared tags

The user authorized the first pass of [issue #10](.docs/FARMING.md): real wild/cultivated crop growth, potatoes/wheat/flax/carrots/berries and mushroom forage, fibre/string/cloth, better food, and basic fuel/electric cookers with tagged food ingredients. Tags are shared item capabilities, including `burnable`, with explicitly configured fuel energy. Preserve rear-only item fuel, all-face electric ingredient input, resource conservation and current saves. Beds, compost, fishing, livestock, crates, weather and renewables remain later increments. Future passive animals need a separate persistent lifecycle from ambient hostile mobs, sharing suitable movement/combat primitives.

## Hard rule: future generation only in ungenerated terrain

The user requires all future terrain-generation updates to appear only in new, previously ungenerated chunks. Never upgrade, regenerate or retrofit already generated terrain to introduce new content. Persist generated-chunk history so established terrain keeps its generator while exploration uses the latest version. This supersedes the former world-wide generator pin for unexplored terrain. For pre-history legacy saves only, the user approved conservatively retaining old generation around saved edits, the player and saved entities/stations; untouched exploration history cannot be reconstructed. [SAVES.md](.docs/SAVES.md#generated-chunk-policy--2026-09-13) owns the exact compatibility boundary.

## Required crafting progression by material tier

The user requires rarer and higher-tier ores/materials in the construction recipes of more powerful and higher-tier equipment. Gold and diamond must have meaningful advanced crafting uses; **Floater Rock is also a high-tier crafting material**, earned from Floater encounters. Apply this rule when adding or revising advanced recipes, including through consumed high-tier components. Keep the basic mining, processing and workshop bootstrap obtainable before the upgrades it enables; avoid circular resource dependencies. [ECONOMY.md](.docs/ECONOMY.md#material-tiered-construction--2026-09-13) owns the progression rationale. The current bridge-pair gold/diamond costs and ranged-pump gold upgrade are specified in [BRIDGES.md](.docs/BRIDGES.md#crafting) and [RANGED_PUMP.md](.docs/RANGED_PUMP.md#working-rules). Recipe rebalancing must preserve existing saves with explicit compatibility for known previous definitions, retaining unrelated content checks.

## Authorized compost

The user authorized the next [issue #10 compost increment](.docs/COMPOST.md): a craftable bin, shared compostable eligibility with explicit organic values, optional wild/cultivated crop acceleration, ordinary item pipes and additive schema-10 compatibility. Preserve transactional batches, mining recovery, fresh growth deadlines, resident/light gates and the absence of instant-growth resource loops. [Verification](.docs/verification/COMPOST_RESULTS.md) records measured evidence. Beds, fishing, chickens, crates, weather and renewables remain separate increments.

## Authorized cave lighting and underground growth

The user requested [cave sunlight occlusion and crops supported by placed light](.docs/LIGHTING.md). Preserve resident-only derived caches, queued worker solves, roof/source invalidation, saved generator history, light-independent rendering pools, existing crop timing and durable-save compatibility. [Verification](.docs/verification/LIGHTING_RESULTS.md) records measured evidence and limits.

## Revised mixed compost and electric automation

The user superseded the original stack/timer composter with [mixed immediate organic deposits](.docs/COMPOST.md): consume accepted items immediately, accumulate their explicit values, carry excess points, and eject random 1–4 Compost at 100%. The basic bin is manual-only. A separately crafted **electric Autocomposter** provides item-pipe input/output and stored output. Preserve no-reroll output transactions, exact charged energy, schema-11 state and legacy queued contents, existing crop/light rules and material-tiered upgrade construction. Keep issue #10's checklist and published wiki current with completed revisions.

## Authorized fishing

The user authorized [fishing](.docs/FISHING.md) as the next issue #10 increment: a string-based rod, manual cast/bite/reel, fish and cooker meals. The user requires a minimum square of source water at least two sources deep; the working footprint is **7×7×2**, with an open surface. Preserve resident/tether validation, exactly-once catches, ordinary inventory/drop recovery, transient cast cancellation, additive save compatibility and existing terrain. Capture the fishing and crafting steps and keep the published wiki and issue checklist current.

## Authorized persistent chickens

The user authorized the next issue #10 increment: [chickens](.docs/CHICKENS.md), seed/grain attraction and breeding, chicks, eggs, meat/feathers and shared cooker meals. Keep passive records separate from hostile ambient despawning. Preserve shared habitat/light/navigation/targeting contracts, dormant/offline timer freeze, exactly-once offspring/loot and schema-12 compatibility. [Verification](.docs/verification/CHICKEN_RESULTS.md) distinguishes native results from remaining balance/artistic review. Keep the issue checklist and published illustrated wiki current.

## Authorized Alpha playtest corrections and spawners

The user authorized all of [issue #12](.docs/verification/ALPHA_PLAYTEST_RESULTS.md): shared shape-aware targeting, inventory organisation/Pick Block, farmland harvest/replant, held jumping, reduced ordinary hunger, interaction lighting and skin rendering fixes, [Lava Rock](.docs/FLUIDS.md#lava-rock--2026-09-19), a shared hostile spawn audit and [generic cage spawners/rare rooms](.docs/SPAWNERS.md). Preserve independent five-mob origin caps, shared spawn validity, ordinary hostile unload/despawn, schema-13 compatibility and generation only in unexplored chunks. Room frequency and the 99/1 connected/buried split are separate controls. Run a normal Survival route before focused acceptance checks and keep the published wiki/current visuals in scope.

## Authorized beds, home spawn and sleep

The user authorized the next issue #10 increment: [Beds](.docs/BEDS.md), a three-Cloth/three-Plank recipe, paired placement, persistent home binding, safe respawn fallback and night skipping. Sleep advances celestial time only. Preserve unique placed-bed identity, exactly-one recovery, existing survival/production clocks, shared targeting, dormant arrival safety and schema-14 compatibility following schema 13. The configurable sleep policy defaults to 50% rounded up; multiplayer integration remains separate. Keep the illustrated wiki and issue checklist current.

## Authorized bulk crates and warehouse controllers

The user authorized [bulk crates and controllers](.docs/CRATES.md) for issue #10. Preserve physical per-crate contents, empty type locks, bounded face-connected resident discovery, no controller capacity, safe empty-first mining and schema-15 compatibility. The user requires saved editable **0–100 item receiver priorities**, defaulting to **machine 50, controller 40, crate 30, chest 20**. Higher priorities receive first; equal priorities round-robin among currently compatible receivers. Keep item priority separate from electrical priority, avoid repeated per-item topology searches and measure routing cost. Keep the illustrated wiki and issue checklist current.

## Authorized weather

The user authorized [weather](.docs/WEATHER.md) for issue #10: clear/rain/storm, gradual transitions, bounded sheltered precipitation and original audio. Preserve active fixed-tick scheduling, one weather recheck after successful sleep (superseding the original weather-preserving sleep rule), unchanged gameplay light/crop rules, schema-16 exact weather saves and legacy clear defaults. No weather terrain edits, irrigation, lightning damage or renewable generators are included. Keep the illustrated wiki and issue checklist current.

## Authorized renewable electricity

The user authorized [Solar Panels and Wind Turbines](.docs/RENEWABLES.md) for issue #10. Solar must rise gradually from dawn to its midday maximum and decrease gradually to zero at night. Wind has a small baseline and smooth seeded random gusts, stronger in rain and maximum in storms. Turbines stop spinning when they deliver no power; battery charging counts as demand. Combine generation per connected cable grid, serve machines first and share surplus equally among eligible batteries, redistributing full-cell shares. Battery output is only for machine demand and must never charge another battery or feed a charging loop. Preserve separate cable grids, exact storage conservation, saved-seed/tick gust continuity, no offline or sleep-skipped production, cached open-sky gates and exact pre-renewable schema-16 compatibility. Keep advanced gold/diamond recipes, the illustrated wiki and issue checklist current; [verification](.docs/verification/RENEWABLE_RESULTS.md) distinguishes evidence from remaining balance review.

## Authorized food balance

The user authorized [food balance](.docs/FOOD_BALANCE.md): retain the Issue #12 0.75 multiplier for ordinary hunger expenditure and the six-exhaustion healing cost; preserve all existing food points, recipes, yields, crop/fishing/chicken timers and cooker operation. Prepared foods use the configured capped 20-point saturation reserve, spent before food at four exhaustion per point. Raw foods grant no reserve; exact cooked bonuses belong in `Definitions/FoodBalance.json`. Preserve no offline or sleep-skipped hunger/production, schema-17 saturation persistence with schemas 1–16 initializing zero, and exact full-renewable schema-16 compatibility. [Verification](.docs/verification/FOOD_BALANCE_RESULTS.md) owns measured evidence and remaining balance review.

## Authorized tool speed and durability

The user requested [tiered tool speed and durability](.docs/TOOLS.md): verify increasingly fast pickaxes/axes, lose durability per successful use, and higher-tier tools last longer. Worn tools must never stack. Preserve exact wear through inventory/cursor/chests/pipes/drops, final-use breakage, Creative exemption, ore gates, tree provenance, food saturation and additive schema-18/legacy compatibility. [Verification](.docs/verification/TOOL_DURABILITY_RESULTS.md) distinguishes measured evidence and remaining balance review. Keep the illustrated tool guide and generated item statistics published.

## Required capability interfaces and release review

The user requires interfaces as the project standard for gameplay capabilities and reusable behavior. Follow [CAPABILITIES.md](.docs/CAPABILITIES.md): an item or system may expose multiple small interfaces; prefer composition over combination-specific inheritance or repeated concrete-type/tag checks. Implement capability discovery and shared request/transfer rules centrally. Do not mark every object as supporting an optional interface whose operations it cannot perform.

Resolve and cache item capabilities when content loads. Runtime capability queries and recipe matching must avoid reflection, string-tag scans and per-tick allocations. Existing serialized tags and recipe/search labels remain compatibility inputs while runtime gameplay uses typed interfaces; preserve exact recipes, item identities, quantities and all current/legacy save checks during migration. New gameplay capabilities require explicit interfaces and registered mappings. Known recipe labels and typed selectors must share one compiled membership authority; register inherited interfaces explicitly and never infer new recipe memberships. Recompile dependent catalogs when replacing a registry snapshot. Prove fair allocation, face restrictions, transaction conservation and rebuild/dormancy behavior with shared contract tests and actual native stress measurements.

The authorized pre-0.1.0 pass covers speed, frame pacing, stability, code duplication/maintainability, weather reuse/caching and familiar voxel-sandbox interactions. Exercise a large working factory with all machine/storage/power types, farms and multiple mobs. Fix confirmed defects, preserve gameplay rules, and capture dramatic actual in-game factory/stress screenshots for the user's blog. Clearly distinguish scripted fixture captures and measured results from ordinary-play or release certification.

## Player responsibility for factory chunk loading

The user explicitly requires [factory residency](.docs/GAMEPLAY.md#factory-residency-and-player-responsibility) as a gameplay mechanic: players must provide [chunk loader coverage](.docs/BRIDGES.md#chunk-loaders) to keep factories operating while away. Unloaded machines and endpoints disconnect and retain exact state without production, resource transfer or catch-up on return. The engine must not compensate with implicit factory tickets, automatically loaded network paths, reduced-rate background production, simulated offline output or elapsed-time credits. Loaded portions may operate only through fully resident valid routes; the player must cover machines, storage, all required pipe/cable chunks, bridge endpoints and extraction targets. Preserve existing explicit loader tickets, normal player residency, pause/save rules and resource conservation. Optimize scheduling and representation rather than weakening this mechanic.

The user’s 0.1.0 gameplay performance target is **above 60 FPS normally**, with **45 FPS as the worst-case floor** (16.67 ms and 22.22 ms per frame respectively). Include busy factories, weather, farms/mobs and chunk transitions in measurements. Report frame-time distributions and every floor breach; averages or a smooth stationary scene do not establish this requirement. Identify hardware, resolution, settings and build, and report loading/save stalls separately rather than hiding gameplay stalls.


The September 27 release audit clarified the user's priority as **steady 60 FPS at 1080p**, with frame integrity and smooth pacing first. [Delivery](.docs/DELIVERY.md) and [the readiness audit](.docs/verification/RELEASE_READINESS_0_1_0.md) distinguish that confirmed target from proposed percentile details. Retain older 60/45 capture thresholds for historical comparison; passing the old 45 FPS floor alone does not establish steady 60 FPS. Report all 16.67 ms overruns and keep actual display/presentation checks separate from Unity frame-interval measurements.

## Runtime profiling and world-flow stress

The user requires debug timings for separate simulation systems and threads, and stress coverage for **flowing world liquids** as well as industrial fluid pipes. Preserve the opt-in, release-capable [timing overlay contract](.docs/SIMULATION.md#runtime-timing-overlay--2026-09-22): inclusive parent/child scopes, completed worker-job latency, delayed/overlapping CPU/GPU samples, explicit unavailable values, and bounded four-Hz text refresh. [Diagnostics/liquid verification](.docs/verification/DIAGNOSTICS_LIQUID_RESULTS.md) owns the measured workload and remaining limits. Flow optimizations must preserve the real tick budget, source/renewal/reaction rules, wake order and dormant boundaries; validate decisions and state against the prior algorithm rather than changing gameplay to meet a timing target.

## Authorized distant factory visibility

The user authorized the [shared factory visibility policy](.docs/FACTORY_VISIBILITY.md), cheaper distant machinery and a smooth transition, with native factory stress tests plus final screenshots and video. Preserve authoritative machine/pipe/tank state, configured connections, loader responsibility, saved contents and unchanged starter recipes. Measure frame-time tails and the added rendering range; capture overhead must remain outside benchmark samples.

## Authorized machinist explorer rework

The user requested a much more polished player appearance that no longer looks out of place beside the machinery. The old model must stay available for reverting. First-person arms are the priority, and the inventory shows the full figure. [Second-generation explorers](.docs/EXPLORER_V2.md) keep the shared rig, clips, grip sockets and verified hand skin, so held items and fitted armor still bind. They separate skin, hair, eye and cloth colours into layered region tints, ready for a later customisation UI. Preserve the untouched first-generation assets and the `AvatarAppearance.Generation` switch, gameplay dimensions, saved skin indices and armor/helmet behaviour. [Verification](.docs/verification/EXPLORER_V2_RESULTS.md) records measured evidence.

## Authorized alpha guidance and building

The user authorized [depth/tool cues and home/last-death navigation](.docs/GAMEPLAY.md#depth-tool-and-navigation-cues--2026-10-02), [machine setup feedback](.docs/INDUSTRY.md#machine-setup-feedback--2026-10-02), and [Wooden/Stone Slabs with connected ordinary Glass](.docs/BUILDING.md). Preserve starter recipes, approved Cog/Rivet yields, half-block collision/selection/recovery, bed identity, last-death save rollback, independent machine authorities and all legacy compatibility checks. Do not add mine navigation. The component assembler belongs to separate [issue #22](https://github.com/Starbugstone/Rivet-Reach/issues/22). The user deferred renewed frame-rate measurements until the development machine is less busy; functional checks and captures do not establish performance acceptance.

## End-of-task housekeeping (required for every agent)

- Before marking a task complete, preserve intended changes through the repository's normal commit, push and review workflow. Verify the remote contains the work; retain open PR branches, unique commits, uncommitted changes, and any checkout still needed for review or another agent. Never force-delete or discard uncertain work.
- Stop only task-owned test servers and processes. Remove task-owned temporary containers, networks and disposable volumes using their project-specific teardown; never prune shared Docker resources or touch real data, shared services, deployment resources or another agent’s workspace.
- Remove one-off helper scripts, scratch files, temporary fixtures, generated build/test artifacts, temporary downloads and task-local dependencies that are no longer needed. Keep intentionally maintained, tracked, referenced or reusable scripts and evidence required for review. Do not remove unrelated ignored or untracked files.
- Remove your own disposable Git worktree only after verifying it is clean, inactive and all meaningful commits are safely retained remotely; delete a task branch only when its work is merged or otherwise safely retained and no review depends on it. Use normal non-forced Git housekeeping. Never remove the primary checkout, long-lived branches, or another agent's worktree.
- If a task cannot be safely cleaned, leave the affected resources in place and explain why. Include a short cleanup summary in your final handoff, listing resources removed and anything intentionally retained. The coordinating agent checks this for each subagent, including failed or cancelled tasks.
