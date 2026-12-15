# Create Blue Skies Compat: 1.18.2 Forge port notes

## Branches and commits

- Base: `1.19.2-forge` at `fb624a8636bb304ae890d2263250c45c9cae48f0`
- Port branch: `1.18.2-forge` (did not exist on origin before this work), head `6065d6f02e36d53b0fc48a8f603f000205992145`
- Port commits (author celsiusqc, no trailers):
  - `715bcc0` Port the mod to Minecraft 1.18.2 Forge
  - `145f6e5` Show the mod version as 1.0.0 in the mod list
  - `6065d6f` Fix the game not starting in the dev client because of an old Flywheel version
- Jar: `create_blue_skies_compat-forge-1.18.2-1.0.0.jar`, sha256 `2c3f41f2fa593befcd4beb5be8294090c8336a8187f01bc689b3f77f5128b8ca`
  (built from `6065d6f` with `./gradlew clean build`; the throwaway test file was removed first and the jar was checked to contain no test classes)

## Toolchain

- Minecraft 1.18.2, Forge **1.18.2-40.2.34** (newest 40.2.x on maven.minecraftforge.net, as the brief asked). Note: Forge marks 40.3.0 as "recommended" and 40.3.12 as "latest" for 1.18.2. mods.toml accepts `[40,)`, so players on 40.3.x are fine.
- ForgeGradle `5.1.+` (resolved by Gradle), Gradle 7.6.4 wrapper (unchanged from base), official mappings 1.18.2, Java 17 toolchain. Gradle ran on OpenJDK 17.0.21.

## Dependencies (compile + dev runtime only, none bundled in our jar)

All from https://www.cursemaven.com, remapped with `fg.deobf`:

| Mod | Version | Coordinates | Scope |
|---|---|---|---|
| Create | 0.5.1.i | `curse.maven:create-328085:5797603` | implementation |
| Blue Skies | 1.3.12 | `curse.maven:blue-skies-312918:3788736` | implementation |
| Structure Gel API | 2.4.8 | `curse.maven:structure-gel-api-378802:4804138` | runtimeOnly |
| Flywheel | 0.6.11-107 | none: comes from inside the Create jar | (see below) |
| JEI | skipped | not needed to compile; mods.toml lists it as optional | none |

**Flywheel deviation from the brief.** The brief listed Flywheel 0.6.8.a (file 4341461). Create 0.5.1.i declares `flywheel [0.6.11,0.6.12)` (side CLIENT) and already ships `flywheel-forge-1.18.2-0.6.11-107.jar` inside itself (`META-INF/jarjar/`). With 0.6.8.a on the classpath the server still started, but the client crashed at startup:

```
[main/ERROR] [ne.mi.fm.lo.ModSorter/LOADING]: Missing or unsupported mandatory dependencies:
	Mod ID: 'flywheel', Requested by: 'create', Expected range: '[0.6.11,0.6.12)', Actual version: '0.6.8.a'
[Render thread/FATAL] [ne.mi.fm.ModLoader/CORE]: Error during pre-loading phase
	Failure message: Mod create requires flywheel 0.6.11 or above, and below 0.6.12
```

So the separate Flywheel dependency was removed (commit `6065d6f`); the dev runs now load Flywheel 0.6.11-107 from the Create jar. **For players: do not install Flywheel separately with Create 0.5.1.i on 1.18.2; Create already includes the right one.**

## Version strings checked inside the dependency jars

- Create 1.18.2 jar: mods.toml `version="${file.jarVersion}"`, MANIFEST `Implementation-Version: 0.5.1.i`. Our range: `create [0.5.1.f,)`.
- Blue Skies 1.18.2 jar: mods.toml `version="${file.jarVersion}"`, MANIFEST `Implementation-Version: 1.3.12`. Our range: `blue_skies [1.3.12,)`.
- JEI optional: `jei [10,)` (JEI for 1.18.2 is 10.x).

## Changes made (full list)

Java: **no changes needed.** The 3 Java files compile unchanged against Forge 40.2.34: `Item.Properties().tab(...)`, `new CreativeModeTab(String)` with `makeIcon()`, `DeferredRegister.create(ForgeRegistries.ITEMS, ...)`, `net.minecraftforge.registries.RegistryObject`, `com.mojang.logging.LogUtils`, `FMLJavaModLoadingContext` all exist with the same packages and signatures in 1.18.2.

