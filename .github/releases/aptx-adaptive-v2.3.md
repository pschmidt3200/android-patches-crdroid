# aptX Adaptive v2.3

> **Superseded.** This is an older release, replaced by [aptX Adaptive v2.4](https://github.com/pschmidt3200/android-patches-crdroid/releases/tag/aptx-adaptive-v2.4).
> Use the newest `aptx-adaptive` release unless you need exactly this revision. Deutsch: Ältere Version, ersetzt durch aptX Adaptive v2.4.

This compatibility update targets crDroid 17.0. The Bluetooth stack now caps the AAC offload bit rate to the peer MTU (upstream `c5517a6`). That changed the lines used to locate the aptX Adaptive code in `btif_a2dp_source.cc`, causing the v2.2 installer to stop. The Bluetooth patch now applies against upstream commit `2fac0d57bec2`. Its added code is identical to v2.2; the other three patches are unchanged.

All four patches were applied and reversed at their NOTICE reference commits and on the current upstream branches. ROM build and device audio testing for this revision are pending.

## Deutsch

Der Bluetooth-Stack begrenzt die AAC-Offload-Bitrate jetzt auf die MTU des Gegenübers (Upstream `c5517a6`). Dadurch fand der Installer von v2.2 die erwarteten Zeilen in `btif_a2dp_source.cc` nicht mehr. Die Fassung v2.3 passt auf Bluetooth `2fac0d57bec2`, der hinzugefügte Code und die übrigen drei Patches sind unverändert. Alle vier Patches wurden an den Referenzcommits und den aktuellen Upstream-Zweigen angewendet und zurückgenommen. ROM-Build und Hörtest dieser Revision stehen aus.
