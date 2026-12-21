# aptX Adaptive v2.4

This compatibility update targets crDroid 17.0. crDroid rebuilt GameSpace: the package is now `com.crdroid.gamespace` (sources under `app/src/main/kotlin`), and the preference XML and `SettingsFragment` were replaced by Compose settings. The v2.3 GameSpace patch therefore no longer found its files. The GameSpace patch is ported to upstream commit `3f58a1eff7b9`.

* Game start and exit hooks, the `Settings.Secure` keys and the Gaming Audio quick tile are carried over unchanged.
* The audio settings group (switch, profile list, status line) is reimplemented in Compose. The status line now follows the Bluetooth status while the screen is open instead of refreshing on resume.
* The strings live in their own resource files (`blacknet_gaming_audio.xml`), so Crowdin updates of `strings.xml` no longer break the patch.
* The Bluetooth, framework and device patches are unchanged.

All four patches were applied and reversed at their NOTICE reference commits and on the current upstream branches; the GameSpace patch also together with the gaming-charge-bypass GameSpace patch, in either order. The GameSpace code of this revision has not been built yet, and device audio testing is pending.

## Source baselines

| Target repository | NOTICE reference commit |
|---|---|
| `packages/modules/Bluetooth` | `2fac0d57bec271a0075222c311b4476240543cd6` |
| `frameworks/base` | `c2382c14b024f5701071d31d9cc8fe1401dc9a88` |
| `packages/apps/GameSpace` | `3f58a1eff7b9c7ba6a09003a5835487e6adcf29f` |
| `device/oneplus/sm8750-common` | `c63ac897067e072fd6bb9306a5c0c8aa6c1b4d11` |

```bash
git switch --detach aptx-adaptive-v2.4
bash aptx-adaptive/apply-patches.sh --check /path/to/crdroid
```

## Deutsch

crDroid hat GameSpace umgebaut: Paket `com.crdroid.gamespace`, Einstellungen in Compose. Dadurch fand der Installer von v2.3 die GameSpace-Dateien nicht mehr. Der GameSpace-Patch ist auf `3f58a1eff7b9` portiert. Spielstart und -ende, Einstellungsschlüssel und Schnellkachel sind unverändert. Die Einstellungsgruppe ist in Compose neu umgesetzt, die Statuszeile folgt dem Bluetooth-Zustand live, die Texte stehen in `blacknet_gaming_audio.xml`. Die übrigen drei Patches sind unverändert. Alle Patches wurden an den Referenzcommits und den aktuellen Upstream-Zweigen angewendet und zurückgenommen. Der GameSpace-Code dieser Revision ist noch nicht gebaut, Hörtest am Gerät steht aus.

Apache License 2.0; preserve LICENSE, NOTICE and upstream file notices.
