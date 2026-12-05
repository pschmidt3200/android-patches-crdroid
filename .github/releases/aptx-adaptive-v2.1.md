# aptX Adaptive v2.1

> **Superseded.** This is an older release, replaced by [aptX Adaptive v2.2](https://github.com/pschmidt3200/android-patches-crdroid/releases/tag/aptx-adaptive-v2.2).
> Use the newest `aptx-adaptive` release unless you need exactly this revision. Deutsch: Ältere Version, ersetzt durch aptX Adaptive v2.2.

Second edition for **crDroid 17.0 / Android 17**. Version 2.x is the crDroid 17.0 line; this edition replaces [`aptx-adaptive-v2.0`](https://github.com/pschmidt3200/android-patches-crdroid/releases/tag/aptx-adaptive-v2.0).

aptX Adaptive and aptX Lossless for the Bluetooth stack, the AudioPolicy framework offload and the GameSpace low-latency hook. Reference platform: **OnePlus 13**, SM8750 / Qualcomm FastConnect 7900, with **FiiO BTR17**.

## Changes from v2.0

* **GameSpace patch rebased onto upstream's refresh rate lock.** On 2026-11-24 crDroid's GameSpace gained a refresh rate lock (`843251c`, `968cd9a`). It edits the same places as the gaming-audio patch: the settings keys in `AppSettings`, game start and exit in `SessionService`, and the imports of `TileRepository`. The v2.0 GameSpace patch therefore no longer applied to branch `17.0`. Both changes only add code there; the patch now sits next to the refresh rate lock, and its own changes are unchanged.
* The native stack, framework offload and device-tree property patches are unchanged.
* The NOTICE reference commit for `packages/apps/GameSpace` moves to `150c5b74`.

## Status on crDroid 17.0

Source-checked: all four patches apply and revert cleanly at the NOTICE reference commits and on branch `17.0` (2026-11-30). The GameSpace patch also applies together with the GameSpace patch of `gaming-charge-bypass`, in either order.

The device feedback for v2.0 (Bluetooth playback reported on 2026-10-20, ROM build of 2026-10-22) predates the refresh rate lock. v2.1 has not yet been built or checked on the device.

Compatible device audio-provider/DSP firmware remains required. No codec binaries or vendor firmware are included.

## Source baselines

Read the [module instructions at this tag](https://github.com/pschmidt3200/android-patches-crdroid/tree/aptx-adaptive-v2.1/aptx-adaptive) before using it on a build.

| Target repository | NOTICE reference commit |
|---|---|
| `packages/modules/Bluetooth` | `f3fb97e5f1ddb23e4674d60b91c4f6a4895d9d6b` |
| `frameworks/base` | `c2382c14b024f5701071d31d9cc8fe1401dc9a88` |
| `packages/apps/GameSpace` | `150c5b749b342ef775f4a20504c0cd6eadd132c9` |
| `device/oneplus/sm8750-common` | `c63ac897067e072fd6bb9306a5c0c8aa6c1b4d11` |

```bash
git switch --detach aptx-adaptive-v2.1
bash aptx-adaptive/apply-patches.sh --check /path/to/crdroid
```

Publication requires installer tests and real source application/reversal at these commits and the current `17.0` branches. Device results concern the documented reference setup; other devices, firmware and source revisions need their own acceptance.

## Deutsch

Zweite Fassung für crDroid 17.0: Der GameSpace-Patch ist neu aufgesetzt auf crDroids Bildraten-Sperre vom 24.11.2026 (`843251c`, `968cd9a`), die an denselben Stellen ansetzt. Beide Änderungen stehen jetzt nebeneinander, der Patch selbst ist inhaltlich unverändert. Stack-, Framework- und Device-Tree-Patch unverändert. Referenz `packages/apps/GameSpace` jetzt `150c5b74`. Am Quellstand geprüft (Anwenden und Zurücknehmen an den Referenzcommits und auf Branch `17.0`, 30.11.2026); noch nicht gebaut und nicht auf dem Gerät geprüft.

Apache License 2.0; preserve LICENSE, NOTICE and upstream file notices.
