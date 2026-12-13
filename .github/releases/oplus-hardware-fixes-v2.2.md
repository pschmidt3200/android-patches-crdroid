# Oplus Hardware Fixes v2.2

Third edition for **crDroid 17.0 / Android 17**. Version 2.x is the crDroid 17.0 line; this edition replaces [`oplus-hardware-fixes-v2.1`](https://github.com/pschmidt3200/android-patches-crdroid/releases/tag/oplus-hardware-fixes-v2.1).

Two correctness fixes for `hardware/oplus`: the LTPO switch accepts a change only after the panel confirms it, and the touch HAL validates driver and Binder responses instead of assuming they succeeded.

## Changes from v2.1

* **LTPO patch ported to crDroid's Kotlin LTPO app.** crDroid rewrote the LTPO app in Kotlin and moved the switch into *Settings → Display* (`ef23b12`, `c6d295a`), and now disables the SurfaceFlinger idle timer while LTPO is on (`7c54b37`). The Java settings screen that v2.1 changed no longer exists, so the v2.1 installer stops. Upstream already shows the panel state and stores a selection only after a successful write. v2.2 adds the rest to `LtpoController.kt`: the `adfr_config` mask must read back exactly as written before `min_fps`, the idle timer property and the stored selection follow, and an unreadable or malformed mask hides the switch instead of showing "off". `Utils.kt` handles permission errors like I/O errors.
* The touch error handling patch is unchanged.
* The NOTICE reference commit for `hardware/oplus` moves to `7c54b379`.

## Status on crDroid 17.0

Source-checked: both patches apply and revert cleanly at the NOTICE reference commit and on branch `17.0` (last checked 2026-12-13). The Kotlin changes compile against stub Android APIs; a ROM build and a device check of v2.2 are pending.

## Source baselines

Read the [module instructions at this tag](https://github.com/pschmidt3200/android-patches-crdroid/tree/oplus-hardware-fixes-v2.2/oplus-hardware-fixes) before using it on a build.

| Target repository | NOTICE reference commit |
|---|---|
| `hardware/oplus` | `7c54b379335ba9ecf7d8f1f44d3779d545e64a46` |

```bash
git switch --detach oplus-hardware-fixes-v2.2
bash oplus-hardware-fixes/apply-patches.sh --check /path/to/crdroid
```

Publication requires installer tests and real source application/reversal at these commits and the current `17.0` branches. Device results concern the documented reference setup; other devices, firmware and source revisions need their own acceptance.

## Deutsch

Dritte Fassung für crDroid 17.0: crDroid hat die LTPO-App in Kotlin neu geschrieben und den Schalter nach *Einstellungen → Display* verlegt. Der LTPO-Patch ist auf `LtpoController.kt` portiert: Die `adfr_config`-Maske muss nach dem Schreiben genau so zurückgelesen werden, erst dann folgen `min_fps`, der Idle-Timer und die gespeicherte Auswahl. Ist die Maske nicht lesbar, wird der Schalter nicht angeboten. Touch-Patch unverändert. Referenz `hardware/oplus` jetzt `7c54b379`. Am Quellstand geprüft (Anwenden und Zurücknehmen am Referenzcommit und auf Branch `17.0`, 13.12.2026); ROM-Build und Geräteprüfung dieser Fassung stehen aus.

Apache License 2.0; preserve LICENSE, NOTICE and upstream file notices.
