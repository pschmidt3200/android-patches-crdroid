# BBRv3 für crDroid sm8750

Gepflegter TCP-BBRv3-Quellpatch für **crDroid 17.0** mit dessen gemeinsamem
OnePlus-`sm8750`-Kernel auf Android 15 / Linux 6.6. ROM-Version und
Android-Generation des Kernels unterscheiden sich; andere Kernel sind ungeprüft.

`patches/bbrv3-android15-6.6.patch` ergänzt den BBRv3-Congestion-Controller
und seine TCP-Anbindung in 13 Kerneldateien. Der gepinnte WildKernels-Backport
wurde auf den aktuellen Quellstand neu basiert, ohne Algorithmusänderung.
Der separate Zusatzpatch `patches/bbrv3-default-android15-6.6.patch` baut BBRv3
fest ein und wählt in `gki_defconfig` den TCP-Standard `bbr3`.
Der Installer wendet zuerst den Core und danach den Zusatzpatch an.
BBRv1 (`bbr`) und die anderen Algorithmen bleiben verfügbar.

> **crDroid-17.0-Fassung: gemeinsame Patches am Gerät geprüft.** Diese Patches zielen auf
> crDroid 17.0 und lassen sich an den [`NOTICE`](NOTICE)-Referenzcommits sauber anwenden und
> zurücknehmen. Am 26.10.2026 lief auf einem OnePlus 13 der 17.0-Build des Maintainers vom
> 25.10.2026 (gebaut aus diesem Repository auf Stand `4bdecab`) mit der Testreihe
> [bbrv3-experimental](../bbrv3-experimental/), deren erste zwei Patches damals mit denen
> dieses Moduls übereinstimmten. `bbr3` war Standard-Algorithmus, und alle bestehenden TCP-Verbindungen
> nutzten ihn; siehe *Verpackung und Prüfstatus*. Die 16.0-Fassung bleibt auf dem Branch
> [`16.0`](https://github.com/pschmidt3200/android-patches-crdroid/tree/16.0/bbrv3).

## Voraussetzungen und Anwendung

* Ziel: `kernel/oneplus/sm8750`, Branch `17.0`, Referenz
  `48baf0c723f8d6d1efa4db9d2cb5ad6df83ab976`.
* Referenzhardware: OnePlus 13 / Pad 3 mit diesem gemeinsamen Kernel.
  Andere Kernelbäume und Geräte benötigen eigene Prüfungen.
* Bash und Git; alle Moduldateien aus derselben Fassung verwenden.
  Frühere BBR-Änderungen vorher abgleichen.

```bash
bash bbrv3/apply-patches.sh --check /pfad/zu/crdroid
bash bbrv3/apply-patches.sh /pfad/zu/crdroid
# Quelländerung zurücknehmen:
bash bbrv3/apply-patches.sh --check --reverse /pfad/zu/crdroid
bash bbrv3/apply-patches.sh --reverse /pfad/zu/crdroid
```

Der Installer simuliert die Anwendung und lehnt Änderungen an einem unsauberen
Zielrepository standardmäßig ab. Danach sind Kernel-/ROM-Build und Installation
nötig. Die Serie vor Erzeugung der Kernel-`.config` anwenden. Der Zusatzpatch
setzt `CONFIG_TCP_CONG_BBR3=y`, `CONFIG_DEFAULT_BBR3=y` und
`CONFIG_DEFAULT_TCP_CONG="bbr3"`. Er verändert kein laufendes Gerät.

Das echte Kernel-Kconfig-Werkzeug hat `gki_defconfig` mit
`vendor/sun_perf.config` und `vendor/oplus/sun_perf.config` aufgelöst:
zuvor `cubic`, danach `bbr3`, BBRv3 fest eingebaut. Nach Installation eines
neuen Builds `/proc/sys/net/ipv4/tcp_congestion_control` prüfen;
Laufzeittuning kann den Kernelstandard überschreiben.

## Algorithmusstand, geprüft am 03.10.2026

Alle 38 verglichenen Konstanten entsprechen Googles TCP-Branch `v3`, Revision
`90210de4b779d40496dee0b89081780eeddf2a60` vom 18.03.2025.
Der neuere Branch `bbr-v3-2026-09-16-01` bei
`674859761ded9f32690c7bdaf22ef585531452ed` enthält weitere Änderungen:

| Bereich | Diese Fassung | Neuer Google-TCP-Stand |
|---|---|---|
| DRAIN-Gain | `88/256`, etwa 0,344 | `128/256`, 0,5 |
| DRAIN-Rundengrenze | fehlt | Ausstieg nach mehr als 3 Runden |
| Verlust-Undo | bisherige Modellgrenzen-Rücknahme | Zustand vor erstem verlorenen skb sichern; STARTUP/PROBE_UP wiederherstellen |
| PROBE_UP-Cwnd | 2,25 BDP bereits enthalten | 2,25 BDP |

ECN/PLB, privater CC-Speicher und Callback-/BPF-Schnittstellen unterscheiden
sich ebenfalls. Die Übernahme braucht einen gezielten Android-6.6-Backport.
**Diese neueren Änderungen sind nicht enthalten.** Ein aktueller WildKernels-
Quellpatch bedeutet nicht den neuesten Google-Algorithmus. QUICHE ist eine eigene
QUIC-Implementierung; dieses Modul betrifft ausschließlich TCP.
Die gepinnten Vergleichsquellen stehen in der [englischen Anleitung](README.md).

## Verpackung und Prüfstatus

[NOTICE](NOTICE) nennt Quellen, Autoren, Revisionen und SHA256-Werte.
Die Repo-Fassung ergänzt den Zielkopf und entfernt Leerzeichen am Ende von fünf
hinzugefügten Zeilen. Die produktive Vorlage bleibt bytegleich erhalten.
Die Fassungen haben deshalb unterschiedliche Prüfsummen, ohne Algorithmusänderung.
Fassung v1.2 korrigiert eine hinzugefügte Zeile: `TCP_ECN_ECT_PERMANENT` ist jetzt `32`
wie bei Google; `3` überschnitt sich mit `TCP_ECN_OK|TCP_ECN_QUEUE_CWR` und ließ ECT auf
reinen ACKs und Wiederholungen von ECN-Verbindungen stehen. Ein experimentelles Update des
Algorithmus liegt getrennt im Testmodul [bbrv3-experimental](../bbrv3-experimental/).

Seit dem 15.12.2026 orientiert sich der Patch in `net/ipv4/Kconfig` an der Liste der
TCP-Algorithmen. Damit funktioniert er auch dann, wenn zwischen der Liste und
`TCP_MD5SIG` die neuen Optionen `TCP_SIGPOOL` und `TCP_AO` stehen. Die Änderungen
am Kernel sind identisch mit v2.0.

- Auf `8dc24ab4282d` mit beiden `sun_perf.config`-Fragmenten wechselte der Standard
  von `cubic` auf `bbr3`. Android-Clang `r563880c` kompilierte alle sieben betroffenen
  TCP-Objekte für ARM64 ohne Warnungen (15.12.2026).
- 34 von 34 Tests im Helfer-Test (`test-apply-script.sh bbrv3`) erfolgreich.
- Strikte Vorwärts- und Rückwärtsanwendung (2/2 Patches) auf `48baf0c723f8` und `8dc24ab4282d`
  (`17.0`, `check-reference.sh`, 15.12.2026). Die 16.0-Fassung wurde auf `b69d2cc667dd` geprüft.
- Fehlerfreie Core-Patch-Dry-Run-Simulation gegen den lokalen OnePlus-`sm8750`-Kernelbaum.
- Gemeinsame Anwendung des BBRv3-Core mit der korrigierten SUSFS-Upstream-Patchdatei im isolierten Kernelindex verifiziert,
  für den 16.0-Kernel und den 17.0-Kernel `48baf0c723f8` (20.10.2026).

**Dokumentierte Kernel- und Geräteabnahme:** Auf dem Referenzgerät **OnePlus 13**
unter Linux 6.6 (Build `Sat Oct 3 23:45:41 CEST 2026`) live verifiziert und abgenommen:
BBRv3 ist als Standard-Algorithmus aktiv (`net.ipv4.tcp_congestion_control = bbr3`), die Kernel-Symbole
(`bbr3_*`) sind geladen und alle aktiven TCP-Sockets (`ss -tin`) nutzen live `bbr3`.

**Geräteprüfung unter crDroid 17.0 (26.10.2026):** OnePlus 13, Kernel 6.6.144, Build vom
25.10.2026: `net.ipv4.tcp_congestion_control = bbr3`, verfügbar `reno bbr bbr3 cubic`, und
`ss -tin` zeigte `bbr3` auf allen 29 bestehenden Verbindungen, auch zu NAT64-Zielen. Dieser
Build nutzte stattdessen die Testreihe [bbrv3-experimental](../bbrv3-experimental/)
(`/sys/module/tcp_bbr3/version` = `3-2026x`), deren Patches 1 und 2 mit den beiden Patches
dieses Moduls damals übereinstimmten. Die Prüfung belegt deshalb diese gemeinsamen Patches
(Registrierung und Standard), nicht allein den unveränderten Algorithmus dieses Moduls.

Quellprüfungen belegen keine Durchsatz- oder Latenzgewinne. Modulprüfungen laufen bei jedem
Push über GitHub Actions.



## Lizenz

Kernelmaterial behält seine Dateihinweise und die Regeln aus
[COPYING](COPYING.kernel), [GPL-Text](LICENSE) und
[Syscall-Ausnahme](LICENSE-Linux-syscall-note). Die `Dual BSD/GPL`-Kennzeichnung
des BBR-Core und seine Autoren bleiben erhalten; keine BSD-Variante wird erfunden.
Eigene Doku, Metadaten und Installer: [Apache 2.0](LICENSE-APACHE-2.0).

Mail-Vorspann-Aufzählung und -Trennlinie sind für die strikte Patchprüfung kommentiert.
