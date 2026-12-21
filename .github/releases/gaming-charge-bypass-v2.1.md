# Gaming Charge Bypass v2.1

This compatibility update targets crDroid 17.0. crDroid renamed GameSpace to `com.crdroid.gamespace` and moved its settings to Compose, so both v2.0 patches stopped applying.

* **Framework:** `GameStateDispatcher` now names the new package and gained `restartGameSession` and a per-user stop (upstream `89d71d57`). Only the patch context moved; the added code is identical to v2.0. The bypass follows the game state, not the GameSpace service restart.
* **GameSpace:** the threshold option (battery level at game start, or 70–100 %) is reimplemented in the Compose settings, in the bypass charging block. It writes `Settings.System bypass_charge_limit` as before; the strings stay in `charging_limit.xml`.

Both patches were applied and reversed at their NOTICE reference commits and on the current upstream branches; the GameSpace patch also together with the aptx-adaptive GameSpace patch, in either order. The v2.0 device acceptance (OnePlus 13, 2026-10-20) covered the earlier code. This revision has not been built yet, and device testing is pending.

## Source baselines

Read the [module instructions at this tag](https://github.com/pschmidt3200/android-patches-crdroid/tree/gaming-charge-bypass-v2.1/gaming-charge-bypass) before using it on a build.

| Target repository | NOTICE reference commit |
|---|---|
| `frameworks/base` | `909016409ff246166fedb34d7e9972e8ddf11bd7` |
| `packages/apps/GameSpace` | `3f58a1eff7b9c7ba6a09003a5835487e6adcf29f` |

```bash
git switch --detach gaming-charge-bypass-v2.1
bash gaming-charge-bypass/apply-patches.sh --check /path/to/crdroid
```

## Deutsch

crDroid hat GameSpace in `com.crdroid.gamespace` umbenannt und die Einstellungen auf Compose umgestellt; beide Patches von v2.0 passten nicht mehr. Im Framework hat sich nur der Kontext verschoben, der hinzugefügte Code ist unverändert. Die Ladegrenzen-Option ist in den Compose-Einstellungen neu umgesetzt und schreibt weiterhin `bypass_charge_limit`. Beide Patches wurden an den Referenzcommits und den aktuellen Upstream-Zweigen angewendet und zurückgenommen. Die Geräteabnahme vom 20.10.2026 galt dem früheren Code; diese Revision ist noch nicht gebaut und nicht am Gerät getestet.

Apache License 2.0; preserve LICENSE, NOTICE and upstream file notices.
