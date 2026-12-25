# Just Dire Things (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Just Dire Things](https://github.com/Direwolf20-MC/JustDireThings) (`1.6.11`, MIT, by Direwolf20) written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with Direwolf20, Direwolf20-MC, or the upstream Just Dire Things contributors.

## Status: `BLOCKED_ON_CORE` (Untagged Working Slice)

This repository is intentionally **untagged** (no `v0.0.1` release yet) while waiting on missing Marrow core primitives documented in [`PARITY.md`](PARITY.md) (`GAP-JDT-01..08` plus shared in-flight gaps). No stubs, fake workarounds, or legacy mod-loader shims are included.

### Working Today on Standalone Minecraft `26.4.1`

- **Full static content (`MCNT` v1):** 68 blocks, 11 unified `26.4.1` flowing fluids (`TBL_FLUID` + `MFLX`, including animated rainbow Polymorphic Fluid), 186 items in the `Just Dire Things` creative tab (with native `26.4.1` armor trims, `custom_model_data` active/fullness/tint models, and 11 tinted/animated buckets), 4 registered entities, 4 sound events, 2 keybinds (`V` toggle tool, unbound Tool Settings UI), 218 vanilla-serializer recipes and advancements, 57 loot tables, all tags (including `26.4.1` `supports_*` soil tags), and 6 locales (`en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`).
- **Goo, soil, and time crystals:** `gooblock_tier1..4` revival, all 15 `goospread` recipes with exact speed reducers (`1x/2x/5x/10x`) and configurable death chance; `goosoil_tier1..4` hydration, growth boost, and auto-harvest; `time_crystal_budding_block` dimension-attuned stages (`0..3`) and cluster growth.
- **Fluids & fluid-drop crafting:** All 6 `fluiddrop` recipes (with End-only vaporization for `unstable_portal_fluid`), 11 buckets, and `fluid_canister` (8,000 mB scoop/place).
- **Machines & `PortBus`:** All 24 machines with native Minecraft 9-slice beveled GUIs, redstone modes (`Ignored/Low/High/Pulse`), tick speed, direction, area/offset drawer + 3D wireframe overlay, 9-slot ghost filters, dynamic `PortBus` (`item`, `fluid`, `energy`) interop, `generatort1`, `generatorfluidt1`, `energytransmitter` (wireless FE with distance loss + 3D beams), `itemcollector`, `experienceholder` (exact integer XP + `20 mB/XP` fluid port), `droppert1/t2`, `sensort1/t2`, `blockbreakert1/t2`, `blockplacert1/t2`, `fluidplacert1/t2`, `fluidcollectort1/t2`, `blockswappert1/t2`, `playeraccessor`, `inventory_holder` (41 slots + Send/Pull/Swap), and `paradoxmachine` (ore snapshot/restore + anomaly).
- **Gadgets, wands, portals, and gear:** `ferricore_wrench`, `machinesettingscopier`, `fuel_canister` (in JDT generators), `pocket_generator`, `potion_canister`, `totem_of_death_recall`, `time_wand` (2x to 256x on JDT blocks + 3D label), `portalgun` and `portalgun_v2` (linked 3D portals, chunk-forcing, favorites menu), `blazejet_wand`, `voidshift_wand`, `eclipsegate_wand` (100-tick restoring tunnel), `polymorphic_wand` (random polymorph), JDT hoe tilling to `goosoil_tier1..4`, Tool & Armor Settings GUI, cooldown HUD, and `OPEN_CONFIG` config screen.
- **Persistence & safety:** Fail-closed `JDT1` binary world save with `MCP1` `meta_id` remapping across restarts, session-only UI (no ghost screens), locked backing slots on open item-backed containers, and server-authoritative `NetC2s` validation.

### Pending Core Primitives (See `PARITY.md`)

- `GAP-JDT-01`: `WorldRead.entity_save_nbt` (`creaturecatcher`, `paradoxmachine` entities, `polymorphic_wand_v2` target capture)
- `GAP-JDT-02`: `marrow:custom_smithing` (151 `ability` + 2 `paxel` Smithing Table recipes; pure evaluators are already built and tested)
- `GAP-JDT-03` (+ `GAP-MA-03`): `WorldWrite.tick_block_entity` (`time_wand` on vanilla and other-mod block entities)
- `GAP-JDT-04`: General `Mob` AI & target control (`NOAI`, `DECOY`, `STUPEFY`, `MINDFOG`)
- `GAP-JDT-05`: `TRAIT_PHASE_WALLS` (`PHASE` wall phasing)
- `GAP-JDT-06`: Dynamic furnace fuel burn-time & stateful remainder (`fuel_canister` in vanilla furnaces)
- `GAP-JDT-07`: Dynamic per-target mining speed (`INSTABREAK`, `HAMMER` speed scaling, `FLIGHT` 5x, unpowered `PoweredTool`)
- `GAP-JDT-08`: `entity_set_air_supply` (`WATERBREATHING`), `MITD` v2 secondary fluid bar, `ItemEntity` in-fluid event (`LAVAREPAIR`, distant water `fluiddrop`), `creaturecatcher` miniature entity icon
- Shared in-flight gaps: `GAP-EXP-00`, `GAP-BG2-01/03/04`, `GAP-MR-01/03/05`, `GAP-RFTB-04/05`, `GAP-ART-01/02/04/06/07`, `GAP-SW-01/02/12`, `GAP-MA-01/03/04/05/06`, `GAP-IJ-03`.

## License & Attribution

MIT License. See [`LICENSE`](LICENSE), verbatim [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) (including the 4 strictly quarantined upstream Java files).