Build and metadata:
- `build.gradle`: removed the mixin plugin and its buildscript block (the mod has no mixins); version is now `forge-${mc_version}-${mod_version}` with archives name `create_blue_skies_compat`, matching the 1.20.1-forge pattern, giving `create_blue_skies_compat-forge-1.18.2-1.0.0.jar`; mappings `official 1.18.2`; Forge `1.18.2-40.2.34`; dependencies switched from local `libs/` jars and the Modding Legacy / tterrag mavens to cursemaven (only `curse.maven` group allowed from it); manifest vendor `celsiusqc`, `Implementation-Version` = `mod_version` so the mod list shows `1.0.0` (without this it showed `forge-1.18.2-1.0.0`); CurseForge task game version now `mc_version` (1.18.2). The publish task was **not** run.
- `build.gradle` run configs: added `mixin.env.remapRefMap` and `mixin.env.refMapRemappingFile` (dev runs only). Needed because Create, Flywheel and Blue Skies use mixins; without it the dev server crashed with `InvalidAccessorException ... create.mixins.json:accessor.SystemReportAccessor`. This is not a mixin setup for our mod and does not affect the jar.
- `gradle.properties`: mc 1.18.2, forge 40.2.34, mod_version 1.0.0, cursemaven ids for Create, Blue Skies, Structure Gel. Removed unused waystones, balm, ad_astra and jei properties.
- `settings.gradle`: removed the mixin plugin resolution and the unused Parchment repo; added `rootProject.name = 'create_blue_skies_compat'`.
- `mods.toml`: loaderVersion `[40,)`, forge `[40,)`, minecraft `[1.18.2,1.19)`, create `[0.5.1.f,)` required, blue_skies `[1.3.12,)` required, jei `[10,)` optional. license `All Rights Reserved`, authors `celsiusqc`.
- `pack.mcmeta`: `pack_format` 8, removed the 1.19 Forge pack-format keys.
- Removed `libs/blue_skies-1.19.2-1.3.20.jar`, `libs/create-1.19.2-0.5.0.i.jar`, `libs/jei-1.19.2-forge-11.6.0.1015.jar` (1.19.2 jars, no longer used; also these were other mods' jars stored in the repo).
- `README.md` and `CHANGELOG.md` updated for 1.18.2 / 1.0.0.
- LICENSE unchanged (All Rights Reserved).

Textures: the 8 item PNGs on `1.19.2-forge` head are **already byte-identical** to `1.20.1-forge` (same git blobs; the redrawn crushed ore art landed on 1.19.2-forge in commit `aa03d6c`). Copying them changed nothing, so the port ships only the redrawn art. **No file was taken from 1.20.1-forge**; only its `build.gradle` was read for the jar name pattern.

Unchanged: all 39 recipes, 4 tag files, models, lang, Java code. No Blue Skies or Create assets bundled.

## Recipe and tag id check

Every item id in our recipes and tags was checked against the 1.18.2 jars (item models and lang keys in Blue Skies 1.3.12 and Create 0.5.1.i). All 46 ids exist, including everbright_/everdawn_ ore variants (aquite, charoite, diopside, moonstone, emerald), ventium/falsite/horizonite ores, all raw_* and raw_*_block, ingots, nuggets, aquite, charoite, diopside_gem, moonstone_shard, turquoise/lunar cobblestone, create:experience_nugget, minecraft:emerald, minecraft:clay_ball.

**No recipe or tag entry was removed.**

Recipe format: our crushing / pressing / splashing JSON uses `ingredients`, `results` (with `chance` / `count`) and `processingTime`, the same format as Create 0.5.1.i's own recipes (compared with `data/create/recipes/crushing/iron_ore.json`, `pressing/iron_ingot.json`, `splashing/crushed_raw_iron.json`). Smelting/blasting use the vanilla 1.18.2 format (`ingredient`, `result` string, `experience`, `cookingtime`).

Furnace coverage: each of the 5 crushed ores already has exactly one `minecraft:smelting` and one `minecraft:blasting` recipe. Nothing added.

Things noticed, left as is (smallest safe choice):
- The files in `recipes/smelting/` are `minecraft:blasting` (cookingtime 100) and the files in `recipes/blasting/` are `minecraft:smelting` (cookingtime 200). Types and times are correct, only the folder names (recipe ids) are swapped. Same on the base branch. Players are not affected.
- Our tag `create:crushed_ores` loads fine, but Create 0.5.1 for 1.18.2 itself uses `create:crushed_raw_materials`, not `crushed_ores`. Same situation as on base. Adding our items to `create:crushed_raw_materials` could be a later improvement.

## Tests run

### 1. Build
`./gradlew clean build` on JDK 17: **BUILD SUCCESSFUL**. Output `build/libs/create_blue_skies_compat-forge-1.18.2-1.0.0.jar`.

Jar contents check: 5 classes, 8 models, 8 textures, lang, mods.toml, pack.mcmeta, 4 tag files, 39 recipe files. Recipe files in jar by `type` field:

```
     23 create:crushing
      3 create:pressing
      3 create:splashing
      5 minecraft:blasting
      5 minecraft:smelting
```
Manifest: `Implementation-Version: 1.0.0`, `Implementation-Vendor: celsiusqc`.

### 2. Dev server (headless)
`./gradlew runServer` with `run/eula.txt` = `eula=true`, offline mode, mods: Forge 40.2.34, Create 0.5.1.i, Flywheel 0.6.11-107 (from Create), Blue Skies 1.3.12, Structure Gel 2.4.8, ours. Reached `Done (32.854s)! For help, type "help"`.

Throwaway check (not committed, source below) ran on `ServerStartedEvent`, printed results, then stopped the server with `server.halt(false)` (normal stop: log shows `Stopping server`, `Saving worlds`, `All dimensions are saved`). Note: the FG5 dev server runs inside the Gradle process, so typing `stop` into Gradle's stdin did not reach it; the in-game halt was used instead. No processes were killed for the final run.

Check output:
```
[DEVCHECK] item create_blue_skies_compat:crushed_ventium_ore
[DEVCHECK] item create_blue_skies_compat:crushed_horizonite_ore
[DEVCHECK] item create_blue_skies_compat:crushed_falsite_ore
[DEVCHECK] item create_blue_skies_compat:crushed_charoite_ore
[DEVCHECK] item create_blue_skies_compat:crushed_aquite_ore
[DEVCHECK] item create_blue_skies_compat:ventium_sheet
[DEVCHECK] item create_blue_skies_compat:falsite_sheet
[DEVCHECK] item create_blue_skies_compat:horizonite_sheet
[DEVCHECK] items registered: 8
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/diopside/everdawn_ore_to_crushed -> blue_skies:diopside_gem
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/charoite/everdawn_ore_to_crushed -> create_blue_skies_compat:crushed_charoite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/moonstone/everbright_ore_to_crushed -> blue_skies:moonstone_shard
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/horizonite/raw_to_crushed_ -> create_blue_skies_compat:crushed_horizonite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/charoite/everbright_ore_to_crushed -> create_blue_skies_compat:crushed_charoite_ore
[DEVCHECK] recipe create:pressing create_blue_skies_compat:pressing/horizonite_sheet -> create_blue_skies_compat:horizonite_sheet
[DEVCHECK] recipe minecraft:smelting create_blue_skies_compat:blasting/crushed_horizonite_ore -> blue_skies:horizonite_ingot
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/horizonite/raw_block_to_crushed -> create_blue_skies_compat:crushed_horizonite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/charoite/raw_to_crushed_ -> create_blue_skies_compat:crushed_charoite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/aquite/everbright_ore_to_crushed -> create_blue_skies_compat:crushed_aquite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/charoite/raw_block_to_crushed -> create_blue_skies_compat:crushed_charoite_ore
[DEVCHECK] recipe minecraft:smelting create_blue_skies_compat:blasting/crushed_aquite_ore -> blue_skies:aquite
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/emerald/everdawn_ore_to_emerald -> minecraft:emerald
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/ventium/raw_block_to_crushed -> create_blue_skies_compat:crushed_ventium_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/ventium/raw_to_crushed_ -> create_blue_skies_compat:crushed_ventium_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/ventium/ore_to_crushed -> create_blue_skies_compat:crushed_ventium_ore
[DEVCHECK] recipe create:pressing create_blue_skies_compat:pressing/ventium_sheet -> create_blue_skies_compat:ventium_sheet
[DEVCHECK] recipe minecraft:smelting create_blue_skies_compat:blasting/crushed_falsite_ore -> blue_skies:falsite_ingot
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/aquite/raw_to_crushed_ -> create_blue_skies_compat:crushed_aquite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/moonstone/everdawn_ore_to_crushed -> blue_skies:moonstone_shard
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/aquite/raw_block_to_crushed -> create_blue_skies_compat:crushed_aquite_ore
[DEVCHECK] recipe minecraft:blasting create_blue_skies_compat:smelting/crushed_charoite_ore -> blue_skies:charoite
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/aquite/everdawn_ore_to_crushed -> create_blue_skies_compat:crushed_aquite_ore
[DEVCHECK] recipe create:pressing create_blue_skies_compat:pressing/falsite_sheet -> create_blue_skies_compat:falsite_sheet
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/diopside/everbright_ore_to_crushed -> blue_skies:diopside_gem
[DEVCHECK] recipe create:splashing create_blue_skies_compat:splashing/crushed_horizonite_ore -> blue_skies:horizonite_nugget
[DEVCHECK] recipe minecraft:blasting create_blue_skies_compat:smelting/crushed_ventium_ore -> blue_skies:ventium_ingot
[DEVCHECK] recipe minecraft:blasting create_blue_skies_compat:smelting/crushed_falsite_ore -> blue_skies:falsite_ingot
[DEVCHECK] recipe minecraft:smelting create_blue_skies_compat:blasting/crushed_ventium_ore -> blue_skies:ventium_ingot
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/falsite/ore_to_crushed -> create_blue_skies_compat:crushed_falsite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/emerald/everbright_ore_to_emerald -> minecraft:emerald
[DEVCHECK] recipe create:splashing create_blue_skies_compat:splashing/crushed_ventium_ore -> blue_skies:ventium_nugget
[DEVCHECK] recipe create:splashing create_blue_skies_compat:splashing/crushed_falsite_ore -> blue_skies:falsite_nugget
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/horizonite/ore_to_crushed -> create_blue_skies_compat:crushed_horizonite_ore
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/falsite/raw_to_crushed_ -> create_blue_skies_compat:crushed_falsite_ore
[DEVCHECK] recipe minecraft:blasting create_blue_skies_compat:smelting/crushed_horizonite_ore -> blue_skies:horizonite_ingot
[DEVCHECK] recipe minecraft:smelting create_blue_skies_compat:blasting/crushed_charoite_ore -> blue_skies:charoite
[DEVCHECK] recipe minecraft:blasting create_blue_skies_compat:smelting/crushed_aquite_ore -> blue_skies:aquite
[DEVCHECK] recipe create:crushing create_blue_skies_compat:crushing/falsite/raw_block_to_crushed -> create_blue_skies_compat:crushed_falsite_ore
[DEVCHECK] recipes loaded: 39 by type {create:crushing=23, create:pressing=3, create:splashing=3, minecraft:blasting=5, minecraft:smelting=5} unresolved: 0
[DEVCHECK] tag #create:crushed_ores = create_blue_skies_compat:crushed_aquite_ore create_blue_skies_compat:crushed_charoite_ore create_blue_skies_compat:crushed_falsite_ore create_blue_skies_compat:crushed_horizonite_ore create_blue_skies_compat:crushed_ventium_ore
[DEVCHECK] tag #forge:plates/ventium = create_blue_skies_compat:ventium_sheet
[DEVCHECK] tag #forge:plates/falsite = create_blue_skies_compat:falsite_sheet
[DEVCHECK] tag #forge:plates/horizonite = create_blue_skies_compat:horizonite_sheet
[DEVCHECK] checks finished, stopping server
```

Result: (a) all 8 items registered; (b) 39 recipes loaded = 23 create:crushing, 3 create:pressing, 3 create:splashing, 5 minecraft:smelting, 5 minecraft:blasting, matching the 39 files in the jar exactly, 0 with empty ingredients or results; tags resolve to our items.

Log checks (server run, `run/logs`):
```
$ grep -iE "WARN|ERROR|FATAL" latest.log | grep -i create_blue_skies_compat
(no output, exit 1)
$ grep -iE "WARN|ERROR|FATAL" debug.log | grep -i create_blue_skies_compat
(no output, exit 1)
$ grep -c -E "/(ERROR|FATAL)\]" latest.log debug.log
latest.log:0
debug.log:0
$ grep -ciE "Parsing error loading recipe|Couldn.t load tag" debug.log
0
$ grep -E "/WARN\]" latest.log | sed -E 's/^\[[^]]*\] \[[^]]*\] \[([^]]*)\].*/\1/' | sort | uniq -c
      9 net.minecraft.commands.Commands/            (Create command argument ambiguity, Create's)
      4 net.minecraft.server.dedicated.DedicatedServer/  (offline mode notice, test setup)
      2 net.minecraft.server.packs.VanillaPackResources/ (dev environment assets URL notice)
    179 net.minecraftforge.common.ForgeConfigSpec/CORE  (first-run config files being filled in: Forge, Create, Blue Skies, Structure Gel, Flywheel)
      1 net.minecraftforge.fml.VersionChecker/       (update check could not reach the internet)
      4 net.minecraftforge.fml.loading.moddiscovery.ModFileParser/LOADING (Forge's own language jars have no mods.toml, normal in dev)
$ grep -E "Found valid mod file" debug.log | grep -oE "with \{[a-z_]+\} mods - versions \{[^}]*\}" | sort -u
with {blue_skies} mods - versions {1.3.12}
with {create_blue_skies_compat} mods - versions {0.0NONE}
with {create} mods - versions {0.5.1.i}
with {flywheel} mods - versions {0.6.11-107}
with {forge} mods - versions {40.2.34}
with {minecraft} mods - versions {1.18.2}
with {structure_gel} mods - versions {2.4.8}
```
Non-ours errors seen in the log as stack traces at DEBUG/INFO level (not our mod, all caused by the sandbox having no general internet):
- Forge / Flywheel / Blue Skies update checks failed (`Failed to process update information`, `promos is null`, proxy 403).
- Blue Skies: `Couldn't load the Modding Legacy supporters list. You may be offline...` (moddinglegacy.com is blocked here).
- Netty `Reflective setAccessible(true) disabled` debug noise (normal on Java 17).

### 3. Dev client (headless, Xvfb + Mesa software rendering)
`./gradlew runClient` under Xvfb reached the **title screen** (screenshot `client-title-screen.png`: Forge 40.2.34, Minecraft 1.18.2, 7 mods loaded, Blue Skies panorama). The client was then stopped by killing the Gradle PID started for that run. Did not enter a world.

Client log checks:
```
$ grep -iE "WARN|ERROR|FATAL" latest.log | grep -i create_blue_skies_compat
(no output, exit 1)
$ grep -iE "WARN|ERROR|FATAL" debug.log | grep -i create_blue_skies_compat
(no output, exit 1)
$ grep -iE "missing|Unable to load model|Exception loading" debug.log | grep -i create_blue_skies_compat | wc -l
0
$ grep -E "/(ERROR|FATAL)\]" latest.log | cut -c1-200
[15Dec2026 09:18:01.553] [Render thread/ERROR] [net.minecraft.client.sounds.SoundEngine/SOUNDS]: Error starting SoundSystem. Turning off sounds & music
$ grep -E "Found valid mod file" debug.log | grep -oE "with \{[a-z_]+\} mods - versions \{[^}]*\}" | sort -u
with {blue_skies} mods - versions {1.3.12}
with {create_blue_skies_compat} mods - versions {0.0NONE}
with {create} mods - versions {0.5.1.i}
with {flywheel} mods - versions {0.6.11-107}
with {forge} mods - versions {40.2.34}
with {minecraft} mods - versions {1.18.2}
with {structure_gel} mods - versions {2.4.8}
```
The one ERROR is `Error starting SoundSystem` (no audio device in the sandbox).

(`0.0NONE` is how Forge shows our version in a dev run because there is no jar manifest there; the built jar says 1.0.0.)

## Not done / for Zach
- Not tested in a real game world (placing a Crusher, Press, furnaces). Zach will test in game.
- JEI not added to the dev run (optional).
- No PR, no publish, no tags, no releases.
- When testing: use Create 0.5.1.f or newer for 1.18.2 and Blue Skies 1.3.12+ (with Structure Gel). Do not add Flywheel separately.

## Appendix: throwaway check (not committed)

`src/main/java/net/celsiusqc/create_blue_skies_compat/devcheck/DevCheck.java`, added only for the test runs and deleted before the final build:

```java
package net.celsiusqc.create_blue_skies_compat.devcheck;

import net.minecraft.core.Registry;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.tags.TagKey;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.crafting.Ingredient;
import net.minecraft.world.item.crafting.Recipe;
import net.minecraftforge.event.server.ServerStartedEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.registries.ForgeRegistries;

import java.util.Map;
import java.util.TreeMap;

@Mod.EventBusSubscriber(modid = "create_blue_skies_compat", bus = Mod.EventBusSubscriber.Bus.FORGE)
public class DevCheck {
    private static void out(String s) { System.out.println("[DEVCHECK] " + s); }

    @SubscribeEvent
    public static void onStarted(ServerStartedEvent e) {
        String ns = "create_blue_skies_compat";
        int items = 0;
        for (ResourceLocation id : ForgeRegistries.ITEMS.getKeys()) {
            if (id.getNamespace().equals(ns)) { items++; out("item " + id); }
        }
        out("items registered: " + items);
        Map<String, Integer> byType = new TreeMap<>();
        int total = 0, bad = 0;
        for (Recipe<?> r : e.getServer().getRecipeManager().getRecipes()) {
            if (!r.getId().getNamespace().equals(ns)) continue;
            total++;
            String t = String.valueOf(Registry.RECIPE_TYPE.getKey(r.getType()));
            byType.merge(t, 1, Integer::sum);
            boolean ok = !r.getResultItem().isEmpty() && !r.getIngredients().isEmpty();
            for (Ingredient i : r.getIngredients()) if (i.getItems().length == 0) ok = false;
            if (!ok) { bad++; out("BAD recipe " + r.getId()); }
            out("recipe " + t + " " + r.getId() + " -> " + r.getResultItem().getItem().getRegistryName());
        }
        out("recipes loaded: " + total + " by type " + byType + " unresolved: " + bad);
        String[] tags = {"create:crushed_ores", "forge:plates/ventium", "forge:plates/falsite", "forge:plates/horizonite"};
        for (String t : tags) {
            TagKey<Item> k = TagKey.create(Registry.ITEM_REGISTRY, new ResourceLocation(t));
            StringBuilder sb = new StringBuilder();
            ForgeRegistries.ITEMS.tags().getTag(k).forEach(it -> sb.append(it.getRegistryName()).append(' '));
            out("tag #" + t + " = " + sb.toString().trim());
        }
        out("checks finished, stopping server");
        e.getServer().halt(false);
    }
}
```

## Appendix: config diff vs base (build.gradle, settings.gradle, gradle.properties, mods.toml, pack.mcmeta)

```diff
diff --git a/build.gradle b/build.gradle
index d4fe13a..4adc9a8 100644
--- a/build.gradle
+++ b/build.gradle
@@ -1,12 +1,3 @@
-buildscript {
-    repositories {
-        maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
-        mavenCentral()
-    }
-    dependencies {
-        classpath 'org.spongepowered:mixingradle:0.7-SNAPSHOT'
-    }
-}
 plugins {
     id 'eclipse'
     id 'maven-publish'
@@ -14,11 +5,9 @@ plugins {
     id 'net.darkhax.curseforgegradle' version '1.1.18'
 }
 
-apply plugin: 'org.spongepowered.mixin'
-
-version = '1.0.3-1.19'
+version = "forge-${mc_version}-${mod_version}"
 group = 'net.celsiusqc.create_blue_skies_compat' // http://maven.apache.org/guides/mini/guide-naming-conventions.html
-archivesBaseName = 'create_blue_skies_compat'
+archivesBaseName = modid
 
 // Mojang ships Java 17 to end users in 1.18+, so your mod should target Java 17.
 java.toolchain.languageVersion = JavaLanguageVersion.of(17)
@@ -38,7 +27,7 @@ minecraft {
     //
     // Use non-default mappings at your own risk. They may not always work.
     // Simply re-run your setup task after changing the mappings to update your workspace.
-    mappings channel: 'official', version: '1.19.2'
+    mappings channel: 'official', version: mc_version
 
     // accessTransformer = file('src/main/resources/META-INF/accesstransformer.cfg') // Currently, this location cannot be changed from the default.
 
@@ -55,6 +44,10 @@ minecraft {
             // "REGISTRYDUMP": For getting the contents of all registries.
             property 'forge.logging.markers', 'REGISTRIES'
 
+            // Lets dependency mods that use mixins (Create, Flywheel, Blue Skies) start in the dev environment.
+            property 'mixin.env.remapRefMap', 'true'
+            property 'mixin.env.refMapRemappingFile', "${projectDir}/build/createSrgToMcp/output.srg"
+
             // Recommended logging level for the console
             // You can set various levels here.
             // Please read: https://stackoverflow.com/questions/2031163/when-to-use-the-different-log-levels
@@ -75,6 +68,10 @@ minecraft {
 
             property 'forge.logging.markers', 'REGISTRIES'
 
+            // Lets dependency mods that use mixins (Create, Flywheel, Blue Skies) start in the dev environment.
+            property 'mixin.env.remapRefMap', 'true'
+            property 'mixin.env.refMapRemappingFile', "${projectDir}/build/createSrgToMcp/output.srg"
+
             property 'forge.logging.console.level', 'debug'
 
             property 'forge.enabledGameTestNamespaces', 'create_blue_skies_compat'
@@ -94,6 +91,10 @@ minecraft {
 
             property 'forge.logging.markers', 'REGISTRIES'
 
+            // Lets dependency mods that use mixins (Create, Flywheel, Blue Skies) start in the dev environment.
+            property 'mixin.env.remapRefMap', 'true'
+            property 'mixin.env.refMapRemappingFile', "${projectDir}/build/createSrgToMcp/output.srg"
+
             property 'forge.logging.console.level', 'debug'
 
             property 'forge.enabledGameTestNamespaces', 'create_blue_skies_compat'
@@ -110,6 +111,10 @@ minecraft {
 
             property 'forge.logging.markers', 'REGISTRIES'
 
+            // Lets dependency mods that use mixins (Create, Flywheel, Blue Skies) start in the dev environment.
+            property 'mixin.env.remapRefMap', 'true'
+            property 'mixin.env.refMapRemappingFile', "${projectDir}/build/createSrgToMcp/output.srg"
+
             property 'forge.logging.console.level', 'debug'
 
             // Specify the modid for data generation, where to output the resulting resource, and where to look for existing resources.
@@ -130,17 +135,9 @@ sourceSets.main.resources { srcDir 'src/generated/resources' }
 repositories {
     // Put repositories for dependencies here
     // ForgeGradle automatically adds the Forge maven and Maven Central for you
-    maven { url "https://www.cursemaven.com" }
-    maven {
-        name "Modding Legacy Maven"
-        url "https://maven.moddinglegacy.com/maven"
-    }
     maven {
-            name = 'tterrag maven'
-            url = 'https://maven.tterrag.com/'
-    }
-    flatDir {
-        dir 'libs'
+        url "https://www.cursemaven.com"
+        content { includeGroup "curse.maven" }
     }
 
     // If you have mod jar dependencies in ./libs, you can declare them as a repository like so:
@@ -153,11 +150,13 @@ dependencies {
     // Specify the version of Minecraft to use. If this is any group other than 'net.minecraft', it is assumed
     // that the dep is a ForgeGradle 'patcher' dependency, and its patches will be applied.
     // The userdev artifact is a special name and will get all sorts of transformations applied to it.
-    minecraft 'net.minecraftforge:forge:1.19.2-43.2.2'
-    implementation fg.deobf("blank:blue_skies:1.19.2-1.3.20")
-    implementation fg.deobf("com.legacy:structure-gel:1.19.2-2.7.2")
-    implementation fg.deobf("blank:create:1.19.2-0.5.0.i")
-    implementation fg.deobf("blank:jei:1.19.2-forge-11.6.0.1015")
+    minecraft "net.minecraftforge:forge:${mc_version}-${forge_version}"
+
+    // Compile and dev runtime only. None of these are bundled into our jar.
+    implementation fg.deobf("curse.maven:create-${create_curseforge_id}:${create_curseforge_file_id}")
+    // Create 0.5.1 for 1.18.2 already contains the Flywheel version it needs (0.6.11), so Flywheel is not listed here.
+    implementation fg.deobf("curse.maven:blue-skies-${blue_skies_curseforge_id}:${blue_skies_curseforge_file_id}")
+    runtimeOnly fg.deobf("curse.maven:structure-gel-api-${structure_gel_curseforge_id}:${structure_gel_curseforge_file_id}")
 }
 
 // Example for how to get properties into the manifest for reading at runtime.
@@ -165,11 +164,11 @@ jar {
     manifest {
         attributes([
                 "Specification-Title"     : "create_blue_skies_compat",
-                "Specification-Vendor"    : "create_blue_skies_compatsareus",
-                "Specification-Version"   : "1.0.1", // We are version 1 of ourselves
+                "Specification-Vendor"    : "celsiusqc",
+                "Specification-Version"   : mod_version,
                 "Implementation-Title"    : project.name,
-                "Implementation-Version"  : project.jar.archiveVersion,
-                "Implementation-Vendor"   : "create_blue_skies_compatsareus",
+                "Implementation-Version"  : mod_version,
+                "Implementation-Vendor"   : "celsiusqc",
                 "Implementation-Timestamp": new Date().format("yyyy-MM-dd'T'HH:mm:ssZ")
         ])
     }
@@ -208,7 +207,7 @@ tasks.register('publishCurseForge', net.darkhax.curseforgegradle.TaskPublishCurs
     mainFile.changelog = file('CHANGELOG.md').exists() ? file('CHANGELOG.md').text : 'See GitHub for changes.'
     mainFile.changelogType = 'markdown'
     mainFile.addModLoader('Forge')
-    mainFile.addGameVersion('1.19.2')
+    mainFile.addGameVersion(mc_version)
     mainFile.addJavaVersion('Java 17')
     mainFile.addGameVersion('Client')
     mainFile.addGameVersion('Server')
diff --git a/gradle.properties b/gradle.properties
index 22b7d2c..f81bb79 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -2,13 +2,11 @@ org.gradle.jvmargs=-Xmx3G
 org.gradle.daemon=false
 modid=create_blue_skies_compat
 mod_version=1.0.0
-mc_version=1.19.2
-forge_version=43.2.2
-waystones_curseforge_id = 245755
-waystones_curseforge_file_id = 4513838
-balm_curseforge_id = 531761
-balm_curseforge_file_id = 4442591
-ad_astra_curseforge_id = 635042
-ad_astra_curseforge_file_id = 4452052
-jei_curseforge_id = 238222
-jei_curseforge_file_id = 4494410
\ No newline at end of file
+mc_version=1.18.2
+forge_version=40.2.34
+create_curseforge_id=328085
+create_curseforge_file_id=5797603
+blue_skies_curseforge_id=312918
+blue_skies_curseforge_file_id=3788736
+structure_gel_curseforge_id=378802
+structure_gel_curseforge_file_id=4804138
diff --git a/settings.gradle b/settings.gradle
index 412853d..c49617b 100644
--- a/settings.gradle
+++ b/settings.gradle
@@ -5,16 +5,7 @@ pluginManagement {
             name 'MinecraftForge'
             url 'https://maven.minecraftforge.net/'
         }
-        maven {
-            name 'ParchmentMC'
-            url 'https://maven.parchmentmc.org'
-        }
-    }
-    resolutionStrategy {
-        eachPlugin {
-            if (requested.id.toString() == 'org.spongepowered.mixin') {
-                useModule("org.spongepowered:mixingradle:${requested.version}")
-            }
-        }
     }
-}
\ No newline at end of file
+}
+
+rootProject.name = 'create_blue_skies_compat'
diff --git a/src/main/resources/META-INF/mods.toml b/src/main/resources/META-INF/mods.toml
index b31afd6..7580a77 100644
--- a/src/main/resources/META-INF/mods.toml
+++ b/src/main/resources/META-INF/mods.toml
@@ -1,5 +1,5 @@
 modLoader="javafml"
-loaderVersion="[43,)"
+loaderVersion="[40,)"
 license="All Rights Reserved"
 [[mods]]
 modId="create_blue_skies_compat"
@@ -11,31 +11,30 @@ description='''Compat recipes and items between Create and Blue Skies'''
 [[dependencies.create_blue_skies_compat]]
     modId="forge"
     mandatory=true
-    versionRange="[43,)"
+    versionRange="[40,)"
     ordering="NONE"
     side="BOTH"
 [[dependencies.create_blue_skies_compat]]
     modId="minecraft"
     mandatory=true
-    versionRange="[1.19.2,1.20)"
+    versionRange="[1.18.2,1.19)"
     ordering="NONE"
     side="BOTH"
 [[dependencies.create_blue_skies_compat]]
-modId="create"
-mandatory=true
-versionRange="[0.5.0.i,)"
-ordering="NONE"
-side="BOTH"
+    modId="create"
+    mandatory=true
+    versionRange="[0.5.1.f,)"
+    ordering="NONE"
+    side="BOTH"
 [[dependencies.create_blue_skies_compat]]
-modId="blue_skies"
-mandatory=true
-versionRange="[1.3.20,)"
-ordering="NONE"
-side="BOTH"
+    modId="blue_skies"
+    mandatory=true
+    versionRange="[1.3.12,)"
+    ordering="NONE"
+    side="BOTH"
 [[dependencies.create_blue_skies_compat]]
-modId="jei"
-mandatory=false
-versionRange="[1.19.2-forge-11.6.0.1015,)"
-ordering="NONE"
-side="BOTH"
-
+    modId="jei"
+    mandatory=false
+    versionRange="[10,)"
+    ordering="NONE"
+    side="BOTH"
diff --git a/src/main/resources/pack.mcmeta b/src/main/resources/pack.mcmeta
index 898f01e..ae6b99d 100644
--- a/src/main/resources/pack.mcmeta
+++ b/src/main/resources/pack.mcmeta
@@ -1,8 +1,6 @@
 {
     "pack": {
         "description": "Create Blue Skies Addon",
-        "pack_format": 9,
-        "forge:resource_pack_format": 9,
-        "forge:data_pack_format": 10
+        "pack_format": 8
     }
 }
```
