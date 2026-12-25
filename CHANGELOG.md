# Changelog

All notable changes to the unofficial Marrow port of Just Dire Things are documented here.

## 2026-12-26 v0.0.1

### Highlights

- **Full Standalone Just Dire Things Port**: Play all 68 blocks, 11 custom fluids, 186 items, 8 entities, 24 machines, 16 gadgets, and 49 tool and armor abilities on unmodified Minecraft `26.4.1` (unofficial clean-room port of `Direwolf20-MC/JustDireThings` `1.6.11`, MIT). ([`e204426`](https://github.com/MarrowMC/justdirethings/commit/e204426060a1a5e1bf531c7864523c0e670492c1))
- **Vanilla Smithing Table Upgrades and Paxel Merging**: Install all 151 ability upgrades and combine pickaxe, axe, and shovel into a Celestigem or Eclipse Alloy Paxel directly in the vanilla Smithing Table, keeping FE, abilities, and compatible max-level enchantments.
- **Complete Automation and Dynamic Furnace Fuel**: Run Clickers, oriented Block Placers, Fortune and Silk Touch Block Breakers, waterlogging Fluid Placers and Collectors, and `BlockEntity`-safe Block Swappers, and burn `Fuel Canister` directly inside vanilla furnaces without consuming the canister.
- **Entities, Projectiles, and Live 3D Visuals**: Capture and release mobs with `Creature Catcher`, accelerate vanilla furnaces and crops up to `256x` with `Time Wand`, fire `justdirearrow` and `portal_projectile`, see 12-stage goo spread overlays, Paradox Machine ghost blocks and mobs, humanoid `Decoy` entities, and dual stacked FE and fluid item bars.

### Content, Machines & Gameplay

#### Improvements

- Added all 68 blocks, 11 unified `26.4.1` flowing fluids (including 32-frame animated rainbow Polymorphic Fluid), 186 items, 4 native `SmithingTemplateItem`s, 218 vanilla recipes and advancements, 15 `goospread` and 6 `fluiddrop` recipes, 57 loot tables, bundled `c:*` tags, and 6 locales (`en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`). ([`e204426`](https://github.com/MarrowMC/justdirethings/commit/e204426060a1a5e1bf531c7864523c0e670492c1))
- Migrated all 151 ability upgrade recipes and 2 paxel recipes to live `marrow:custom_smithing` (371 total recipes) with enchantment merging and upgrade refunds when a durability-based tool, bow, or armor piece breaks.
- Wired all 8 entities: `portal_entity`, `time_wand_entity`, `paradox_entity`, `justdireareaeffectcloud`, `decoy_entity`, `creature_catcher`, `portal_projectile`, and `justdirearrow`.
- Completed all 24 machines with dynamic `PortBus` (`item`, `fluid`, `energy`) interop: `clickert1/t2` and stateful `blockplacert1/t2` via synthetic-player actions, `blockbreakert1/t2` with tool tier, Fortune/Silk Touch, and XP, `blockswappert1/t2` with atomic `BlockEntity` NBT and cross-dimension entity swapping, `fluidplacert1/t2` and `fluidcollectort1/t2` with waterlogging, `generatort1` with live `COOKING_FUEL`, `goosoil_tier1..4` `roll_block_loot` routing into bound inventories, and `paradoxmachine` ore and sanitized mob snapshot/restore.
- Wired `fuel_canister` dynamic vanilla furnace burning and stateful remainder, `potion_canister` `PotionContents` decoding and bottle fill/drain, `time_wand` acceleration on vanilla ticking block entities and random-ticking crops, `ferricore_wrench` vanilla block rotation, `polymorphic_wand_v2` saved-target polymorph, and `creaturecatcher` capture/release (refusing entities over `16,000` SNBT bytes so mobs are never voided under the `16,384`-byte spawn cap in [MarrowMC/marrow#907](https://github.com/MarrowMC/marrow/issues/907)).
- Added all 49 tool, bow, and armor abilities, including `NOAI`, `DECOY`, `STUPEFY`, `MINDFOG`, `PHASE`, `WATERBREATHING`, `LAVAREPAIR`, `INSTABREAK`, `HAMMER` speed scaling, `FLIGHT` airborne mining speed, `SWIMSPEED`, `DEBUFFREMOVER`, `SMELTER`, `SMOKER`, `DROPTELEPORT`, `ELYTRA` wall-impact immunity, exact `LAVAIMMUNITY`, `0`-FE `PoweredTool` gating, and `POTIONARROW`/`SPLASH`/`LINGERING`/`HOMING`/`EPICARROW` on the 4 bows (`20/17/14/10`-tick draw speeds).
- Hardened persistence and item conservation with `META_ID_INVALID` rejection, cancellable-break rollback, persisted `pending_drops` retry on committed breaks, and canonical `MCP1` remapping across reloads (including `saved_slots` and nested `pocket_generator` fuel).

#### Bug fixes

- Removed a leftover `itemcollector.png.bak` backup file that `marrow pack` refused. ([#1](https://github.com/MarrowMC/justdirethings/pull/1), thanks @G9Pedro!)
- Fixed live player `EntityId` generation tagging (`(1 << 32) | mc_id`) so player-targeted effect inspection, traits, and attribute modifiers apply reliably on live servers.
- Fixed block loot actor lookup in `on_loot_modify` and preserved pre-break tool metadata on the breaking swing so `SMELTER` and `DROPTELEPORT` trigger even on a tool's final durability point.

### UI, Rendering & Audio

#### Improvements

- Added 8 native Minecraft 9-slice beveled screens, including `[Key]` keybind capture and `[Use]` buttons in Tool & Armor Settings, decoded potion name and tinted bar in Potion Canister, and `B:/E:` counts plus `Ghost:ON/OFF` in Paradox Machine.
- Added 12-stage `goopatternblock` spread overlays, fading `eclipsegateblock` ghost blocks, Paradox Machine translucent ghost blocks and ghost entities, humanoid `decoy_entity` rendering, `MOBSCANNER` entity glow overrides, dual stacked FE and fluid bars on `time_wand`, `portalgun_v2`, `polymorphic_wand`, and `polymorphic_wand_v2`, and looping/stoppable `paradox_ambient` audio.
- Added a filled 3D stasis-core model, enchantment glint, `Captured: <name>` tooltip, and in-world 3D release preview for `creaturecatcher`. Note: the optional cosmetic in-inventory `marrow:entity_item` miniature mob icon is deferred pending [MarrowMC/marrow#906](https://github.com/MarrowMC/marrow/issues/906).
