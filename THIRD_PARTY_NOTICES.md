# Third-Party Notices

This repository is an **unofficial, clean-room Marrow port** of **Just Dire Things**,
written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made
by, endorsed by, or affiliated with Direwolf20, Direwolf20-MC, or the upstream Just Dire
Things contributors.

## Upstream: Just Dire Things

- **Repository:** https://github.com/Direwolf20-MC/JustDireThings
- **Author / Copyright:** Copyright (c) 2023 Direwolf20-MC (and upstream contributors)
- **Branch / Version:** `main` (`mod_version=1.6.11`, MC `26.1.2`, 7 commits ahead of tag `v1.6.11` `c2d7302013ec5a7b56efb68492d0bba6aa4e9a17`)
- **Pinned commit SHA:** `596d7800b2f05662cbb7b8d199555ea1d79c03e5` (2026-08-08)
- **License:** MIT License, preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)
- **Root `LICENSE.txt` Git blob SHA-1:** `86774466b55cb9a8341682720c411757316eeedd`

## License Audit Summary

- Root `LICENSE.txt`, `gradle.properties` (`mod_license=MIT`), and `src/main/resources/META-INF/neoforge.mods.toml` all declare the MIT License.
- Full recursive scan of all 2,871 tracked files found zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `LICENSE.ASSETS` files, and zero bundled font files.
- Full scan of all 468 PNG files found zero `tEXt`/`iTXt` copyright, license, or third-party attribution metadata chunks.
- Both `.ogg` audio files (`beep.ogg`, 0.181 s stereo Vorbis 44.1 kHz, 13,983 bytes; `paradox_running.ogg`, 34.006 s mono Vorbis 48 kHz, 171,447 bytes) carry no third-party or non-permissive Vorbis comment tags and are distributed under the repository MIT License.
- Four upstream Java files carry third-party attribution comments and were **strictly quarantined** (only comment headers were scanned; their implementation bodies were never read, copied, or translated):
  - `src/main/java/com/direwolf20/justdirethings/client/screens/AdvPortalRadialMenu.java` (adapted from Vazkii's Psi, Psi License)
  - `src/main/java/com/direwolf20/justdirethings/client/renderers/shader/ShaderTexture.java` (borrowed from `Buuz135/Replication` PR #1, Jared and Buuz135)
  - `src/main/java/com/direwolf20/justdirethings/util/FakePlayerUtil.java` (adapted from Shadows' Click Machine)
  - `src/main/java/com/direwolf20/justdirethings/util/UsefulFakePlayer.java` (adapted from Shadows' Click Machine)
- All Marrow screens (including the Advanced Portal Gun favorites menu), renderers, and machine logic are written from scratch in Blood using Marrow's native `kit_vanilla`, `marrow.Ui`, and Renderpearl/MRHI `marrow.Gpu` APIs.
- Zero other upstream Java files contain non-MIT license headers.

## Imported and Migrated Upstream Resources (MIT)

- Blockstates (68), block and item models, equipment definitions (4, with missing `humanoid_baby` layer removed), and `26.4.1` client item definitions (186, normalized from NeoForge/custom properties to vanilla `minecraft:custom_model_data`, `minecraft:trim_material`, and 2-layer `item/generated` bucket and canister models).
- Block, item, entity, particle, and GUI button/overlay/bar textures, plus `icon.png` (copy of `textures/item/fuel_canister.png`).
- `textures/block/fluid_source_polymorphic.png` and `fluid_flowing_polymorphic.png` (32-frame hue-cycled animated sprites derived from upstream MIT `fluid_source.png` and `fluid_flowing.png`, replacing the custom `justdirethings:rainbow_fluid` atlas source).
- `textures/item/bucket_fluid_mask.png` and `bucket_fluid_polymorphic.png` (clean-room MIT 16x16 fluid-fill overlay masks created for this port).
- Sounds (`sounds.json`, `sounds/beep.ogg`, `sounds/paradox_running.ogg`) and `particles/glitter.json`.
- Localizations (`en_us.json`, `ja_jp.json`, `pt_br.json`, `ru_ru.json`, `uk_ua.json`, `zh_cn.json`).
- Data files: 218 vanilla-serializer recipes (142 shaped, 39 shapeless, 31 smithing transform, 3 smelting, 3 blasting) and their matching recipe advancements, 57 block loot tables, all `justdirethings`, `c`, and `minecraft` tags (plus `26.4.1` `supports_*` soil tags for `goosoil_tier1..4` and `justdirethings:mineable/paxel`), plus `data/marrow/tags/block/phase_deny.json`, 153 `marrow:custom_smithing` recipes in `data/justdirethings/recipe/` (151 `ability` + 2 `paxel`, migrated from upstream custom serializers), and 21 custom-serializer recipe definitions stored under `data/justdirethings/marrow_recipe/{goospread,fluiddrop}/` (with 2 `MRCC` category definitions under `data/justdirethings/marrow_recipe_category/`).

## Excluded Upstream Files

- All 542 `src/main/java/**/*.java` source files (including the four quarantined files listed above).
- `assets/justdirethings/shaders/core/portal_entity.{fsh,vsh}` (GLSL shader referencing Ashima Arts Simplex 3D Noise; excluded because Marrow targets Renderpearl/MRHI).
- `assets/minecraft/atlases/blocks.json` (custom `justdirethings:rainbow_fluid` sprite source, replaced by pre-baked animated sprites).
- Vanilla-style GUI container background sheets (`textures/gui/{blockbreakert1,fuelcanister,itemcollector,justinv,justslot,pocketgenerator,settings}.png` and `textures/gui/sprites/background.png*`), replaced with native Marrow `kit_vanilla` 9-slice bevels.
- `patchouli_books/**` (329 files), `data/justdirethings/patchouli_books/**`, and `my_book_recipe_shapeless.json` (optional external Patchouli guidebook).
- `data/neoforge/data_maps/item/furnace_fuels.json` (migrated to native `MITX.fuel_burn_ticks` / `DataComponents.COOKING_FUEL`), `data/forge/loot_modifiers/global_loot_modifiers.old`, `mixins.justdirethings.json`, `META-INF/`, `.cache/`, and Gradle build files.