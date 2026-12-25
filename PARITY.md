# Just Dire Things Parity Manifest (`PARITY.md`)

- **Upstream:** `Direwolf20-MC/JustDireThings` (`main`, `mod_version=1.6.11`, MC `26.1.2`, commit `596d7800b2f05662cbb7b8d199555ea1d79c03e5`, MIT)
- **Target:** Standalone Marrow (`marrow 0.3.9`, `snap-5bcd8142`, `SDK_SCHEMA_HASH = 0xCF022E7E8374E09A`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `justdirethings` (exact upstream match)
- **Gate status:** `SHIPPED` (`v0.0.1`, 100% applicable functional parity; zero stubs, zero fake fallbacks, one optional cosmetic item-icon deferral noted in Section 9)

## Summary Counts

| Surface | Upstream Count | `done` | `blocked` | `n/a` | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| Blocks (incl. 11 fluid blocks) | 68 | 68 | 0 | 0 | All 68 registered in `MCNT` with exact states, shapes, sounds, and `26.4.1` models |
| Fluids (unified `26.4.1` `FlowingFluid`) | 11 | 11 | 0 | 0 | Upstream 22 source+flowing collapse to 11 unified `TBL_FLUID` + `MFLX` |
| Items (incl. 55 block-items, 11 buckets) | 186 | 186 | 0 | 0 | All 186 registered in creative tab with `26.4.1` `items/*.json` |
| Entities | 8 | 8 | 0 | 0 | All 8 registered and wired; see Section 4 |
| Machine & BE behaviors | 30 | 30 | 0 | 0 | All 30 wired to native Marrow primitives; see Section 5 |
| Gadget / item behaviors | 16 | 16 | 0 | 0 | All 16 wired; see Section 6 |
| Tool & armor abilities | 49 | 49 | 0 | 0 | All 49 wired plus upgrade refund on break; see Section 7 |
| Recipes (vanilla serializers) | 218 | 218 | 0 | 0 | 142 shaped, 39 shapeless, 31 smithing transform, 3 smelting, 3 blasting |
| Recipes (custom serializers) | 174 | 174 | 0 | 0 | 151 `ability` + 2 `paxel` as live `marrow:custom_smithing` (371 total in `data/justdirethings/recipe/`); 15 `goospread` + 6 `fluiddrop` |
| Loot tables | 57 | 57 | 0 | 0 | All 57 migrated |
| Sounds | 4 | 4 | 0 | 0 | `beep`, `portal_gun_open`, `portal_gun_close`, and looping/stoppable `paradox_ambient` |
| Keybinds | 2 | 2 | 0 | 0 | `toggle_tool` (`V`), `tool_ui` (unbound), plus per-ability custom keybinds in Tool & Armor Settings |
| Commands | 0 | 0 | 0 | 0 | Upstream registers none |
| Locales | 6 | 6 | 0 | 0 | `en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn` |
| External Patchouli book | 1 | 0 | 0 | 1 | Optional external mod dependency (`329` files excluded) |

## 1. Blocks (68 / 68)

| Group | IDs | Count | Status | Notes |
| --- | --- | ---: | --- | --- |
| Goo blocks | `gooblock_tier1..4` (`alive=false\|true`) | 4 | `done` | Fungus sound, `2.0f`, immovable, revival + 6-side spread (`1/2/5/10x`) + 12-stage `goopatternblock` overlay |
| Internal blocks | `goopatternblock` (`goostage=0..11`), `eclipsegateblock` | 2 | `done` | No `BlockItem`; `eclipsegateblock` no-collision, empty `MSH2`, propagates skylight |
| Goo soils | `goosoil_tier1..4` (`moisture=0..7`) | 4 | `done` | `15/16` `MSH2`, `template_cube_bottom_top_indented` (`26.4.1`), all `minecraft:supports_*` + `grows_crops` tags |
| Sided machines | `blockbreakert1/t2`, `blockplacert1/t2`, `clickert1/t2`, `sensort1/t2`, `droppert1/t2`, `blockswappert1/t2`, `fluidplacert1/t2`, `fluidcollectort1/t2`, `paradoxmachine` | 17 | `done` | `STATE_FACING_6` (`blockbreakert1` also `STATE_ACTIVE`), `sensort1/t2` `BLK_EMITS_REDSTONE`, immovable |
| Face-attached machines | `itemcollector`, `energytransmitter`, `experienceholder` | 3 | `done` | `STATE_FACING_6` + `BLK_FACE_CLICKED`, 6-way rotated `MSH2`, rotations normalized (`-90 -> 270`) |
| Other machines | `generatort1`, `generatorfluidt1`, `playeraccessor`, `inventory_holder` | 4 | `done` | 3-box `MSH2` on generators, immovable |
| Raw ore crystals | `raw_{ferricore,blazegold,celestigem,eclipsealloy}_ore`, `raw_coal_t{1..4}_ore` | 8 | `done` | `STATE_FACING_6` + `BLK_FACE_CLICKED_OUTWARD`, 6-way rotated `MSH2`, `requires_tool` |
| Time crystal blocks | `time_crystal_block`, `time_crystal_budding_block` (`stage=0..3`), `time_crystal_cluster{,_small,_medium,_large}` | 6 | `done` | Exact light levels (`5/1/2/4`), waterloggable clusters, flat `item/generated` icons |
| Storage blocks | `ferricore_block`, `blazegold_block`, `celestigem_block`, `eclipsealloy_block`, `coalblock_t1..4`, `charcoal` | 9 | `done` | `MITX.fuel_burn_ticks` on `charcoal` (`16000`) and `coalblock_t1..4` (`48000..1296000`) |
| Fluid blocks | `*_fluid_block` (11) | 11 | `done` | Registered as `MarrowLiquidBlock` via `MFLX.block_hash` |

## 2. Fluids (11 / 11)

| Fluid ID (`justdirethings:`) | Block | Bucket | Tint (`RGBA`) | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| `polymorphic_fluid_source` | `polymorphic_fluid_block` | `polymorphic_fluid_bucket` | Animated rainbow (`MFLX_NO_TINT`) | `done` | 32-frame hue-cycled still/flow PNGs + 16-frame animated bucket |
| `portal_fluid_source` | `portal_fluid_block` | `portal_fluid_bucket` | `0x00DD00FF` | `done` | `MFLX_ENTITY_INSIDE_EVENT`, fog |
| `unstable_portal_fluid_source` | `unstable_portal_fluid_block` | `unstable_portal_fluid_bucket` | `0x9400D3FF` | `done` | Vaporizes outside The End |
| `time_fluid_source` | `time_fluid_block` | `time_fluid_bucket` | `0x00FF0077` | `done` | `MFLX_TRANSLUCENT`, viscosity `250`, temp `73150 mK` |
| `xp_fluid_source` | `xp_fluid_block` | `xp_fluid_bucket` | `0x32CD32FF` | `done` | In `#c:experience`, `20 mB/XP` on `experienceholder` |
| `unrefined_t2_fluid_source` | `unrefined_t2_fluid_block` | `unrefined_t2_fluid_bucket` | `0x8B4500FF` | `done` | `fluiddrop` + T2 `goospread` |
| `refined_t2_fluid_source` | `refined_t2_fluid_block` | `refined_t2_fluid_bucket` | `0x8B0000FF` | `done` | `450 FE/mB` default |
| `unrefined_t3_fluid_source` | `unrefined_t3_fluid_block` | `unrefined_t3_fluid_bucket` | `0x64D5ADFF` | `done` | `fluiddrop` + T3 `goospread` |
| `refined_t3_fluid_source` | `refined_t3_fluid_block` | `refined_t3_fluid_bucket` | `0x40C7C7FF` | `done` | `1300 FE/mB` default |
| `unrefined_t4_fluid_source` | `unrefined_t4_fluid_block` | `unrefined_t4_fluid_bucket` | `0x36484AFF` | `done` | `fluiddrop` + T4 `goospread` |
| `refined_t4_fluid_source` | `refined_t4_fluid_block` | `refined_t4_fluid_bucket` | `0x1B2027FF` | `done` | `4000 FE/mB` default |

## 3. Items (186 / 186)

| Group | Count | Status | Notes |
| --- | ---: | --- | --- |
| Block items | 55 | `done` | All 57 non-fluid blocks minus `goopatternblock` and `eclipsegateblock` |
| Resources (`raw_*`, `*_ingot`, `celestigem`, `coal_t1..4`, catalysts, `time_crystal`) | 14 | `done` | `coal_t1..4` `MITX.fuel_burn_ticks` (`4800/14400/43200/129600`); `polymorphic_catalyst` uses `MITX_FLAG_ITEM_ENTITY_FLUID_EVENT` |
| Gadgets, wands, canisters | 16 | `done` | Behavior breakdown in Section 6 |
| Smithing templates (`template_{ferricore,blazegold,celestigem,eclipsealloy}`) | 4 | `done` | Native `SmithingTemplateItem` (`MSMT`) with localized tooltips and cycling vanilla slot sprites + 31 `smithing_transform` recipes |
| Fluid buckets | 11 | `done` | `ITEM_BUCKET`, `craftRemainder = minecraft:bucket`, clean-room 2-layer mask |
| Tools (`ferricore`/`blazegold`/`celestigem`/`eclipsealloy` + 2 paxels) | 22 | `done` | Exact `GooTier` stats, `custom_model_data` `_active` toggle, `justdirethings:mineable/paxel`, `MIT2` `BLOCK_TRANSFORMER` (`minecraft:axe`, `minecraft:shovel`, `minecraft:hoe`; paxels combine native `minecraft:axe` with shovel path-flattening and campfire dousing), Blazegold `MITX_FLAG_ITEM_ENTITY_FLUID_EVENT` |
| Bows (`bow_{ferricore,blazegold,celestigem,eclipsealloy}`) | 4 | `done` | Native `MIT2` v2 `ITEM_BASE_BOW` with exact upstream draw speeds (`20/17/14/10` ticks), pulling `items/*.json`, and `justdirearrow` ability shots |
| Armor (4 tiers x 4 slots) | 16 | `done` | Exact `ArmorTiers`, `equipment/*.json`, 11 vanilla `minecraft:trim_material` models each, Blazegold `LAVAREPAIR` |
| Upgrades (`upgrade_blank` + 43 `upgrade_*`) | 44 | `done` | All 44 registered with tooltips, installable in the vanilla Smithing Table via `marrow:custom_smithing`, refunded on tool/armor break |

## 4. Entities (8 / 8)

| Entity ID | Base / Flags | Status | Notes |
| --- | --- | --- | --- |
| `portal_entity` | `ENT_NON_LIVING` | `done` | Player and non-player entity teleport (`WorldWrite.entity_teleport`, cross-dimension on V2, respects `#c:teleporting_not_supported`), momentum, chunk-force, 3D rings |
| `time_wand_entity` | `ENT_NON_LIVING` | `done` | Spawned/despawned with active `TimeAccelNode`s; drives JDT blocks, `WorldWrite.tick_block_entity` (`BE_FLAG_HAS_TICKER`), and `WorldWrite.random_tick_block` (`2x..256x`) |
| `paradox_entity` | `ENT_NON_LIVING` | `done` | Spawned/despawned with active `ParadoxAnomaly`s; growing/shrinking 3D wireframe + looping/stoppable `paradox_ambient` client voice |
| `justdireareaeffectcloud` | `ENT_NON_LIVING` | `done` | Spawned by `LINGERING` `justdirearrow` hits; shrinking radius, periodic `entity_effect_ex` application (including `turtle_master`), and particles |
| `decoy_entity` | `ENT_SUMMONABLE \| ENT_MOB_RENDERER` | `done` | 200-tick lifetime, redirects mobs within 10 blocks via `WorldWrite.entity_set_target`, native `MobRenderer` shadow/nametag/hurt + humanoid `minecraft:mannequin` via `Gpu.world_entity_draw` |
| `creature_catcher` | `ENT_BASE_THROWN_WEAPON` | `done` | Thrown via `spawn_projectile_ex`; `.ProjectileEvent` captures non-denied mobs via `WorldRead.entity_save_nbt` (capped at `16,000` bytes under `SNBT_MAX_BYTES = 16,384`, see `MarrowMC/marrow#907`), releases via `spawn_entity_nbt`, refunds on miss/deny/failure |
| `portal_projectile` | `ENT_BASE_THROWN_WEAPON` (`NO_GRAVITY`) | `done` | Fired by `portalgun` and `portalgun_v2`; opens linked portal (and V2 favorite partner) on `PROJ_EV_HIT_BLOCK` |
| `justdirearrow` | `ENT_BASE_ARROW` (`TICK_HOOK`) | `done` | Real `AbstractArrow` + `ArrowRenderer` supporting `POTIONARROW`, `SPLASH`, `LINGERING`, `HOMING`, `EPICARROW`, `PHASE`, and `Power`/`Flame`/`Infinity` |

## 5. Machines & Block Entity Behaviors (30 / 30)

| ID | Status | Notes |
| --- | --- | --- |
| `gooblock_tier1..4` (4) | `done` | Revival, 15 `goospread` recipes, reducers `1/2/5/10`, death chance, 12-stage `goopatternblock` `Gpu.world_block_draw` overlay + progress cage and `%` label |
| `goosoilbe` (T1..T4 soil) | `done` | Hydration, growth boost, tall-crop harvest, and arbitrary mature crop `WorldWrite.roll_block_loot` + replant routed into bound inventory (T3/T4) or fault-safe drop |
| `eclipsegatebe` | `done` | 100-tick restore with `WorldRead.block_can_survive` (grace window for supporting blocks, then rolls loot instead of placing invalid floating blocks) + translucent fading `Gpu.world_block_draw` |
| `itemcollector` | `done` | Area, filter, redstone, `PortBus` + vanilla container atomic insert, 3D wireframe, fault-safe `pending_drops` refund |
| `generatort1` | `done` | Live `WorldRead.item_fuel_info` (all vanilla, JDT, and modded/datapack `COOKING_FUEL` items), `2/4/8/16x` JDT coal multipliers, `fuel_canister`, FE push |
| `generatorfluidt1` | `done` | 4,000 mB tank, bucket/canister drain, `refined_t2/t3/t4` (`450/1300/4000 FE/mB`), FE push |
| `energytransmitter` | `done` | 1M FE, slot-0 item charging, wireless FE with distance loss, 3D beams, `PortBus` |
| `experienceholder` | `done` | Orb collection, exact level+progress XP `+1/+10/+All/-1/-10/-All`, `20 mB/XP` `PortBus` fluid, owner-only |
| `playeraccessor` | `done` | Owner-bound 6-face `Main/Armor/Offhand/None` mapping via dynamic `PortBus`, `META_ID_INVALID`-safe |
| `inventory_holder` | `done` | 41 slots, `Send/Pull/Swap/Save`, canonical `MCP1` persistence for both `items` and `saved_slots` |
| `droppert1`, `droppert2` (2) | `done` | 1/9 slots, drop count, pickup delay, T2 FE/area/filter |
| `sensort1`, `sensort2` (2) | `done` | Block/entity/air, `==/>/<`, threshold, weak/strong `redstone_set_sided`, T2 FE/area |
| `blockbreakert1`, `blockbreakert2` (2) | `done` | Slot-0 tool harvest check (`block_tool_check_for`), Fortune/Silk Touch/BE loot (`roll_block_loot`), XP (`block_spawn_after_break`), tool durability/FE drain with upgrade refund on break, T2 FE/area/filter |
| `blockplacert1`, `blockplacert2` (2) | `done` | Stateful/oriented/BE placement via `WorldWrite.synthetic_player_act` (`SYNTH_FLAG_BLOCK_ITEM_ONLY`), overflow drop/queue, T2 FE/area/filter/direction |
| `clickert1`, `clickert2` (2) | `done` | Full `WorldWrite.synthetic_player_act` execution (right/left/hold, block/entity/both, sneak, `#justdirethings:noautoclick`, overflow drop/queue, T2 FE/area/filter/direction) |
| `blockswappert1`, `blockswappert2` (2) | `done` | Wrench linking, `#justdirethings:swapper_deny`, atomic `BlockEntity` NBT swap (`block_entity_nbt` + `SET_BLOCK_SKIP_BE_SIDEEFFECTS` + rollback on failure), player and cross-dim non-player `entity_teleport` |
| `fluidplacert1`, `fluidplacert2` (2) | `done` | `WorldWrite.fluid_place_block` (source placement, waterlogging `LiquidBlockContainer`, evaporation, End-only `unstable_portal_fluid`) |
| `fluidcollectort1`, `fluidcollectort2` (2) | `done` | `WorldWrite.fluid_pickup_block` (simulate-then-commit for sources and waterlogged `BucketPickup` blocks) |
| `paradoxmachine` | `done` | Ore block + sanitized living entity snapshot/restore (`entity_save_nbt` capped at `16,000` bytes), atomic FE + `time_fluid`, paradox energy + `paradox_entity` anomaly, `Ghost:ON/OFF` `world_block_draw` + `world_entity_draw` preview |

## 6. Gadgets, Wands & Canisters (16 / 16)

| Item | Status | Notes |
| --- | --- | --- |
| `fuel_canister` | `done` | GUI, weighted multiplier, `item_fuel_info`, `#justdirethings:deny_fuel_canister`, `MITX_FLAG_DYNAMIC_FUEL` + per-stack `minecraft:cooking_fuel` SNBT in vanilla furnaces (stateful remainder via `CRAFT_KIND_FUEL_CONSUME`), `generatort1`, `pocket_generator` |
| `pocket_generator` | `done` | GUI, locked backing slot, `item_fuel_info` + reload-safe nested `fuel_canister` `MCP1`, charges powered items |
| `ferricore_wrench` | `done` | Rotates JDT 6-way machines, rotates vanilla/modded blocks via `block_state_transform` (`BLOCK_ROT_CW_90`), links `blockswappert1/t2`, sneak-RMB clear |
| `totem_of_death_recall` | `done` | Binds on `PlayerDeath`, returns on `PlayerRespawn`, glint when bound, hold 20 ticks to teleport |
| `blazejet_wand` | `done` | `AIRBURST` (1..2) + `LAVAREPAIR` |
| `voidshift_wand` | `done` | `AIRBURST` (1..4), `VOIDSHIFT` (1..30), 10k FE |
| `eclipsegate_wand` | `done` | `AIRBURST` (1..8), `VOIDSHIFT` (1..60), `ECLIPSEGATE` (1..20), 100k FE |
| `time_wand` | `done` | `2x..256x` on JDT blocks, vanilla/modded ticking BEs (`tick_block_entity`, `EV_FLAG_USE_FIRST`), and random-ticking crops/budding blocks (`random_tick_block`), `#justdirethings:tick_speed_deny`, `time_fluid` scoop, `MITD` v2 dual FE + fluid bar |
| `creaturecatcher` | `done` | Thrown capture/release via `.ProjectileEvent` + `entity_save_nbt` (refuses `> 16,000` bytes cleanly so mobs are never voided, `MarrowMC/marrow#907`), filled 3D stasis-core model + glint + `max_stack_size: 1`, tooltip, and 3D `Gpu.world_entity_draw` release preview (see Section 9 for `#906` cosmetic note) |
| `machinesettingscopier` | `done` | Sneak-RMB copy, RMB paste, 6-category mask GUI |
| `portalgun` | `done` | LMB/RMB `portal_projectile` linked portals, sneak-RMB clear, chunk-force, player and non-player entity teleport |
| `portalgun_v2` | `done` | Cross-dim player and non-player portals, `portal_fluid` scoop, clean-room favorites GUI, `MITD` v2 dual FE + fluid bar |
| `fluid_canister` | `done` | 8,000 mB scoop/place via `fluid_pickup_block`/`fluid_place_block` (including waterlogging), `custom_model_data` fullness+tint, dynamic `BAR_COLOR_FROM_CUSTOM_DATA` |
| `potion_canister` | `done` | GUI + 1,000 mB absorb/extract (`glass_bottle`), `ItemDetails.potion_hash` + `WorldRead.potion_list`/`potion_id` effect/duration/amplifier/color decode, dynamic tinted bar, reload-safe canonical potion hash, feeds bow abilities |
| `polymorphic_wand` | `done` | `POLYMORPH_RANDOM`, `polymorphic_fluid` scoop, `LAVAREPAIR`, `MITD` v2 secondary fluid bar |
| `polymorphic_wand_v2` | `done` | `POLYMORPH_RANDOM` + `POLYMORPH_TARGET` (sneak-RMB saves sanitized mob snapshot, RMB transforms, `#justdirethings:polymorphic_target_deny`), `MITD` v2 dual FE + fluid bar |

## 7. Abilities (49 / 49)

- **All 49 abilities `done`:** `MOBSCANNER` (with `Gpu.set_entity_glow_overrides`), `OREMINER`, `ORESCANNER`, `LAWNMOWER`, `SKYSWEEPER`, `TREEFELLER`, `LEAFBREAKER`, `RUNSPEED`, `WALKSPEED`, `STEPHEIGHT`, `JUMPBOOST`, `MINDFOG` (`TRAIT_STAT_MOB_DETECT_RANGE_MULT`), `INVULNERABILITY`, `POTIONARROW`, `SMELTER` (`WorldRead.match_cooking` in `.LootModify` + AOE mining), `SMOKER` (`WorldRead.match_cooking`), `HAMMER` (3/5/7 break + cumulative hardness speed scaling via `player_set_break_speed_mult`), `LAVAREPAIR` (`ENTITY_EVENT_ITEM_IN_FLUID` in lava source), `CAUTERIZEWOUNDS`, `AIRBURST`, `SWIMSPEED` (`TRAIT_STAT_SWIM_SPEED_MULT`), `GROUNDSTOMP`, `EXTINGUISH`, `STUPEFY` (`entity_set_target` clear + ignore), `SPLASH`, `POLYMORPH_RANDOM`, `DROPTELEPORT` (container binding + `.LootModify` and AOE `roll_block_loot` routing), `VOIDSHIFT`, `NEGATEFALLDAMAGE`, `NIGHTVISION` (`Gpu.set_lightmap_brightness`), `ELYTRA` (`TRAIT_CAN_GLIDE` + `minecraft:fly_into_wall` immunity), `DECOY` (`decoy_entity` + `entity_set_target`), `LINGERING` (`justdireareaeffectcloud`), `HOMING`, `WATERBREATHING` (`entity_set_air_supply` refill below 50%), `OREXRAY`, `GLOWING`, `INSTABREAK` (`player_set_break_speed_mult`), `ECLIPSEGATE`, `DEATHPROTECTION`, `DEBUFFREMOVER` (`entity_effects` + `entity_effect_ex` removal of non-beneficial, non-neutral effects), `EARTHQUAKE`, `NOAI` (`ENT_CTRL_NO_AI` with auto-clear + `#justdirethings:no_ai_deny`), `FLIGHT` (`MOVE_ALLOW_FLIGHT` + `TRAIT_NO_AIR_MINE_PENALTY` 5x airborne mining speed), `LAVAIMMUNITY` (exact `lava`/`in_fire`/`on_fire` via `combat_damage_extra`), `PHASE` (`TRAIT_PHASE_WALLS` honoring `#marrow:phase_deny` -> `#justdirethings:phase_deny` + `in_wall` immunity), `TIMEPROTECTION`, `POLYMORPH_TARGET`, `EPICARROW`.
- **Unpowered `PoweredTool` gating:** Survival `0`-FE Celestigem/Eclipse Alloy tools mine at `0.0x` speed, deal `1.0` bare-hand melee damage, and refuse to fire powered bows.
- **Upgrade refund on break:** `EV_FLAG_ITEM_BROKEN` refunds all installed `upgrade_*` items (and preserves same-tick `SMELTER`/`DROPTELEPORT` on the breaking swing).
- **Vanilla Smithing Table recipes:** All 151 `ability` recipes (empty template slot) and 2 `paxel` merge recipes (combining FE, abilities, bindings, and compatible max-level enchantments) run via `marrow:custom_smithing` and `.CraftEval`.

## 8. GUIs, HUD, Config, Audio & Localization

- **8 native Minecraft `MarrowScreen`s:** `SCREEN_MACHINE` (all 24 machines + Area & Filter side drawers + Paradox `Ghost:ON/OFF` and `B:/E:` counts), `SCREEN_FUEL_CANISTER`, `SCREEN_POCKET_GEN`, `SCREEN_POTION_CANISTER` (tinted bar + decoded potion ID), `SCREEN_TOOL_SETTINGS` (held + offhand + 4 armor slots, sliders, `[Key]` keybind capture, `[Use]` trigger, `[ON/OFF]`), `SCREEN_COPIER`, `SCREEN_PORTAL_V2` (clean-room replacement for quarantined `AdvPortalRadialMenu.java`), `SCREEN_CONFIG` (`OPEN_CONFIG`, `has_config_screen: true`).
- **HUD:** `AbilityCooldownOverlay` (sharp translucent plate, configurable `overlay_x_position`/`overlay_y_position`, hidden when any screen is open).
- **Config:** All upstream `Config.java` scalar/boolean options + 49 per-ability toggles in `config.blood` with clamping and `.bcfg` persistence.
- **Audio:** `beep`, `portal_gun_open`, `portal_gun_close`, and looping/stoppable `paradox_ambient` via `Ui.play_client_sound_voice` (`SOUND_LOOP` / `SOUND_UPDATE` / `SOUND_STOP`).
- **Locales:** All 6 upstream locales (`en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`) migrated (em dashes normalized).

## 9. Rendering, Visuals & Known Deferrals

- **Done:** All 68 blockstates (including `26.4.1` `goosoil_tier1..4`), 186 `items/*.json` (zero `neoforge:` or custom properties), 4 `equipment/*.json`, 32-frame animated rainbow polymorphic fluid, 12-stage `goopatternblock` `Gpu.world_block_draw` overlay, fading `eclipsegateblock` ghost block overlay, `paradoxmachine` translucent ghost blocks and ghost entities (`Gpu.world_entity_draw`), `decoy_entity` `MobRenderer` + `minecraft:mannequin`, `MITD` v2 dual stacked FE + fluid bars (`time_wand`, `portalgun_v2`, `polymorphic_wand`, `polymorphic_wand_v2`), `MOBSCANNER` `Gpu.set_entity_glow_overrides`, `creaturecatcher` filled 3D stasis-core model + glint + in-world 3D release preview, 3D area wireframes, Time Wand `2x..256x` label, crimson Energy Transmitter beams, concentric blue/orange/green 3D portal rings, and Paradox anomaly wireframe.
- **Single optional cosmetic deferral (`MarrowMC/marrow#906`):** The in-inventory `marrow:entity_item` `SpecialModelRenderer` miniature mob icon inside a filled `creaturecatcher` is deferred in Marrow core (tracked by [MarrowMC/marrow#906](https://github.com/MarrowMC/marrow/issues/906)). Filled catchers render a distinct 3D stasis-core model (`creaturecatcher_filled.json`) with enchantment glint, show `Captured: <name>` in the tooltip, and draw a 3D miniature release preview on the targeted block face via `Gpu.world_entity_draw`.
- **Entity SNBT capture limit (`MarrowMC/marrow#907`):** Because `WorldWrite.spawn_entity_nbt` is capped at `SNBT_MAX_BYTES = 16,384` bytes ([MarrowMC/marrow#907](https://github.com/MarrowMC/marrow/issues/907)), `creaturecatcher`, `polymorphic_wand_v2`, and `paradoxmachine` enforce `MAX_CAPTURED_SNBT_BYTES = 16,000` and cleanly refuse oversized entities without despawning or voiding them.
