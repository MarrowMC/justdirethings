# Just Dire Things Parity Manifest (`PARITY.md`)

- **Upstream:** `Direwolf20-MC/JustDireThings` (`main`, `mod_version=1.6.11`, MC `26.1.2`, commit `596d7800b2f05662cbb7b8d199555ea1d79c03e5`, MIT)
- **Target:** Standalone Marrow (`snap-0da5f683`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x2CEA475E2679A569` (re-checked from `snap-a9c13590`; `#713` resolved `GAP-EXP-00` and added `OP_WR_MATCH_COOKING`/`MobRenderer`, `#718` added `BlockState` world draw, queued to adopt on resume alongside `GAP-JDT-01..08`)), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `justdirethings` (exact upstream match)
- **Gate status:** `BLOCKED_ON_CORE` (untagged; zero stubs, zero fake fallbacks)

## Summary Counts

| Surface | Upstream Count | `done` | `blocked` | `n/a` | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| Blocks (incl. 11 fluid blocks) | 68 | 68 | 0 | 0 | All 68 registered in `MCNT` with exact states, shapes, sounds, and `26.4.1` models |
| Fluids (unified `26.4.1` `FlowingFluid`) | 11 | 11 | 0 | 0 | Upstream 22 source+flowing collapse to 11 unified `TBL_FLUID` + `MFLX` |
| Items (incl. 55 block-items, 11 buckets) | 186 | 186 | 0 | 0 | All 186 registered in creative tab with `26.4.1` `items/*.json` |
| Entities | 8 | 1 | 7 | 0 | 4 registered (`portal_entity`, `decoy_entity`, `creature_catcher`, `portal_projectile`); see Section 4 |
| Machine & BE behaviors | 30 | 20 | 10 | 0 | Partial/blocked rows annotated with exact `GAP-*` IDs |
| Gadget / item behaviors | 16 | 10 | 6 | 0 | See Section 6 |
| Tool & armor abilities | 49 | 26 | 23 | 0 | See Section 7 |
| Recipes (vanilla serializers) | 218 | 218 | 0 | 0 | 142 shaped, 39 shapeless, 31 smithing transform, 3 smelting, 3 blasting |
| Recipes (custom serializers) | 174 | 21 | 153 | 0 | 15 `goospread` + 6 `fluiddrop` done; 151 `ability` + 2 `paxel` blocked on `GAP-JDT-02` |
| Loot tables | 57 | 57 | 0 | 0 | All 57 migrated |
| Sounds | 4 | 3 | 1 | 0 | `paradox_ambient` looping voice blocked on `GAP-IJ-03` |
| Keybinds | 2 | 2 | 0 | 0 | `toggle_tool` (`V`), `tool_ui` (unbound) |
| Commands | 0 | 0 | 0 | 0 | Upstream registers none |
| Locales | 6 | 6 | 0 | 0 | `en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn` |
| External Patchouli book | 1 | 0 | 0 | 1 | Optional external mod dependency (`329` files excluded) |

## 1. Blocks (68 / 68 registered)

| Group | IDs | Count | Status | Notes |
| --- | --- | ---: | --- | --- |
| Goo blocks | `gooblock_tier1..4` (`alive=false\|true`) | 4 | `done` | Fungus sound, `2.0f`, immovable, revival + 6-side spread (`1/2/5/10x`); textured `goopatternblock` overlay in Section 9 |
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

## 3. Items (186 / 186 registered)

| Group | Count | Status | Notes |
| --- | ---: | --- | --- |
| Block items | 55 | `done` | All 57 non-fluid blocks minus `goopatternblock` and `eclipsegateblock` |
| Resources (`raw_*`, `*_ingot`, `celestigem`, `coal_t1..4`, catalysts, `time_crystal`) | 14 | `done` | `coal_t1..4` `MITX.fuel_burn_ticks` (`4800/14400/43200/129600`) |
| Gadgets, wands, canisters | 16 | `done` | Behavior breakdown in Section 6 |
| Smithing templates (`template_{ferricore,blazegold,celestigem,eclipsealloy}`) | 4 | `done` | Duplication + 31 `smithing_transform` recipes work; `SmithingTemplateItem` tooltip in `GAP-SW-12` |
| Fluid buckets | 11 | `done` | `ITEM_BUCKET`, `craftRemainder = minecraft:bucket`, clean-room 2-layer mask |
| Tools (`ferricore`/`blazegold`/`celestigem`/`eclipsealloy` + 2 paxels) | 22 | `done` | Exact `GooTier` stats, `custom_model_data` `_active` toggle, `justdirethings:mineable/paxel` |
| Bows (`bow_{ferricore,blazegold,celestigem,eclipsealloy}`) | 4 | `done` | Registered + pulling `items/*.json`; shooting/draw-speed in `GAP-SW-02`/`GAP-MA-01` |
| Armor (4 tiers x 4 slots) | 16 | `done` | Exact `ArmorTiers`, `equipment/*.json`, 11 vanilla `minecraft:trim_material` models each |
| Upgrades (`upgrade_blank` + 43 `upgrade_*`) | 44 | `done` | All 44 registered with tooltips |

## 4. Entities (8)

| Entity ID | Registered | Status | Notes |
| --- | --- | --- | --- |
| `portal_entity` | yes (`ENT_NON_LIVING`) | `blocked:GAP-RFTB-04` | Player teleport + momentum + chunk-force + 3D rings work live; cross-dim non-player entity teleport blocked |
| `decoy_entity` | yes (`MarrowEntity`) | `blocked:GAP-JDT-04,GAP-ART-02` | Needs `Mob.setTarget` for all mobs + player-skin humanoid renderer |
| `creature_catcher` | yes (`ENT_BASE_THROWN_ITEM`) | `blocked:GAP-JDT-01,GAP-SW-01` | Needs `.ProjectileEvent` + `entity_save_nbt` |
| `portal_projectile` | yes (`ENT_BASE_THROWN_ITEM`) | `blocked:GAP-SW-01` | Needs `.ProjectileEvent` (working slice raycasts portal placement directly) |
| `justdirearrow` | deferred | `blocked:GAP-SW-01` | Needs `MENB` v2 `AbstractArrow` |
| `time_wand_entity` | deferred | `blocked:GAP-EXP-00,GAP-JDT-03,GAP-MA-03` | Tracked in `JdtWorld.accels` + 3D `2x..256x` label for JDT blocks |
| `paradox_entity` | deferred | `blocked:GAP-EXP-00,GAP-IJ-03` | Tracked in `JdtWorld.anomalies` + 3D wireframe |
| `justdireareaeffectcloud` | deferred | `blocked:GAP-EXP-00,GAP-SW-01` | Deferred pending `GAP-EXP-00` and `LINGERING` arrow |

## 5. Machines & Block Entity Behaviors (30)

| ID | Status | Notes |
| --- | --- | --- |
| `gooblock_tier1..4` (4) | `done` | Revival, 15 `goospread` recipes, reducers `1/2/5/10`, death chance, 3D progress cage (textured overlay: `GAP-BG2-03`) |
| `goosoilbe` (T1..T4 soil) | `blocked:GAP-BG2-04` | Hydration, growth boost, tall-crop bound-inv routing, and vanilla crop drop+replant work; arbitrary crop `roll_block_loot` into bound inv blocked |
| `eclipsegatebe` | `blocked:GAP-BG2-04` | 100-tick restore works; `canSurvive` check on restore blocked (plus `GAP-BG2-03` ghost render) |
| `itemcollector` | `done` | Area, filter, redstone, `PortBus` + vanilla container atomic insert, 3D wireframe |
| `generatort1` | `blocked:GAP-MA-04` | All 9 JDT + vanilla fuels + `fuel_canister` + FE push work; arbitrary modded `COOKING_FUEL` blocked |
| `generatorfluidt1` | `done` | 4,000 mB tank, bucket/canister drain, `refined_t2/t3/t4` (`450/1300/4000 FE/mB`), FE push |
| `energytransmitter` | `done` | 1M FE, slot-0 item charging, wireless FE with distance loss, 3D beams, `PortBus` |
| `experienceholder` | `done` | Orb collection, exact level+progress XP `+1/+10/+All/-1/-10/-All`, `20 mB/XP` `PortBus` fluid, owner-only |
| `playeraccessor` | `done` | Owner-bound 6-face `Main/Armor/Offhand/None` mapping via dynamic `PortBus` |
| `inventory_holder` | `done` | 41 slots, `Send/Pull/Swap/Save`, metadata-preserving conservation |
| `droppert1`, `droppert2` (2) | `done` | 1/9 slots, drop count, pickup delay, T2 FE/area/filter |
| `sensort1`, `sensort2` (2) | `done` | Block/entity/air, `==/>/<`, threshold, weak/strong `redstone_set_sided`, T2 FE/area |
| `blockbreakert1`, `blockbreakert2` (2) | `blocked:GAP-MR-03,GAP-BG2-04` | Breaks non-protected blocks + drops loot + T2 FE/area/filter; slot-0 tool Fortune/Silk/tier/XP blocked |
| `blockplacert1`, `blockplacert2` (2) | `blocked:GAP-MR-01` | Places `BlockItem`s + T2 FE/area/filter; stateful/oriented/BE placement blocked |
| `clickert1`, `clickert2` (2) | `blocked:GAP-MR-01` | Full GUI, settings, slots, `PortBus`, persistence; fake-player click execution blocked |
| `blockswappert1`, `blockswappert2` (2) | `blocked:GAP-BG2-01,GAP-RFTB-04` | Wrench linking, non-BE block swap, player swap, anti-dupe; BE NBT swap & cross-dim non-player swap blocked |
| `fluidplacert1`, `fluidplacert2` (2) | `blocked:GAP-MR-05` | Water, lava, + all 11 JDT fluids work; arbitrary third-party/waterlogged `LiquidBlockContainer` blocked |
| `fluidcollectort1`, `fluidcollectort2` (2) | `blocked:GAP-MR-05` | Water, lava, + all 11 JDT fluids work; arbitrary third-party/waterlogged `BucketPickup` blocked |
| `paradoxmachine` | `blocked:GAP-JDT-01,GAP-BG2-03,GAP-MA-06` | Ore block snapshot/restore, FE + `time_fluid`, paradox energy + anomaly work; entity snapshot/restore & ghost preview blocked |

## 6. Gadgets, Wands & Canisters (16)

| Item | Status | Notes |
| --- | --- | --- |
| `fuel_canister` | `blocked:GAP-JDT-06,GAP-MA-04` | GUI, weighted multiplier, `generatort1` & `pocket_generator` work; vanilla furnace burn/remainder blocked |
| `pocket_generator` | `done` | GUI, locked backing slot, burns fuel/`fuel_canister`, charges powered items (modded fuels: `GAP-MA-04`) |
| `ferricore_wrench` | `done` | Rotates JDT 6-way machines, links `blockswappert1/t2`, sneak-RMB clear (vanilla `rotate`: `GAP-BG2-04`) |
| `totem_of_death_recall` | `done` | Binds on `PlayerDeath`, returns on `PlayerRespawn`, glint when bound, hold 20 ticks to teleport |
| `blazejet_wand` | `done` | `AIRBURST` (1..2); `LAVAREPAIR` on `GAP-JDT-08` |
| `voidshift_wand` | `done` | `AIRBURST` (1..4), `VOIDSHIFT` (1..30), 10k FE |
| `eclipsegate_wand` | `done` | `AIRBURST` (1..8), `VOIDSHIFT` (1..60), `ECLIPSEGATE` (1..20), 100k FE |
| `time_wand` | `blocked:GAP-JDT-03,GAP-MA-03,GAP-JDT-08` | Accelerates JDT blocks `2x..256x` + scoops `time_fluid`; vanilla BEs/randomTick & dual bar blocked |
| `creaturecatcher` | `blocked:GAP-JDT-01,GAP-SW-01,GAP-JDT-08` | Registered + model; capture/release NBT, projectile hit, and miniature mob icon blocked |
| `machinesettingscopier` | `done` | Sneak-RMB copy, RMB paste, 6-category mask GUI |
| `portalgun` | `done` | LMB/RMB linked portals, sneak-RMB clear, chunk-force, player teleport (non-player cross-dim: `GAP-RFTB-04`) |
| `portalgun_v2` | `blocked:GAP-RFTB-04,GAP-JDT-08` | Cross-dim player portals, `portal_fluid` scoop, clean-room favorites GUI; non-player teleport & dual bar blocked |
| `fluid_canister` | `done` | 8,000 mB scoop/place (water/lava/11 JDT fluids), `custom_model_data` fullness+tint (3rd-party: `GAP-MR-05`) |
| `potion_canister` | `blocked:GAP-SW-12` | GUI + 1,000 mB bottle absorb/bar; full `PotionContents` effect/color decode blocked |
| `polymorphic_wand` | `done` | `POLYMORPH_RANDOM` + `polymorphic_fluid` scoop (`LAVAREPAIR`: `GAP-JDT-08`) |
| `polymorphic_wand_v2` | `blocked:GAP-JDT-01,GAP-JDT-08` | `POLYMORPH_RANDOM` works; `POLYMORPH_TARGET` snapshot/sanitize & dual bar blocked |

## 7. Abilities (49)

- **Done in working slice (26):** `MOBSCANNER`, `OREMINER`, `ORESCANNER`, `LAWNMOWER`, `SKYSWEEPER`, `TREEFELLER`, `LEAFBREAKER`, `RUNSPEED`, `WALKSPEED`, `STEPHEIGHT`, `JUMPBOOST`, `INVULNERABILITY`, `CAUTERIZEWOUNDS`, `AIRBURST`, `GROUNDSTOMP`, `EXTINGUISH`, `POLYMORPH_RANDOM`, `VOIDSHIFT`, `NEGATEFALLDAMAGE`, `NIGHTVISION` (`Gpu.set_lightmap_brightness`), `OREXRAY`, `GLOWING`, `ECLIPSEGATE`, `DEATHPROTECTION`, `EARTHQUAKE`, `TIMEPROTECTION`.
- **Blocked on core (23):**
  - `MINDFOG`, `STUPEFY`, `NOAI`: `blocked:GAP-JDT-04`
  - `DECOY`: `blocked:GAP-JDT-04,GAP-ART-02`
  - `PHASE`: `blocked:GAP-JDT-05`
  - `WATERBREATHING`: `blocked:GAP-JDT-08`
  - `LAVAREPAIR`: `blocked:GAP-JDT-08`
  - `POLYMORPH_TARGET`: `blocked:GAP-JDT-01`
  - `INSTABREAK`, `HAMMER` (3/5/7 break works; cumulative speed scaling blocked), `FLIGHT` (creative flight works via `MOVE_ALLOW_FLIGHT`; 5x airborne mine speed blocked): `blocked:GAP-JDT-07`
  - `SWIMSPEED`: `blocked:GAP-ART-01`
  - `DEBUFFREMOVER`: `blocked:GAP-ART-04`
  - `SMELTER`, `SMOKER`: `blocked:GAP-ART-06` (built-in vanilla+JDT tables in `recipes.blood`)
  - `ELYTRA` (gliding works via `TRAIT_CAN_GLIDE`; `FLY_INTO_WALL` immunity blocked), `LAVAIMMUNITY` (`COMBAT_FLAG_IS_FIRE` works; exact `lava`/`in_fire`/`on_fire` filter blocked): `blocked:GAP-ART-07`
  - `DROPTELEPORT` (container binding works; `roll_block_loot` routing blocked): `blocked:GAP-BG2-04`
  - `POTIONARROW`, `SPLASH`, `LINGERING`, `HOMING`, `EPICARROW`: `blocked:GAP-SW-01,GAP-SW-02,GAP-SW-12`
- **Upgrade refund on tool/armor break:** `blocked:GAP-MA-05`.
- **Installing upgrades in vanilla Smithing Table (151 recipes) + Paxel merge (2 recipes):** `blocked:GAP-JDT-02` (pure evaluators `eval_ability_smithing` and `eval_paxel_smithing` implemented and tested 151/151 + 2/2).

## 8. GUIs, HUD, Config, Audio & Localization

- **8 native Minecraft `MarrowScreen`s:** `SCREEN_MACHINE` (all 24 machines + Area & Filter side drawers), `SCREEN_FUEL_CANISTER`, `SCREEN_POCKET_GEN`, `SCREEN_POTION_CANISTER`, `SCREEN_TOOL_SETTINGS`, `SCREEN_COPIER`, `SCREEN_PORTAL_V2` (clean-room replacement for quarantined `AdvPortalRadialMenu.java`), `SCREEN_CONFIG` (`OPEN_CONFIG`, `has_config_screen: true`).
- **HUD:** `AbilityCooldownOverlay` (sharp translucent plate, configurable `overlay_x_position`/`overlay_y_position`, hidden when any screen is open).
- **Config:** All upstream `Config.java` scalar/boolean options + 49 per-ability toggles in `config.blood` with clamping and `.bcfg` persistence.
- **Audio:** `beep`, `portal_gun_open`, `portal_gun_close` (`done`); `paradox_ambient` registered and plays one-shot, looping/stoppable voice `blocked:GAP-IJ-03`.
- **Locales:** All 6 upstream locales (`en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`) migrated (em dashes normalized).

## 9. Rendering & Visuals

- **Done:** All 68 blockstates (including `26.4.1` `goosoil_tier1..4`), 186 `items/*.json` (zero `neoforge:` or custom properties), 4 `equipment/*.json`, 32-frame animated rainbow polymorphic fluid, 3D area wireframes, goo progress cages + `%` label, Time Wand `2x..256x` label, crimson Energy Transmitter beams, concentric blue/orange/green 3D portal rings, through-wall scanner highlights, Paradox anomaly wireframe.
- **Blocked:** Textured translucent `BlockState` overlays (`GooBlockRender_Base`, `EclipseGateRenderer`, `ParadoxMachineBER` -> `GAP-BG2-03`), `ParadoxMachineBER` ghost entities (`GAP-MA-06`), `CreatureCatcher` in-item miniature mob (`GAP-JDT-08`), dual FE+fluid item bar (`GAP-JDT-08`).