# aptX Adaptive v2.2

> **Superseded.** This is an older release, replaced by [aptX Adaptive v2.3](https://github.com/pschmidt3200/android-patches-crdroid/releases/tag/aptx-adaptive-v2.3).
> Use the newest `aptx-adaptive` release unless you need exactly this revision. Deutsch: Ältere Version, ersetzt durch aptX Adaptive v2.3.

This compatibility update targets crDroid 17.0. GameSpace now updates the three-finger gesture state when a game session ends. That changed the lines used to locate the audio patch in `SessionService.kt`, causing the v2.1 installer to stop. The GameSpace patch now applies against upstream commit `7cf1e3074086`. Its audio code is identical to v2.1.

All four patches were applied and reversed at their NOTICE reference commits and on the current upstream branches. ROM build and device audio testing for this revision are pending.

## Deutsch

GameSpace aktualisiert beim Spielende den Zustand der Drei-Finger-Geste. Dadurch fand der Installer von v2.1 die erwarteten Zeilen in `SessionService.kt` nicht mehr. Die Fassung v2.2 passt auf GameSpace `7cf1e3074086` und übernimmt den Audiocode von v2.1. Alle vier Patches wurden an den Referenzcommits und den aktuellen Upstream-Zweigen angewendet und zurückgenommen. ROM-Build und Hörtest dieser Revision stehen aus.
