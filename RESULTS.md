# Create Blue Skies Compat: 1.18.2 Forge port results

| | |
|---|---|
| Port branch | `1.18.2-forge` (from `1.19.2-forge` @ `fb624a8`) |
| Head sha | `6065d6f02e36d53b0fc48a8f603f000205992145` |
| Jar | `1.18.2-forge/create_blue_skies_compat-forge-1.18.2-1.0.0.jar` |
| sha256 | `2c3f41f2fa593befcd4beb5be8294090c8336a8187f01bc689b3f77f5128b8ca` |
| Build | Passed (`./gradlew clean build`, Forge 1.18.2-40.2.34, JDK 17) |
| Server boot | Passed. Dev server reached Done; 8/8 items registered; 39/39 recipes loaded (23 crushing, 3 pressing, 3 splashing, 5 smelting, 5 blasting); 0 warnings or errors mentioning create_blue_skies_compat |
| Client boot | Passed. Dev client reached the title screen under Xvfb (`1.18.2-forge/client-title-screen.png`) |

Key points:
- No recipe or tag removed; every item id exists in Blue Skies 1.3.12 / Create 0.5.1.i.
- No Java changes were needed.
- Textures on 1.19.2-forge were already identical to 1.20.1-forge (redrawn art); nothing taken from 1.20.1-forge.
- Changed from the brief: Flywheel 0.6.8.a crashes the client (Create 0.5.1.i needs 0.6.11 and already includes it), so it is not a dependency. Players should not install Flywheel separately.
- Forge 40.2.34 used as asked (newest 40.2.x). Forge's recommended 1.18.2 build is 40.3.0; our mods.toml accepts it.

Details: `1.18.2-forge/notes.md`.
