# Recherche (Stand 26.10.2026)

Zusammenfassung der Recherche aus dem Planungs-Chat (claude.ai, 25.–26.10.2026). Die FM-1-Szene ändert sich fast
täglich: Zahlen und Versionen vor Entscheidungen neu prüfen. Jede Aussage hat ihre Quelle; „unsicher“ heißt: nicht
bestätigt.

## Hardware

| Punkt | Stand | Quelle |
| --- | --- | --- |
| SoC | JieLi AC791N (WL82), zwei pi32v2-Kerne; auch in den neueren Geräten derselbe („chip key 0x980F“) | altstrument.org/devices/m-vave-fm-1, learn.adafruit.com/fm-1-firmware-flasher |
| Flash-Baustein | zwei Varianten, je 1 MiB, gleiche SPI-NOR-Befehle: ältere Geräte Puya P25Q80 (JEDEC 85 60 14), neuere (M-VAVE-Logo unter dem Display, seit Herbst 2026, meist AliExpress) UC25HQ80 (B3 60 14) | `base/device/fm1_flash_ok.h` (fm1-base `e75b072`), learn.adafruit.com/fm-1-firmware-flasher |
| Display | 240×240 Farbe (erste Annahme 320×240 war falsch) | github.com/joakimeriksson/fm1-emu, github.com/seanohollaren/fm1-doom, `base/host/plat_host.c` |
| Display-Panel | ST7789V; die neueren Geräte brauchen M-VAVEs eigenes Setup (Spannungen, VCOM, Gamma), sonst blasse Farben, kein Rot oder ein schwarzer Bildschirm | fm1-base `9272e82`, `base/device/lcd.c` (`LCD_SEQ`; dort als Quelle zvenson/dinghy `docs/NEWER-FM1-SCREEN.md`, nicht selbst gelesen) |
| Bedienung | 27 Tasten, 14 Taster mit LEDs, 7 Encoder (SELECT, ALGO, PRESET, K1–K4), MASTER, TRS-MIDI-In | joakimeriksson.github.io/fm1-emu, `base/include/plat.h` |
| Speicher | 1 MB Flash; für die App: 581 KB Slot, 96 KB RAM (.data/.bss), 336 KB Pool, kein externer RAM | fm1-emu, `base/README.md` |
| Tasten | Anschlagdynamik und Druck auslesbar (`APP_TOUCH`) | `base/README.md` |

## Offizielle Firmware

- **Stock V16 (21.10.2026):** acht Parts multitimbral, 20 Stimmen geteilt, Sequencer bis 64 Steps, RGB-Farbeinstellung
  der Oberfläche. Quellen: pianoandsynth.com (Artikel zu V16), forum.m-vave.com/topic/23.
- Die Community-Werkzeuge und Rückwege sind noch auf **V15** ausgelegt; Faustregel: vor dem Wechsel zwischen
  Custom-Firmwares zurück auf V15. Quellen: altstrument.org, wero1414.github.io/atlas-fm-1.
- **FM1 Open:** offizielles Open-Source-Projekt von M-VAVE; App-Code GPL-3.0, die Sound-Engine nur als
  Binär-Bibliothek, Build unter Windows. Quellen: github.com/m-vave/fm1_open, synthtopia.com (20.10.2026).

## Community-Firmwares mit klassischen Klängen (Auswahl)

| Firmware | Inhalt | Lizenz | Quelle |
| --- | --- | --- | --- |
| Felucca | Basis vieler Forks, 13 Engines, Web-Editor, FM6 auf Dexed/msfa | GPL-3.0 (5–6 Engines MIT) | github.com/hugelton/Felucca |
| Melodee | Prophet-5, CZ-1, FM6 mit DX7-Bänken | GPL-3.0 | github.com/keremimo/melodee |
| FM-106 | Juno-106 (Port von KR-106), 6 Stimmen auf beiden Kernen | – | altstrument.org |
| Clipper | 23 Engines, 407 Sounds, UNDO/COMPARE/MORPH | GPL-3.0 | github.com/isod89/clipper-fm1 |
| Skiff | 6-Track-Groovebox, 8 Undo-Stufen, Sound-Typen | GPL-3.0 | github.com/illuminus5/skiff |
| DUELL | bitimbral, MORPH zwischen zwei Versionen eines Sounds | GPL-3.0 | github.com/oscillr/DUELL |

Verzeichnisse: altstrument.org (rund 227 Firmwares, Stand 26.10.), github.com/aroum/fm1-custom-fw,
fwradar.com/p/m-vave-fm-1/custom-firmware, fm1-editor.com/firmware, wero1414.github.io/atlas-fm-1.

## Basis-Vergleich (Entscheidung: fm1-base, siehe DECISIONS.md)

- **Felucca-Fork:** schnellster Weg zu vielen Sounds, fertiges Bedienkonzept; dafür GPL-3.0 und ein dichtes
  bestehendes UI-Konzept.
- **fm1-base:** Plattformschicht, Host-Simulator, Browser-Emulator, Build-Werkzeuge; MPL-2.0, die App darf jede
  Lizenz haben; Beta (Schnittstellen können sich vor 1.0 ändern). Quelle: github.com/charlesvestal/fm1-base.
- **fm1-dock:** Synths als Module im Flash, Auswahl am Gerät; GPL-3.0 (auf Dinghy); jedes Modul mit eigener UI.
  Quelle: github.com/joakimeriksson/fm1-dock.

## Engine-Quellen und Lizenzen

| Klang | Quelle | Lizenz | Quelle der Angabe |
| --- | --- | --- | --- |
| VA, PD, ORGAN (+ LOFI, TRIO, NOISE) | Felucca-Engines | MIT (PHASE im Code geprüft) | github.com/hugelton/Felucca-Engines |
| FM6 | msfa (Kern von Dexed) | Apache-2.0; Dexed selbst GPL-3.0 | github.com/asb2m10/dexed |
| ACID | Open303 (Robin Schmidt), schon auf den FM-1 portiert (X0X, in einem GPL-Fork: nicht von dort übernehmen) | MIT | github.com/RobinSchmidt/Open303 (`License.txt`), github.com/mediaworkbench/Felucca (Lizenzhinweis) |
| DRUMS | Plaits-Drums (Mutable Instruments) und eigener Code | MIT | github.com/pichenettes/eurorack, siehe „DRUMS“ unten |
| Juno | KR-106 | GPL-3.0, CPU-hungrig | kayrock.org/kr106, altstrument.org (FM-106) |
| Strings | kein MIT-Kandidat gefunden; Plan war ANALOG + Ensemble-Chorus (am 26.10. durch DRUMS ersetzt) | – | – |

## FM6: msfa (Stand 26.10.2026)

- **Quelle:** github.com/google/music-synthesizer-for-android, Ordner `app/src/main/jni/`. Lizenz Apache-2.0 (laut
  GitHub-API; Lizenztext `COPYING`, byteweise gleich mit apache.org/licenses/LICENSE-2.0.txt), Repo archiviert,
  letzter Push 23.11.2021, keine `NOTICE`-Datei im Stamm. Dateiköpfe: „Copyright 2012/2013 Google Inc“.
- **Übernommen** (nach C portiert, `firmware/klassik/dsp/fm6/msfa.c`): dx7note, env, pitchenv, lfo, fm_core,
  fm_op_kernel (portabler Teil), sin, exp2, freqlut. Nicht übernommen: synth_unit (MIDI, Stimmen), Filter, NEON.
- **Warum C:** `base/tools/build.py` übersetzt nur C (`-std=c99` bzw. `gnu99`) und meldet „soft-double routines“
  als Fehler; msfa ist C++ und füllt seine Tabellen beim Start mit `double`.
- **Gerät:** `base/bsp/docs/CPU.md`: Inline-64-Bit-Multiplikationen neben 16-/32-Bit-Ladebefehlen lassen auf dem
  FM-1 (360 MHz) gelegentlich ein Register um ein Bit falsch; Abhilfe: Multiplikation in einer `noinline`-Funktion.
  msfa multipliziert pro Sample mit 64 Bit (`sin.h`, `fm_op_kernel.cc`). Die Felucca-Engines nutzen kein `int64_t`.
- **Prüfung des Ports** (Mac, 64 zufällige gültige DX7-Stimmen, alle Algorithmen und Feedback-Stufen, je 64 000
  Samples, Block 32): Tabellen bitgleich (20 484 B); mit exakter 64-Bit-Gain-Multiplikation ist der Port
  **bitgleich** mit dem Original (16 384 000 B). Mit der 32-Bit-Gain-Multiplikation des Ports: Rauschabstand je
  Stimme im Median 89,6 dB, schlechtester Fall 62,2 dB (Feedback 7). Nur Simulator, nicht auf Hardware.
- **Achtung beim Vergleichen:** Auf arm64 (Apple Silicon) nimmt msfa seine NEON-Kernel (`synth.h`: `__aarch64__`),
  die vom portablen Pfad abweichen (Median 54 dB Rauschabstand untereinander). Referenz ist der portable Pfad.
- **Tonhöhe** (Simulator, `tests/fm6.txt`-Aufnahmen): C4 auf E.PIANO 261,88 Hz (Soll 261,63 Hz, DTUN 2),
  FM ORGAN 130,83 Hz (16', Soll 130,81 Hz).
- **Knacken beim Wiederanschlag** (Fabios Browser-Test 26.10., `docs/tests/FM6.md`: „knackt“ bei sehr schnellem
  Spiel): msfas Note-Start (Port: `fm_note_init`) setzt bei jedem Operator Phase und Hüllkurve auf 0, und der
  Stimmen-Host gibt einem noch klingenden Ton dieselbe Stimme (`dsp/engines.c`, „the same note again“). Gemessen im
  Simulator (Töne über MIDI, ca. 40 ms Abstand; gezählt: Samples, deren zweite Differenz mehr als das Fünffache der
  größten in den 10 ms davor ist):

  | Fall | vorher | mit `fm_note_retrigger` |
  | --- | --- | --- |
  | C4 16-mal, GLASS BELL / FM ORGAN | 15 / 15 | 0 / 0 |
  | Akkord C-E-G 12-mal: E.PIANO, GLASS BELL, BRASS, MARIMBA | 11, 9, 11, 9 | 4, 0, 0, 2 |
  | Akkord 12-mal: FM BASS, FM ORGAN, WARM PAD, CLAV | 0 | 0 |
  | Glissando aus 16 Tönen (ab dem 7. gestohlene Stimmen), GLASS BELL / FM ORGAN | 0 / 0 | 0 / 0 |

  Die übrigen Treffer sind kleine Anschläge nach fast völliger Stille (zweite Differenz 21–42, davor 2–4; vorher an
  denselben Stellen bis 204). Erster Versuch (jeder Operator macht weiter) machte FM BASS schlechter (0 → 5), weil
  ein schon unhörbarer Ton dann an alter Phase statt bei 0 neu einsetzt; daher nur Operatoren über −42 dB
  (`RETRIG_KEEP`). Frische Noten laufen wie bisher über `fm_note_init` (unverändert). Nur Simulator.
- **Browser-Emulator:** rechnet das ganze Gerät im Audio-Thread, je 128 Samples, auch das Neuzeichnen des
  Bildschirms (`base/web/emu/emu_web.c` `web_render`, `worklet.js`). Ob das bei schnellem Spiel Aussetzer macht, ist
  nicht gemessen; die Seite zeigt die mittlere Last („… uses …% of this computer's time“).
- **Browser-Emulator, Pfeiltasten:** Ein Klick fokussiert den Regler (`hit`, `pointerdown` → `focus`); ein
  fokussierter Regler nimmt ↑ / ↓ / ← / → selbst und reicht sie nicht weiter (`stopPropagation`), nur sonst drehen ↑ / ↓
  SELECT (`base/web/emu/index.html`, Zeilen 236–237, 375–381, 449). Nach einem Klick auf K1 im Rack wechseln ↑ / ↓
  also die Engine. Vermutliche Ursache von LOOPER C4 (29.10.2026, nicht nachgestellt).

## DRUMS und ACID: Quellen (Stand 26.10.2026)

- **Die Vorbilder:**
  - TR-909: Bassdrum, Snare und Toms analog, Hi-Hats, Ride und Crash als 6-Bit-Samples
    (attackmagazine.com, Interview mit Atsushi Hoshiai).
  - TR-707: alle Klänge Samples, 8 Bit, Crash und Ride 6 Bit, 25 kHz (vintagesynth.com/roland/tr-707).
  - TR-808: Hi-Hats und Becken aus sechs Rechteck-Oszillatoren (Hex-Inverter), etwa 200–800 Hz
    (docs.cherryaudio.com/misfit-audio/transistor-808-hats); die genauen Frequenzen streuen von Gerät zu Gerät.
  - TR-606: analog laut allgemeiner Kenntnis; eine belastbare Quelle zum Aufbau fehlt noch (unsicher).
  - Samples aus den Geräten übernehmen wir nicht (Rechte bei Roland); 707 und die Becken der 909 werden synthetisch
    angenähert.
- **Plaits** (github.com/pichenettes/eurorack, `plaits/dsp/drums/`):
  - `analog_bass_drum.h` („808 bass drum model, revisited“), `analog_snare_drum.h` (808), `hi_hat.h` (808, mit
    Parametern „to push things to the CY territory“), `synthetic_bass_drum.h` („Inadvertently 909-ish“),
    `synthetic_snare_drum.h` (Werte aus den 909-Schaltplänen, z. B. Verhältnis der Moden 1,47).
  - Lizenz: MIT im Kopf jeder Datei („Copyright 2016 Emilie Gillet“) und in der README („Code (STM32F projects):
    MIT license“; AVR-Projekte GPL-3.0, Plaits ist STM32). Die GitHub-API meldet keine Lizenz (keine `LICENSE`-Datei
    im Stamm).
  - C++ mit `float` und stmlib (Filter, Rauschen): nach C zu portieren. Der AC79 hat eine FPU für einfache
    Genauigkeit (`base/tools/build.py:113`), `double` bleibt verboten.
  - Hi-Hat-Verhältnisse der sechs Oszillatoren in `hi_hat.h`: 1,0 · 1,304 · 1,466 · 1,787 · 1,932 · 2,536.
- **Open303** (github.com/RobinSchmidt/Open303): MIT laut `License.txt` („Copyright (c) 2009 Robin Schmidt“); die
  GitHub-API meldet „NOASSERTION“, letzter Push 29.03.2024. Rechnet in `double`: nach C mit `float` zu portieren.
- **Marken:** Roland hat 2019 in Deutschland die Designs von TR-808 und TB-303 als Marken angemeldet (factmag.com/roland,
  synthanatomy.com, 02/2019). Ob die Nummern als Wortmarken geschützt sind, ist nicht geklärt (DPMA, USPTO prüfen).

## DRUMS: Port und Messungen (Stand 26.10.2026, nur Simulator)

- **Port gegen Plaits:** Plaits' Original (C++, eurorack `f4cfa76`, stmlib `d18def8`) und der C-Port
  (`firmware/klassik/dsp/drums/drums.c`) auf dem Mac nebeneinander, beide 48 kHz, Blöcke zu 32, je 2 s mit einem
  zweiten Schlag nach 1 s, zwei Parametersätze je Modell. Rauschabstand Port gegen Original:

  | Modell | Satz 1 | Satz 2 |
  | --- | --- | --- |
  | 808-Bassdrum | 94,3 dB | 98,8 dB |
  | 909-artige Bassdrum | 68,6 dB | 64,1 dB |
  | 808-Snare | 78,0 dB | 75,2 dB |
  | 909-artige Snare | 78,0 dB | 72,3 dB |
  | 808-Hi-Hat | 78,3 dB | 55,7 dB |

  Nicht bitgleich, weil der Port eigene Näherungen nutzt (`exp2` bis 1,5·10⁻⁴, `sin` bis 0,1 %, `sqrt`) und den
  Zufallswert auf 24 Bit kürzt statt rundet. Der erste Vergleich zeigte bei der 909-Bassdrum nur 10 dB: stmlibs
  `ParameterInterpolator` übernimmt am Blockende den erreichten Wert, nicht das Ziel, und zählt während des
  FM-Pulses nicht weiter; nachgebaut.
- **Pegel** (je Instrument ein Schlag, Velocity 100, MASTER 50 %, `DM_NORM` in `eng_drums.c`; Stand 27.10.):
  Bassdrums −22,7 bis −26,1 dBFS, Snares −25,1 bis −27,2, Toms −25,2 bis −26,6, Clap −25,9 bis −28,3, Rimshot und
  Cowbell −28,6 bis −29,7, Hi-Hats −29,2 bis −31,2, Becken −30,7 bis −31,9, G# (Ride, Tamburin, Claves) −30,1 bis
  −31,3. Zum Vergleich: eine FM6-Stimme −29,3, eine VA-Stimme −31,5.
- **Accent:** 808-Bassdrum bei Velocity 127 −21,5 dBFS, bei 30 −26,7 dBFS (`tests/drums.txt`).
- **Ausklang** (bis 40 dB unter der Spitze): CH 65–84 ms, OH 430–623 ms, Snares 160–274 ms, Becken 1,07–1,11 s,
  808-Bassdrum 1,17 s (BD DEC 70), 909-Bassdrum 242 ms (BD DEC 50); Toms (eigenes Modell) 435–578 ms.
- **Nach Fabios Test (27.10., `docs/tests/DRUMS.md`):**
  - Toms „klingen nach Bassdrum“: Sie nutzten das 808-Bassdrum-Modell. Jetzt ein eigenes Modell: Sinus, leicht
    gesättigt, der nach dem Anschlag 20–35 % höher einsetzt und in ~40 ms auf seinen Ton fällt, dazu ein kurzes
    Stockgeräusch. Gemessen z. B. 808-MT 162 → 135 Hz, 909-LT 135 → 100 Hz (Nulldurchgänge, 3–25 ms und
    150–250 ms nach dem Schlag).
  - OH und Becken „blechern“: Das Farbfilter der Hats liegt bei 150 Hz · 2^(6 · tone); HAT TONE 50 ergab 1,2 kHz,
    das Becken 0,6 kHz (schmales Band, hoch gütig: ein Blechklang). HAT TONE deckt jetzt 1,9–9,6 kHz ab, die Becken
    sitzen bei 3,9–5,2 kHz. Spektraler Schwerpunkt der ersten 46 ms bei den Kit-Werten: CH 9,7–11,2 kHz,
    OH 8,8–11,2 kHz, CY 9,4–11,5 kHz (vorher OH bei HAT TONE 50: 5,3 kHz).
  - SD TUNE und TOM TUNE „ändern nichts“: Im Simulator verschieben beide um genau eine Oktave (Snare 90 / 180 /
    360 Hz, Tief-Tom 48 / 94 / 190 Hz bei −12 / 0 / +12; `drums-tune.wav`). Vermutung, nicht geprüft: Laptop-
    Lautsprecher geben die Grundtöne unter ~200 Hz kaum wieder.
- **Tonhöhe** (Autokorrelation, 60–260 ms nach dem Schlag): Bassdrums und Toms von 606, 707 und 808 innerhalb von
  1–2 % des Kit-Werts (z. B. 808-BD 52,2 Hz, Soll 52); die 909-artigen Toms 2–3 % höher (Rest des Pitch-Sweeps).
- **Speicher:** Zustand je Stimme höchstens 140 B (808-Snare: sechs Filter) plus ~20 B, sechs Stimmen also rund
  1 KB RAM. Code: `drums.c` 8,1 KB auf dem Mac (`size`, arm64, -O2); auf dem AC79 unbekannt.
- **Rechenlast (Schätzung, unsicher):** Die 808-Snare ist das teuerste Modell, mit etwa 115 Gleitkomma-Operationen
  und einer Division je Sample (fünf Resonatoren und das Rauschfilter zu je ~10 Operationen). Bei 1 bis 2,5 Takten
  je Operation und ~15 Takten je Division kostet eine Stimme 130 bis 300 Takte je Sample. Mal 44 100 Samples je
  Sekunde sind das 5,7 bis 13,2 Mio. Takte je Sekunde. Sechs Snare-Stimmen auf einmal (der ungünstigste Fall)
  brauchen 34 bis 79 Mio. Takte, das sind 10 bis 22 % von 360 MHz. Messbar erst mit Gerät.

## ACID: Open303, Port und Messungen (Stand 27.10.2026, nur auf dem Mac)

- **Lizenzprüfung** (github.com/RobinSchmidt/Open303, Stand `313bf0d`, 29.03.2024):
  - `License.txt`: „The Open303 source code is released under the terms of the MIT license“, Copyright (c) 2009 Robin
    Schmidt. Die Dateien in `Source/DSPCode/` haben keine eigenen Lizenzköpfe.
  - Die Suche nach „GPL“, „GNU“, „license“ und „copyright“ in `Source/` findet nur das Compiler-Makro `__GNUC__`.
    Die Dateien sind ISO-8859 kodiert, deshalb mit `grep -a` gesucht: Ein einfaches `grep` überspringt sie als
    Binärdateien.
  - Nicht übernommen: `Libraries/` (VST-SDK 2.4 von Steinberg, CLAP), `fft4g.c` (Ooura; die Tabellen rechnet ein
    eigenes Python-Werkzeug), `rosic_AcidSequencer`, `rosic_AcidPattern` (Sequencer, vielleicht für v0.5), das
    VST-Plugin.
- **Fakten aus dem Code**, wichtig für die Makros:
  - Accent: Eine Note mit Velocity ≥ 100 ist akzentuiert (`rosic_Open303.cpp`, `noteOn`).
  - Slide: Eine Note, die kommt, solange eine andere gehalten ist, gleitet (`noteOn`: Notenliste nicht leer →
    `slideToNote`). Wird die letzte Taste losgelassen und ist noch eine gehalten, gleitet der Ton zu ihr zurück
    (`releaseNote`).
  - `setSlideTime(ms)` setzt die Zeitkonstante des Slew-Limiters auf 0,2 × ms („\todo: tweak the scaling
    constant“). Der Konstruktor setzt sie direkt auf 60 ms. Das Plugin hat keinen Slide-Regler, also gelten dort
    60 ms.
  - Die Bereiche im Plugin (`Open303VST.cpp`): CUTOFF 314–2394 Hz exponentiell, DECAY 200–2000 ms exponentiell,
    RESONANCE, ENVMOD und ACCENT 0–100 %, WAVEFORM 0–1 (Säge → Rechteck), TUNING 400–480 Hz.
  - Filter: Der Kern nimmt den Modus `TB_303` (`rosic_TeeBeeFilter.cpp`, Konstruktor: „ala mystran & kunn“). Das
    Plugin stellt standardmäßig `LP_18` ein (`Open303VST.cpp:23`). Beide Modi sind portiert.
  - Fest im Kern: Amplituden-Hüllkurve mit Decay 1230 ms, Sustain 0 und Release 1 ms (mit Accent 50 ms);
    Accent-Decay 200 ms; Hochpass 44,486 Hz vor und 24,167 Hz nach dem Filter; 150 Hz in der Rückkopplung; Notch
    7,5164 Hz; 4-fache Überabtastung mit einem elliptischen Filter 12. Ordnung.
- **Speicher** der Wellenform-Tabellen:
  - Original: 2 Wellenformen × 12 Tabellen × 2052 Werte × 8 B (double) = 393 984 B.
  - Port: Es braucht nur die Tabellen 0–9, denn eine Note unter 20 kHz erreicht höchstens Tabelle 9. Die Rechnung:
    Inkrement 2048 × 20 000 / 176 400 = 232, Exponent 7, plus 2 ergibt Tabelle 9.
  - Ab Tabelle 5 ist jede halb so lang wie die vorige. Sie hat auch nur halb so viele Obertöne, also bleiben
    mindestens 32 Werte je Periode des höchsten.
  - Gespeichert als int16 mit einem Wert Überhang: 5 × 2049 + 1025 + 513 + 257 + 129 + 65 = 12 234 Werte je
    Wellenform. × 2 Wellenformen × 2 B = **48 936 B im Flash**.
  - RAM: ein `acid_t` mit gut 50 floats, etwa 200 B.
- **Tabellen gegen das Original:** `gen_acid_tables.py` (Python, double) gegen die `tableSet`-Werte von Open303:
  höchstens 2,6e-14 Abweichung je Wert in allen 20 Tabellen. Das elliptische Filter als sechs Biquads trifft den
  Frequenzgang der Direktform auf 1e-6 (das prüft der Generator selbst).
- **Port gegen das Original:** Open303 (C++, double, `Source/DSPCode/` unverändert bis auf die x86-Assembler-Zweige)
  und der C-Port (`firmware/klassik/dsp/acid/acid.c`, float) auf dem Mac nebeneinander, 44,1 kHz, dieselben Noten
  über die Notenliste von `noteOn`, je 1–2 s. Rauschabstand Port gegen Original:

  | Fall | Einstellung | Rauschabstand |
  | --- | --- | --- |
  | vst_default | Plugin-Standard (Cutoff 500 Hz, Reso 50 %, EnvMod 25 %, Decay 400 ms), TB_303 | 60,9 dB |
  | saw_dark | Cutoff 314 Hz, Reso 0, Säge | 66,0 dB |
  | square_open | Cutoff 2394 Hz, Reso 90 %, EnvMod 100 %, Rechteck, Accent | 64,2 dB |
  | slide_up | 36 → 48 gebunden, Accent | 64,6 dB |
  | slide_back | 36 → 43 → zurück zu 36, Slide 300 ms | 63,2 dB |
  | retrigger | Wiederanschlag ohne Zurücksetzen, Accent | 62,4 dB |
  | high_note | Note 96 (Tabelle 7) | 67,2 dB |
  | low_selfosc | Note 24, Reso 100 % (Filter schwingt selbst) | 56,3 dB |
  | pattern | zwei Sekunden Linie mit Slides und Accents | 61,9 dB |
  | lp18_default | Plugin-Standard mit LP_18 | 63,3 dB |
  | lp18_squelch | LP_18, Reso 90 %, Accent | 59,6 dB |

- **Was in float nicht hielt** (gemessen, dann behoben):
  - Der Slew-Limiter blieb 0,004 Hz vor dem Ziel stehen, bei 130 Hz sind das 3e-5. Unterhalb davon geht ein Schritt
    in der Rundung unter. Jetzt wird der Abstand zum Ziel geführt; vorher 49,3 dB in slide_up.
  - Koeffizienten knapp unter 1, zum Beispiel 0,99962 für den Slide: In float ist die Zeitkonstante dann um bis zu
    1,6e-4 ungenau. Jetzt wird 1 − Koeffizient gespeichert; vorher 52,6 dB in slide_back.
  - Das elliptische Filter in Direktform II hat Koeffizienten bis 308. In float ist das nicht stabil zu halten,
    deshalb Biquads (nicht gemessen, sondern vorab ersetzt).
  - Die verkürzten Tabellen kosten nur bei hohen Noten etwas: high_note 67,2 statt 72,2 dB mit allen Tabellen in
    voller Länge.
- **Rechenlast (Schätzung, unsicher):** etwa 500 Gleitkomma-Operationen und eine Division je Sample.
  - Davon 4 × ~95 überabgetastet: das elliptische Filter mit 54 je Schritt ist der größte Teil, dazu Oszillator,
    Hochpass und Filter.
  - Bei 44,1 kHz sind das ~22 MFLOP/s. Mit 2–3 Takten je Operation ergibt das 44–66 Mio. Takte, also 12–18 % von
    360 MHz, für eine Stimme. Auf dem Gerät messen.

- **Pegel im Simulator** (`AC_LEVEL` = 2 × VOICE_FS, MASTER 50 %, Note F3, 400 ms gehalten; Messung mit
  `peak_db_max`), normal / mit Accent in dBFS:

  | Preset | normal | Accent |
  | --- | --- | --- |
  | ACID LINE | −27,3 | −17,8 |
  | SQUELCH | −27,2 | −16,2 |
  | DEEP SAW | −28,6 | −22,0 |
  | SQUARE | −33,0 | −24,8 |
  | RUBBER | −32,1 | −24,6 |
  | SCREAM | −28,2 | −17,2 |
  | PLUCK | −27,2 | −18,8 |
  | SLOW SLIDE | −29,9 | −21,3 |

  Der lauteste Fall (SCREAM mit Accent, fünf Tasten je Oktave, MASTER 50 %), je Oktave −2 … +2: −15,1, −16,2,
  −15,2, −9,1, −6,6 dBFS. Bei vollem MASTER sind das 12 dB mehr (0,25 → 1). Damit übersteuern die Oktaven +1 und +2
  um bis zu 5,6 dB, der Bassbereich nicht. Höher klingt lauter, weil die Resonanzspitze dort die Obertöne trifft.

## Geräte-Build (Stand 27.10.2026, ohne Paket)

- **Toolchain:** JieLis Linux-Toolchain (clang 4.0.1 für pi32v2, Version `jieli-linux-toolchains-20260730.1`), mit
  `base/tools/get_toolchain.sh` nach `~/.jieli/toolchain` geladen (24,8 MB, entpackt 135 MB). Sie läuft im
  Docker-Container `debian:bookworm-slim` (linux/amd64) auf dem Mac (Docker 29.6.2, arm64).
- **SDK:** Das Paket (`.fwsc`) braucht drei Dateien aus JieLis AC79-SDK (`uboot.boot`, `cfg_tool.bin`,
  `eq_cfg_hw.bin`). Laut `base/bsp/tools/get_sdk.sh` kommt das SDK aus github.com/Jieli-Tech/fw-AC79_AIoT_SDK; das
  Repo gibt am 27.10.2026 „Repository not found“ (GitHub-API: 404).
  - Kopien mit genau dem getesteten Commit `d179b448` („AC79NN_SDK_V1.2.1_2023-12-13“): amitv87, msr002, HQWYFHJQ,
    sqtech-ai (je `/fw-AC79_AIoT_SDK`). Nicht geladen: Das ist Fabios Entscheidung (offener Punkt in DECISIONS.md).
    `get_sdk.sh` prüft die benutzten Dateien per SHA-256.
- **Ohne SDK prüfbar:** `firmware/klassik/tools/device_check.py` führt die Schritte von `base/tools/build.py` bis
  zu dessen Prüfungen aus und schreibt kein Paket. Ergebnis für KLASSIK v0.3 mit Regler-Reset:

  | Was | belegt | Budget | frei |
  | --- | --- | --- | --- |
  | App (Flash) | 204 164 B | 581 564 B | 377 400 B (65 %) |
  | RAM `.data` + `.bss` | 35 052 B | 98 304 B | 63 252 B (64 %) |
  | Pool | 69 384 B | 344 064 B | 274 680 B, davon 8 192 B Reserve (`check`): 266 488 B nutzbar |

  Bestanden: kein `double` (keine Soft-Double-Routinen), keine 64-Bit-Multiplikation neben einem Ladebefehl,
  RAM-Code ohne Aufrufe, Registerzugriffe nur in felucca-bsp.
- **Gefunden und behoben:** `dsp/engines.c` hatte `#include <string.h>` und `memmove`. Der FM-1 hat keine libc: Es
  gibt nur `memset`, `memcpy` und `memcmp` (`base/bsp/chip/libc.c`, freestanding). Das fiel bisher nicht auf, weil
  nur Host und Web gebaut wurden.
- **Audio-Looper, nachgerechnet:** 266 488 B Pool / (44 100 × 2 B/s) = 3,0 s mono mit 16 Bit.
- Aktuelle Zahlen (fm1-base `290bd39`): Abschnitt „Neuere FM-1 und fm1-base-Update“.
- **SDK wieder bei JieLi (20.12.2026):** `git ls-remote https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git` zeigt das
  Tag `AC79NN_SDK_V1.2.1_2023-12-13` auf genau dem getesteten Commit `d179b448`. fm1-base pinnt diese Quelle in
  `base/tools/toolchain.lock`; `base/tools/setup_toolchain.sh --only ac79-sdk` holt nur die drei Dateien nach
  `base/.toolchain/ac79-sdk` und prüft sie per SHA-256 (`SDK_SHA256` in `base/tools/build.py`). Geladen am 20.12.: `HEAD` = `d179b448`, alle drei SHA-256 gleich den
  Werten in `build.py` (uboot.boot 14 536 B, cfg_tool.bin 383 B, eq_cfg_hw.bin 655 B); die Warnung „tag … is not a
  commit“ kommt vom annotierten Tag (`b02c8c9`) und ist harmlos.
- **Erstes Paket (20.12., fm1-base `290bd39`):** `base/tools/build.py firmware/klassik` → `klassik.fwsc` 616 895 B,
  Kennung `FM-1_7700`, alle Prüfungen ok (dazu: Registerzugriffe nur in felucca-bsp). `build/firmware.json` nennt
  die Flash-Bausteine `856014` und `B36014`. Nicht im fm1-emu und nicht auf dem Gerät getestet.

## Neuere FM-1 und fm1-base-Update (Stand 20.12.2026, ohne Hardware-Test)

- **Fabios Gerät** ist das neuere Modell: M-VAVE-Logo unter dem Display (Fabio, 20.12.). Ausgelesen mit M-Flasher
  v0.12.1 im Download-Modus (Bildschirmfoto von Fabio, 20.12.): Flash `0xB36014` (new) · 1 MiB (= UC25HQ80,
  `base/tools/fm1_install.py` `FLASH_PARTS`), Chip-Key `0x980F` (wie bei Adafruit für beide Modelle), Firmware
  **SLOOP 2.8.5** (eine Community-Firmware, nicht M-VAVEs V15/V16), Bootloader **m-bootloader 2.4-395e6cc**
  (jvitkauskas/m-bootloader, MIT; dieselbe Version liegt in `base/web/m-bootloader/`). Mit m-bootloader (README
  und `docs/SPEC.md` des m-bootloader, gelesen 20.12.): REC beim Einschalten = Download-Modus des Chips (für
  M-Flasher); PLAY beim Einschalten = Rettungsmenü (OCT−/OCT+ bewegen, PLAY wählt), darin MIDI MODE: ein USB-MIDI-Gerät
  „FM-1 Update“, das sich als `ota-FM-1_900` meldet und Pakete von Felucca-Installern annimmt (`base/tools/fm1_install.py`
  stammt davon ab). `base/template/docs/MANUAL.md` sagt dagegen, der Installer erreiche das FM-1 nach REC: laut
  m-bootloader nicht so.
- **Was der alte Stand fm1-base `fa7b203` (25.10.) darauf getan hätte** (Code geprüft, nicht auf dem Gerät):
  - `device/main_fm1.c:847` nahm nur 0x856014 (Puya) an, sonst `flash_ok` = 0: Speichern gibt −9 zurück
    (`device/plat_fm1.c:333`), KLASSIK zeigt `SAVE FAILED` (`app.c`, `save`), nichts übersteht das Ausschalten.
  - Ein Update über USB aus der laufenden App startet nur mit `flash_ok` (`ota_session`, `main_fm1.c:793` und `:983`):
    keine andere Firmware aus KLASSIK heraus. Der Weg in den Update-Modus des Chips (REC beim Start, `uboot_req`)
    stand im Code; ob er auf den neueren Geräten hilft, ist **unsicher**. Adafruit: manche ältere Firmwares können
    dort keine andere mehr installieren, das Gerät hängt bis zu einer USB-Rettung.
  - Das Display-Setup von M-VAVE gab es noch nicht (`lcd_panel`: opt-in seit `1677a14`, Standard seit `9272e82`).
- **Update:** fm1-base `fa7b203` → `290bd39` (20.12., 532 Commits), darin felucca-bsp `2cd696a` → `033f827`. KLASSIK
  brauchte keine Änderung. Darin für das neuere Modell: `device/fm1_flash_ok.h` (`FM1B_FLASH_JEDEC_OK`: 856014 und
  B36014, `e75b072`), `lcd_panel` an (`OPT_ON` in `tools/build.py`), Display-Takt auf allen Geräten 60 MHz
  (`LCD_BAUD`, `4a2b9fa`). Zeigt das Display Rauschen: `lcd_slow_newer = true` in `fm1.toml` (12 MHz nur auf den
  neueren Geräten, ein volles Bild braucht dann etwa dreimal so lange; Commit `4a2b9fa`).
- **Geprüft (20.12.):** Host-Tests 15 Dateien, 1506 × ok, Exit-Code 0; Handbuch `--strict` (16 Kapitel, 21 Szenen,
  210 von 210 Namen); Browser-Emulator (337 239 B wasm); `tools/device_check.py` alle Prüfungen ok. Im Geräte-Abbild:
  beide JEDEC-Kennungen als Vergleich in `klassik.dis`, M-VAVEs Panel-Register (`B7 01 56 BB 01 18 C0 01 2C`) und
  Gamma in `klassik.bin` (Offset 180 386 und 180 411).
- **Speicher, alt gegen neu** (`device_check.py`, beide am 20.12. mit demselben KLASSIK gemessen):

  | Was | `fa7b203` | `290bd39` | Differenz | frei (neu) |
  | --- | --- | --- | --- | --- |
  | App (Flash) | 262 208 B | 265 760 B | +3 552 B | 581 564 − 265 760 = 315 804 B (54 %) |
  | RAM `.data` + `.bss` | 75 672 B | 75 784 B | +112 B | 98 304 − 75 784 = 22 520 B (23 %) |
  | Pool | 330 244 B | 330 244 B | 0 | 344 064 − 330 244 = 13 820 B |
  | Update-Loader | 8 340 B | 13 739 B | +5 399 B | (eigener Bereich) |
  | RAM-Code `.ram_text` | – | 3 408 B | (neue Prüfung) | 32 768 − 3 408 = 29 360 B |

- **Lizenzen:** Der einzige GPL-Teil von fm1-base ist Ableton Link (`link/`, nur mit `link = true`; `build.py`
  verweigert das ohne GPL-Lizenz der App). KLASSIK nutzt ihn nicht. Einige MPL-Dateien stammen aus GPL-Projekten
  (Melodee, fm-static) und stehen mit Erlaubnis der Autoren unter MPL-2.0 (`base/LICENSING.md`).
- **Neu beim Bauen:** `fm1.toml` ohne `author`, `description`, `tags`, `install`, `screenshot` warnt; ein Release-Build
  verweigert das (`base/docs/FIRMWARE-JSON.md`).

## Aufspielen über den m-bootloader (Stand 20.12.2026)

- **Weg:** PLAY beim Einschalten → Rettungsmenü → MIDI MODE → `.venv/bin/python base/tools/fm1_install.py --classic
  firmware/klassik/build/klassik.fwsc`. Der MIDI-Modus liest das Paket zweimal: erst prüfen (Chip-Schlüssel ab
  `0x4000`, CRC), dann je Sektor löschen, schreiben, prüfen; `0x4000` zuletzt. Geschrieben wird nur
  `[0x4000, Größe)`: Bootloader und Schlüsselbereich `0xFF000` bleiben (m-bootloader `docs/SPEC.md` §11.6). Vor dem
  Löschen ändert eine Ablehnung nichts; ein abgebrochenes Schreiben lässt das Menü beim nächsten Start von selbst im
  MIDI-Modus öffnen.
- **Installer:** `fm1_install.py` behandelt `ota-…` als Gerät im Update-Modus (`Identity.loader`) und schreibt direkt;
  das Modell aus `model_of` ist `FM-1` wie beim Paket `FM-1_7700`. Den schnellen Weg (cmd `0x31`) kennt der
  m-bootloader nicht; ohne Antwort fällt der Installer nach 0,5 s auf den klassischen zurück (`fast_hello`),
  `--classic` lässt den Versuch weg. Der Portname „FM-1 Update“ passt zu `PORT_RE` (`base/tools/fm1ports.py`).
- **Python:** `mido` 1.3.3 und `python-rtmidi` 1.5.8 (die Versionen aus `base/pyproject.toml`) am 20.12. in `.venv`
  installiert; für Python 3.15 gibt es kein fertiges Rad, pip hat `python-rtmidi` aus dem Quellcode gebaut.
- **Erster Start:** Daten von SLOOP liegen bei `0xDC000` (der Platz von `OBJ_PANEL`); fm1-base nimmt nur Einträge
  mit eigener Kennung und Prüfsumme, sonst die Standardbelegung der Taster (`base/device/panel.c`). Hardware-
  Kalibrierung: OCT− und OCT+ beim Einschalten. Auf dem Gerät nicht geprüft.
- **Ausgeführt am 20.12.2026** auf Fabios FM-1 (UC25HQ80, SLOOP 2.8.5 vorher, Flash vorher mit M-Flasher gesichert):
  `--info` → `ota-FM-1_900  [update loader (update not finished)]  port: FM-1 Update`; die Installation von
  `klassik.fwsc` (SHA-256 `a7e0b45b…`, wie im fm1-emu geprüft) endete mit `restarting` und
  `done: the FM-1 runs FM-1_7700` (der Installer fragt die Kennung nach dem Neustart ab). Fabio: „klassik ist auf der
  fm1“.
- **Erste Prüfung auf dem Gerät** (Fabio, 20.12.): „Farben stimmen, Ton kommt, SAVED bleibt nach Neustart“. Damit
  laufen auf dem neueren FM-1 M-VAVEs Display-Setup (`lcd_panel`, 60 MHz), die Audio-Ausgabe und das Speichern auf
  dem UC25HQ80. Nicht berichtet: alle sechs Parts, Taster und Drehregler, Anschlagdynamik, Knacken oder Aussetzer,
  Rechenlast mit vielen Stimmen, Pegel (×32) gegen das Gerät.
- **Speichern, offen** (Fabio, 20.12., später): `SAVED` stand da, nach Schalter aus/an war alles weg. Im Simulator
  nicht nachzustellen (dieselben Protokollschritte, SAVE, `power`: alles behalten). `st_save` liest jede Kopie zurück
  und meldet `SAVED` nur, wenn sie stimmt (`base/device/storage.c`), die Daten lagen also im Flash. Beobachtet über
  `fm1_remote.py log`: nach einem Start mit dem Schalter `reset p3 01 src 00000001`, `power boot 77 44 00 00 fix 1`;
  nach dem Neustart durch das Update `src 00000020`, `power boot FB 44 A5 C0 fix 0`, und die Einstellungen waren da
  (Part 3 ACID USER, Oktave −2). Vermutung, **unbestätigt**: Beim Start mit dem Schalter erkennt fm1-base den Flash
  nicht immer (`flash_ok` aus der JEDEC-Kennung), lädt dann nichts und speichert nicht. Prüfung: nach einem Start
  ohne Einstellungen zeigt SAVE `SAVE FAILED`; sonst ein Flash-Abbild (M-Flasher) mit den Sektoren `0xFC000`/`0xFD000`.
- **Speichern geht** (Fabio, 21.12., nachmittags): Part 2 (DRUMS), anderes Kit, OCT+, SAVE, Schalter aus und an:
  „Part 2 gleiches Kit und Oktave, SAVE funktioniert“. Die Vermutung oben ist damit widerlegt, nach einem Start mit
  dem Schalter lädt KLASSIK das Gespeicherte. Was „weg“ war, waren nach Fabio die aufgenommenen Spuren: Loops, Tempo,
  QUANT und CLICK liegen absichtlich nur im RAM (DECISIONS.md 27.10., MANUAL.md „Looper“: „Nur im RAM“, `app.c` vor
  `LP_PPQN`). Der ältere Stand am Morgen des 21.12. (Part 3 ACID USER, Oktave −2) ist **vermutlich** einer, der nach
  dem letzten SAVE noch geändert wurde: Auf Fabios Bild aus Big Screen leuchtete SAVE (= etwas ist nicht gespeichert).
  Nicht nachgeprüft; die Flash-Abbilder entfallen.

## Dauerton nach dem Klick des Loopers (Stand 20.12.2026)

- **Befund** (Fabio, 20.12., auf dem Gerät und vorher im Browser-Emulator): ein „fieser Sinuston“, auch wenn nichts
  spielt; MASTER regelt ihn; er kommt erst nach dem Spielen und bleibt.
- **Nachgemessen im Simulator:** die Protokollschritte von `docs/tests/GERAET.md` nachgespielt, nach jedem 4 s Pause,
  dann der Ausgangspegel über 1 s (`expect outl`) und die Stimmen: bis zum Looper 0; ab dem ersten Looper-Schritt
  (REC mit Vorzähler) ein Rest von 2 510 bei 0 Stimmen, der nicht mehr verschwindet. Aufgenommen: ein reiner Sinus,
  1 520 Hz (Periode 29 Samples), 9 LSB = −71 dBFS bei MASTER 50 %, links = rechts. Bei vollem MASTER ×4 (Verstärkung
  quadratisch: 1² / 0,5² = 4, +12 dB), also etwa −59 dBFS. Die 71 Presets allein lassen keinen Ton stehen (nach 2,4 s
  klingen nur DRUMS 6, FM6 2 und 7 normal aus).
- **Ursache:** die Hüllkurve des Klicks (`lp_step` in `app.c`): `ck_env -= ck_env >> 9` wird unter 512 null; die
  Hüllkurve blieb bei 511 stehen, die Schwelle `ck_env > 30` blieb wahr, und der Oszillator des Klicks lief mit
  511 / 32767 = 1,6 % seines Pegels für immer weiter (1,5 kHz nach dem Klick auf der Eins, sonst 1 kHz), auch bei
  gestopptem Looper.
- **Reparatur:** `ck_env -= (ck_env >> 9) + 1`: 48 ms bis 1/64 (ln 64 = 4,16 Zeitkonstanten zu 11,6 ms), dann 481
  Samples = 11 ms bis zur Schwelle; der Klick ist nach ~59 ms still. Neuer Host-Test am Ende von `tests/looper.txt`
  (vorher −70,5 dBFS, jetzt −180 dBFS); im Nachbau der Protokollschritte nach allen elf Schritten 0. Im fm1-emu
  (Geräte-Code, MASTER 50 %): vorher 6 LSB (−74,7 dBFS) bei gestopptem Looper, jetzt 0; der Klick selbst unverändert
  (−34,5 dBFS). App 265 760 → 265 764 B, Paket `klassik.fwsc` SHA-256 `f9c8d3d2…`.
- **Auf dem Gerät** (20.12.): aus dem laufenden KLASSIK aufgespielt (`fm1_install.py` ohne Rettungsmenü; Fabio hat die
  Ausgabe nicht geschickt). Fabio: „kein Sinuston wenn man aufhört“. Weil das alte Paket den Ton noch hätte, läuft das
  neue: fm1-base `290bd39` nimmt auf dem UC25HQ80 Updates aus der laufenden App an (der zweite Teil der Korrektur,
  RESEARCH.md „Neuere FM-1“).

## Paket im fm1-emu (Stand 20.12.2026)

- **Werkzeug:** fm1-emu v0.6.0 (github.com/joakimeriksson/fm1-emu, MIT laut `LICENSE`; GitHub erkennt die Lizenz
  nicht), das Release `fm1-emu-0.6.0-macos-universal.tar.gz` (SHA-256 wie im Release angegeben, ad-hoc-signiert) in
  `~/Projects/fm1-emu-0.6.0/`, der Quellcode zum Nachlesen in `~/Projects/fm1-emu` (`master` `d9ba627`). Es führt
  den pi32v2-Maschinencode des Pakets aus (nicht den Mac-Build des Simulators). `--flash-chip uc25hq80` gibt dem
  Gerät den Flash der neueren FM-1.
- **Eigenheiten von v0.6.0** (für Skripte, `FM1_BENCH_KEYS`):
  - `--shot` ohne eigenes Skript hält ab 800 ms die Tasten 21, 25, 28 (C-Dur ab C4) und drückt bei 1200 ms PLAY
    (`crates/fm1-live/src/main.rs`, `shot`). Ein Pegel ohne eigene Eingabe kommt daher.
  - Die Taste SEL heißt im Skript `SCL` (oder `3`); `SEL` verwirft v0.6.0 stillschweigend, `master` kennt beide seit
    `913e6ee` (12.12.).
  - MASTER steht anfangs auf 900 von 1023 (87 %); `pot:512` = 50 % wie im Simulator. C4 = Taste 21 (F3 + 7).
- **Boot:** Rack wie im Simulator (`build/host/boot.png`), Ton ab 830 ms.
- **Speichern über einen Neustart** (`fm1-live --flash FILE`, Preset +2, OCT+, SAVE, Neustart):

  | Paket | Flash | nach SAVE | Flash-Schreibvorgänge | nach dem Neustart |
  | --- | --- | --- | --- | --- |
  | fm1-base `fa7b203` | UC25HQ80 | `SAVE FAILED` | 0 | SAW LEAD 01/15, OCT +0 (verloren) |
  | fm1-base `290bd39` | UC25HQ80 | `SAVED` | 4 | SQR BASS 03/15, OCT +1 |
  | fm1-base `290bd39` | Puya P25Q80 | `SAVED` | 4 | SQR BASS 03/15, OCT +1 |

  Der Emulator bildet also den Fehler des alten Stands nach (RESEARCH.md „Neuere FM-1“), der neue behebt ihn.
- **Klang:** je Part C4, Velocity 100, MASTER 50 %, derselbe Ablauf im Simulator (`wav`). Tonhöhe gleich, Pegel
  innerhalb von ±1 dB:

  | Part | Spitze Emulator | Spitze Simulator | RMS Emulator − Simulator | f0 |
  | --- | --- | --- | --- | --- |
  | VA SAW LEAD | −32,2 dBFS | −31,5 dBFS | −0,7 dB | 262,5 Hz |
  | DRUMS 606 (BD) | −26,6 dBFS | −26,1 dBFS | +0,9 dB | – |
  | ACID LINE | −28,0 dBFS | −28,0 dBFS | 0,0 dB | 260,9 Hz |
  | FM6 E.PIANO | −30,2 dBFS | −29,3 dBFS | +0,1 dB | 262,5 Hz |
  | PD BRASS | −29,0 dBFS | −28,3 dBFS | −0,8 dB | 262,5 Hz |
  | ORGAN FULL ORGAN | −32,2 dBFS | −31,4 dBFS | +0,2 dB | 130,9 Hz |

- **Realistische Zeiten** (`FM1_STRICT=1`: gemessene Takte je Befehl, Flash-Cache, LCD-Transfers): derselbe Ablauf ohne
  ausgefallenen Audioblock („starved: 0“), Spitzen innerhalb von 0,1 dB des normalen Laufs. **Unsicher:** Der
  Emulator rechnet mit 240 MHz, fm1-base stellt den Takt auf M-VAVEs 360 MHz (`base/bsp/chip/fm1_clock.h`); geprüft
  sind nur einzelne Noten, keine Last mit vielen Stimmen.
- **Nicht geprüft:** die echte Hardware (Display-Setup, Codec, Tasten-Sensorik, Akku); im Emulator die Akku-Anzeige
  (mal voll, mal leer, nicht untersucht).

## Bildschirm am Computer: FM-1 Big Screen (Stand 21.12.2026, nur Simulator und fm1-emu)

- **Was es ist:** FM-1 Big Screen (github.com/pfkellogg/fm1-big-screen, README gelesen am 21.12.2026, Version 1.3.69;
  GPL-3.0) ist eine App für Mac, Windows, Linux und Android. Sie zeigt das Display des FM-1 groß am Computer, dazu
  „Big Knobs“ und „Key Lights“. Seit 1.3.17 versteht sie den Spiegel von fm1-base (`mirror = true`): Laut README
  läuft eine fm1-base-Firmware damit ohne weitere Installation (Polly, LOOM-8 bis 0.18.2 u. a.). Laut README gehen
  auch die Knobs und Lights über fm1-bases Spiegel. KLASSIK übernimmt **keinen** Code der App, nur fm1-bases eigenen
  Spiegel (`base/device/mirror.c`, MPL-2.0).
- **Andere Anzeigen** für denselben Spiegel: fm1-bases Seite `base/web/mirror/` und `base/tools/fm1_mirror.py` (ein
  PNG über USB-MIDI).
- **Kosten** (`device_check.py`, fm1-base `290bd39`):

  | Build | App | RAM `.data`+`.bss` | Pool | Pool frei |
  | --- | --- | --- | --- | --- |
  | ohne Spiegel | 265 764 B | 75 784 B | 330 244 B | 13 820 B |
  | `mirror = true`, `MR_SEGW` 30 (Standard) | 270 320 B | 81 656 B | 340 044 B | 4 020 B: **FAIL**, verlangt 8 192 B |
  | `mirror = true`, `MR_SEGW` 80, `APP_REDRAW` | 270 340 B | 81 016 B | 335 244 B | 8 820 B: ok |

  Der Pool des Spiegels (`base/device/mirror.c:206–209`): `mr_seg` 240 Zeilen × 8 Abschnitte × 4 B = 7 680 B,
  `mr_msg` 6 + 5 + 256 + 720 + 1 = 988 B, `mr_wire` 2 + (988 × 8 + 6) / 7 = 1 132 B, zusammen 9 800 B. Mit
  `MR_SEGW` 80 wird `mr_seg` 240 × 3 × 4 = 2 880 B, zusammen 5 000 B. Freier Pool: 344 064 − 335 244 = 8 820 B.
  Preis der breiteren Abschnitte: Eine geänderte Stelle schickt bis zu 80 statt 30 Pixel der Zeile, lauflängenkodiert.
- **Im Simulator geprüft** (`mirror out:FILE`, dekodiert mit `fm1_mirror.py --from`): Auf Rack, Mixer mit
  Pegelanzeigen, laufendem Looper und Edit gleicht das gespiegelte Bild dem Display Pixel für Pixel. Datenmenge mit
  dem ersten ganzen Bild: Looper 150 613 B in etwa 5,9 s ≈ 25 KB/s, Mixer 36 358 B in 3,8 s ≈ 10 KB/s, Edit
  33 984 B in 2,7 s ≈ 13 KB/s. USB-MIDI schafft laut Big-Screen-README etwa 85 KB/s.
- **fm1-emu:** Das Paket mit Spiegel startet und speichert über einen Neustart (UC25HQ80). Den Spiegel selbst prüft
  der Emulator nicht.
- **MASTER vom Computer** (23.12.2026): Im Spiegel ist MASTER die **Stellung** des Reglers, 0..4096 linear
  (`base/include/plat.h`, `plat_master`), nicht die Verstärkung (`APP_GAIN`, das Quadrat). Hat der Computer ihn einmal
  gesetzt, gilt der echte Regler erst wieder, wenn das Display endet oder der Computer `0xFFFF` schickt
  (`base/device/mirror.c`). `master_follow` in `app.c` gibt ihn frei, sobald er sich bewegt.
  Im fm1-emu mit den echten Paketen (`--usb`, `FM1_USB_SEND`, `FM1_BENCH_KEYS` mit `pot:`): Regler 50 %, Computer 10 %,
  Regler auf 70 %. Das Paket vom 21.12. bleibt bei 10 %, das neue (`e772326b…`) zeigt 69 %. Am Gerät mit HAFEN bestätigt (Fabio, 23.12.2026).
- **Andere Firmwares:** Den Spiegel muss jede Firmware selbst mitbringen, eine gemeinsame Schicht gibt es nicht
  (README von Big Screen). OberVave (zvenson, GPL-3.0) schickt ihr Bild seit 3.3.2 in Big Screens eigenen
  Nachrichten (`F0 7D 46 53 …`, `firmware/src/screen_mirror/README.md` dort, MIT); seit 3.3.1 kennt sie den
  UC25HQ80 (ihr README), im Hub-Katalog `"chip": "new"`. Auf Fabios Gerät (21.12., OberVave 4.0): ein Hallo
  `F0 7D 46 53 01 F7` brachte 1181 Zeilen-Nachrichten, alle 240 Zeilen, das Bild der Seite PERFORM.
  Big-Screen-Fassungen weiterer Firmwares baut laut README aikellogg.com („Make a Big Screen“, nicht geprüft).
- **Felucca 1.8.5 und die Wege zu Big Screen** (gelesen 21.12.2026): Mit Felucca 1.8.5 (`FM-1_918`) zeigt Big Screen
  „This FM-1 runs another firmware … doesn't send its screen“ und schlägt zwei Wege vor (Fabios Bildschirmfoto).
  - **aikellogg.com, „Big Screen Firmwares“** (Patrick Kellogg, der Autor von Big Screen): fertige, inoffizielle
    Fassungen von Hub-Firmwares, „the released version, with only the Big Screen, Big Knobs and Key Lights code
    added“; die Änderungen als Patch je Build, unter der Lizenz der Firmware (Seiten-Skript `assets/index-*.js`).
    Laut `bigscreen/builds.json`: 245 gebaut, 18 „squeeze“ (verkleinert), 60 schon mit Big Screen, 216 nicht
    verfügbar. Felucca 1.8.5: `state: built`, `chip: new`, 612 216 B, SHA-256 `d302f145…`, Paket und Patch unter
    `pfkellogg.github.io/fm1-big-screen-builds/fw/felucca-1.8.5-bigscreen.{fwsc,patch}`. Aufspielen laut Seite mit
    M-Flasher, Rückweg über das Original aus der Hub. Geladen am 21.12.: SHA-256 und Größe stimmen mit der Liste;
    `fm1_install.py` nimmt es an (Felucca-Loader im Paket), Kennung **`FM-1_900`** statt `FM-1_918` wie das
    Original. Der Patch ändert `felucca.c`, `lcd.c`, `main.c`, `fm1_input.h`, `usb.c` und bringt den Spiegel mit
    (`fm1bs_mirror.c`, `screen_mirror.c`); in `usb.c` erkennt er nur `F0 7D 'F' 'S'` (6–8 B), die Update-Nachrichten
    gehen weiter an ihren Zweig. **Am Gerät (21.12., abends):** aus dem laufenden Felucca 1.8.5 mit `fm1_install.py`
    aufgespielt (Big Screen vorher beendet); Fabio: „hat geklappt, Big Screen zeigt Felucca“. Knobs, Lichter und
    Klicks nicht berichtet. Später, mit Big Screen beendet: Der Port „Felucca“ war da, aber das FM-1 antwortete auf
    nichts (M-UPGRADE-Abfrage, MIDI-Identität, Big-Screen-Hallo, je mehrmals); nach Aus- und Einschalten meldete es
    sich als `FM-1_900  [running]`. Ursache unbekannt, nur einmal gesehen.
  - **Zurück zu KLASSIK** (21.12., abends, `fm1_install.py --yes` aus der laufenden Felucca-Fassung, Paket
    `239627b0…`): `the loader writes only the sectors that changed (fast install)`, `done: the FM-1 runs FM-1_7700`;
    `--info` danach `FM-1_7700  [running]  port: Felucca` (der alte Portname; vermutlich merkt sich macOS ihn bis zum
    nächsten Einstecken, nicht geprüft). Fabio: „Gespeicherter Stand ist da, Big Screen zeigt KLASSIK“. KLASSIKs
    Einstellungen haben also Felucca 1.8.5 und seine Big-Screen-Fassung überstanden (nicht im Flash nachgesehen).
  - **M-VAVEs „Official Open“** (`github.com/m-vave/fm1_open`, V14 vom 19.10.2026; Lizenz der App GPLv3 mit
    Ausnahme für das SDK, die Klang-Engine nur als Binär-SDK): M-VAVEs eigene, offene Firmware (8 Spuren, 8
    Sample-Plätze, DX7-Bibliothek), installiert über die „FM1 Workbench“ (`open.m-vave.com/fm1-workbench`); „Force
    flash (migrate from other firmware)“ ist laut README nur mit ausgewählten Firmwares geprüft, „not a guarantee“.
    Big Screens eigene Firmware ist Official Open plus Spiegel (`pfkellogg/fm1_open`, Branch `screen-out`).
    Das Paket bringt einen eigenen Boot-Bereich mit (`sdk/Package.cs`, `BuildFlash`: `uboot.boot`,
    `boot-config.bin`); dass der m-bootloader danach weg ist, ist **wahrscheinlich, nicht geprüft** (vgl. „Sicherheit
    beim Flashen“). Ob Official Open den UC25HQ80 kennt, war im Quellcode nicht zu finden (keine Treffer für
    `B36014`/`UC25HQ80`; der Flash-Zugriff kann im Binär-SDK liegen).
- **Bedienen mit der Maus** (Fabio, 21.12., OberVave 4.0): Das Bild kommt, aber Klicks auf Taster, Tasten und Knobs
  tun nichts, auch kein Ton. Grund im Code: Big Screen schickt einen Klick als `F0 7D 46 53 07 id down F7` (Taste),
  `… 04 …` (Drehen), `… 06 …` (MASTER) (`src/knobs.rs`), bei fm1-base über dessen eigene Fernbedienung (`src/main.rs`
  `send_remote`, `src/fm1base.rs`). OberVave nimmt nur das 6 Byte lange Hallo an (`sm_sysex` in
  `firmware/src/screen_mirror/screen_mirror.c`, `mirror_poll` in `obv_mirror.h`). fm1-bases Spiegel nimmt Taster,
  Tasten, Drehen und MASTER an (cmd 0x54, `base/device/mirror.c`); laut README funktionieren Big Knobs und Key Lights
  daher mit fm1-base-Firmwares wie KLASSIK.
- **KLASSIK auf dem Gerät mit Big Screen** (21.12., aus dem laufenden OberVave mit `fm1_install.py` aufgespielt, danach
  `FM-1_7700  [running]  port: KLASSIK FM-1`): Bild kommt; ein Klick auf eine Taste im Streifen spielt einen Ton;
  die Lichter im Streifen leuchten mit; die Knobs (Ansicht „Knobs“) gehen (Fabio, Bildschirmfoto der Seite ARP).
  Klicks auf die Taster gehen (Fabio, 21.12. nachmittags: SEL wählt den nächsten Part, OCT+ hebt die Oktave). Tasten
  am FM-1 bei offener App: „keine Verzögerung“ (nach Gehör, nicht gemessen).
  Nach dem Aufspielen zeigte KLASSIK einen gespeicherten Stand (Part 3 ACID gewählt, ARP auf Part 3–6, Part 5
  ORGAN), nicht die Grundeinstellung: OberVave hat KLASSIKs Speicher offenbar nicht überschrieben (nicht im Flash
  nachgesehen).
- **Nach Gehör geprüft, nicht gemessen** (21.12., keine Verzögerung gehört): Solange eine Anzeige verbunden ist,
  wartet ein Bild bis zu 150 ms auf Platz in der USB-Leitung (`MR_PUMP_MS`). Dabei warten auch die Tasten und der
  MIDI-Eingang der Hauptschleife (`base/device/mirror.c:116–122`). Klang, Looper und Arp laufen im Audio-Interrupt
  und warten nicht. Ohne Anzeige kostet der Spiegel laut `mirror.c` nur eine Abfrage je Zeichenbefehl.

## Parts: Kosten je Engine und Speicher (Stand 27.10.2026)

- **Kosten je Stimme**, gemessen im Host-Simulator auf dem Mac (M3, `-O2`). `kl_render` über 4000 Blöcke (2,9 s Klang),
  das Beste aus drei Läufen. ANALOG mit SOFT PAD, weil SAW LEAD einstimmig ist; DRUMS mit sechs verschiedenen
  Instrumenten, weil jedes nur eine Stimme hat. Die Werte sind Mac-Zeit, nur das Verhältnis zählt:

  | Engine | 1 Stimme | 6 Stimmen | je Stimme | relativ zu FM6 |
  | --- | --- | --- | --- | --- |
  | ANALOG | 1,66 ms | 5,27 ms | 0,88 ms | 0,8 |
  | PHASE | 0,58 ms | 3,07 ms | 0,51 ms | 0,45 |
  | WHEEL | 1,47 ms | 7,14 ms | 1,19 ms | 1,05 |
  | FM6 | 1,27 ms | 6,79 ms | 1,13 ms | 1,0 |
  | DRUMS | 3,02 ms (BD) | 7,88 ms (5 klangen) | ~1,6 ms | ~1,4 |
  | ACID | 8,38 ms | (einstimmig) | 8,38 ms | 7,4 |

  Daraus die Kosten in `engines.c` (`COST`, Zehntel einer FM6-Stimme). Die Obergrenze für alle Parts zusammen ist
  `KL_BUDGET` = 240, also 24 FM6-Stimmen.
  - Nach der bisherigen Schätzung (FM6 mit sechs Stimmen 7–13 % von 360 MHz) entspricht das 28–52 % der CPU. Das ist
    **unsicher**, solange es nicht auf dem Gerät gemessen ist.
- **RAM mit vier Parts** (`tools/device_check.py`): `.data` + `.bss` von 35 052 B auf 53 040 B von 98 304 B. Das
  sind 18 KB für die drei zusätzlichen Parts (Stimmen, Zustände der Engines, je ein Ausgabepuffer). App 207 704 B.

- **Sechs Parts** (28.10.2026, `tools/device_check.py`): RAM `.data` + `.bss` 61 784 → 73 864 B von 98 304 B
  (+12 080 B für zwei Parts, geschätzt aus den vier Parts: 2 × 6 000 B); Pool 272 900 → 289 284 B von 344 064 B
  (+2 × 8 192 B Looper-Spuren, 2 048 Ereignisse × 4 B); App 234 128 B. Die Obergrenze (`KL_BUDGET` 240) gilt für alle
  Parts zusammen: mehr Parts heißt nicht mehr Stimmen.
- **Rückgängig je Part** (29.10.2026, `tools/device_check.py`): `lp_undo` je Part statt einmal, +5 × 2 048 × 4 B =
  40 960 B; Pool 289 284 → 330 244 B von 344 064 B (gemessen wie gerechnet), frei 13 820 B; RAM 73 864 → 73 880 B
  (Zähler und Länge je Part im Zustand des Loopers); App 234 128 → 234 220 B.

## Mixer: Messungen (Stand 27.10.2026, nur Simulator)

- **Pegel:** LEVEL ist eine Tabelle 2048 × 10^(dB/20) (Q11) für −40 … +6 dB. Part 1 (VA, SAW LEAD, MASTER 50 %) misst
  bei 0 dB −31,5 dBFS wie vorher, bei −6 dB −37,6 dBFS (1026 / 2048 = −6,02 dB).
- **Pan:** Ganz links ist der rechte Kanal 0, links ~110 000 bei −6 dB; ein Viertel rechts (R25) gibt rechts voll,
  links halb.
- **Gleiten:** Jede Verstärkung gleitet mit einer Zeitkonstante von 256 Samples (5,8 ms). Ganz bei 0 ist sie nach
  ln(2048) × 256 ≈ 1950 Samples (~44 ms).
- **Limiter:** ACID SCREAM, +6 dB, voller MASTER, akzentuierte Noten 84, 90 und 96. Der Ausgang bleibt bei −0,5 dBFS,
  ohne Limiter wäre er bis ~6 dB darüber. Die Decke ist 8 388 607 × 10^(−0,5/20) = 7 919 000. Die Verstärkung
  rechnet ohne 64-Bit-Division: (7 919 000 · 16) / (Spitze / 4096) in 32 Bit.
- **Speicher** (`tools/device_check.py`): App 210 964 B, RAM 53 200 B (+160 B gegenüber den Parts).

## Looper: Rechnungen und Messungen (Stand 27.10.2026, nur Simulator)

- **Zeitraster:** 192 Ticks je Viertel, 4/4, höchstens 16 Takte = 16 × 4 × 192 = 12 288 Ticks (passt in 16 Bit). Ein
  Tick dauert bei 120 BPM 60 000 / (120 × 192) = 2,6 ms, bei 240 BPM 1,3 ms.
- **Genauigkeit:** `app_render` rendert den Block (256 Frames) in acht Schritten zu 32 Frames; vor jedem Schritt
  spielt der Looper die fälligen Noten. Eine Note kommt also bis zu 32 / 44 100 = 0,73 ms zu früh. Aufgenommen wird
  die Position am Anfang des Blocks, in dem die Note auch klingt (Tasten über die Warteschlange, MIDI direkt).
  `kl_render` mit 32 statt 256 Frames achtmal aufzurufen kostet je Aufruf vier `ensure_loaded` und die Leerung der
  Tasten-Warteschlange; wie viel das auf dem Gerät ist, ist **ungemessen**.
- **Fortschritt je Schritt** (Ticks, Q16): BPM / 60 × 192 × 32 / 44 100 × 65 536 = BPM × 152,174; im Code
  BPM × 152 174 / 1000 in 32 Bit (240 × 152 174 = 36,5 Mio. < 2³¹). Abweichung vom exakten Wert 152,1743: 2 · 10⁻⁶.
- **Speicher:** je Part 2048 Ereignisse zu 4 B (Tick 16 Bit, Note, Velocity), dazu ein Puffer zum Zurücknehmen:
  (4 + 1) × 2048 × 4 B = 40 960 B im Pool. `tools/device_check.py`: Pool 69 384 → 110 344 B (+40 960, wie
  gerechnet) von 344 064 B; RAM 53 200 → 55 200 B; App 210 964 → 219 364 B. Eine Spur fasst 1024 Noten
  (an und aus); 16 Takte mit 1/16-Hi-Hats, Kick und Snare auf jedem Schlag sind 16 × (16 + 4 + 4) = 384 Noten.
- **Klick:** Sinus (Magic-Circle-Oszillator in 32-Bit-Festkomma), 1,5 kHz auf der Eins, 1 kHz sonst, fällt mit
  τ = 512 Samples (11,6 ms), nach ~40 ms −30 dB. Gemessen im Simulator bei MASTER 50 %: Eins 158 141 → −34,5 dBFS,
  andere Schläge 94 108 → −39,0 dBFS (eine Stimme: −31,5 dBFS); bei vollem MASTER ein Schlag 376 708 → −27,0 dBFS.
- **Aufnahme und Abspielen ohne Doppel:** Eine aufgenommene Note, die (nach QUANT) noch vor der Abspielposition
  liegt, hat schon live geklungen; sie wird in dieser Runde einmal übersprungen (Bit 7 der Velocity). Dasselbe gilt
  für eine Note kurz vor dem Ende des Vorzählers, die auf Tick 0 rückt (innerhalb einer halben QUANT-Stufe, bei OFF
  24 Ticks).

## Step-Sequencer (Stand 28.10.2026, nur Simulator)

- Kein eigener Speicher für Steps: Sie sind die Ereignisse des Loopers (Step = 1/16 = 48 Ticks, eine Note gehört zu
  dem Step, dessen Mitte sie auf ±24 Ticks trifft). `tools/device_check.py`: App 219 364 → 226 936 B, RAM
  55 200 → 55 328 B, Pool unverändert 110 344 B.
- Tastenbelegung: `PLAT_WHITE_KEYS` = {0, 2, 4, 6, 7, 9, 11, 12, 14, 16, 18, 19, 21, 23, 24, 26} (`base/include/plat.h:28`),
  F3 = Taste 0; die Tasten haben Lichter (`plat_leds(buttons, keys)`, ebd.).
- Die Schriften enthalten nur ASCII bis Zeichen 126 (`base/tools/gen_font.py:126`): „·“ der Mockups ist auf dem Gerät
  „ - “.

## Effekte: Quellen und Speicher (Stand 28.10.2026, Recherche vor der Übernahme)

- **Mutable Instruments (github.com/pichenettes/eurorack, Commit `f4cfa76`, 12.10.2026):** README, Abschnitt
  „License“: „Code (STM32F projects): MIT license“, „Code (AVR projects): GPL3.0“. Rings, Clouds, Elements, Beads und
  Plaits sind STM32-Module; die Dateiköpfe tragen den MIT-Text („Copyright 2014 Emilie Gillet. Permission is hereby
  granted …“, z. B. `rings/dsp/fx/reverb.h`). Plaits nutzen wir schon für DRUMS (LICENSING.md).
- **Hall:** `rings/dsp/fx/reverb.h` und `clouds/dsp/fx/reverb.h` sind derselbe Aufbau: vier Allpässe zur Diffusion,
  dann zwei Schleifen mit je zwei Allpässen, Tiefpass und einer von einem LFO bewegten Verzögerung (Griesinger/
  Dattorro-Art). Gerechnet in `float`, gespeichert in 16 bzw. 12 Bit (`fx_engine.h`). Abhängigkeiten: `stmlib`
  (`Clip16`, `Interpolate`, `CosineOscillator`, MIT), ein Port nach C wie bei Plaits und Open303 nötig.

  | Quelle | Puffer | Speicher | Verzögerungen | gebaut für | bei 44,1 kHz |
  | --- | --- | --- | --- | --- | --- |
  | Rings | `FxEngine<32768, FORMAT_16_BIT>` | 65 536 B | 21 617 Samples | 48 kHz (`rings/dsp/dsp.h:39`) | Zeiten × 48 000 / 44 100 = × 1,088 |
  | Clouds | `FxEngine<16384, FORMAT_12_BIT>` | 32 768 B | 16 375 Samples | 32 kHz (`clouds/clouds.cc:115`) | Zeiten × 32 000 / 44 100 = × 0,726 (Raum kleiner); auf 44,1 kHz umgerechnet 22 567 Samples, passt nur in 32 768 |

- **Chorus:** `plaits/dsp/fx/ensemble.h` (`FxEngine<1024, FORMAT_32_BIT>`, 4 096 B) oder `rings/dsp/fx/chorus.h`
  (2 048 × 2 B). **Verzerrung:** `plaits/dsp/fx/overdrive.h` (ohne Puffer).
- **Delay:** einfach genug für eigenen Code (MPL-2.0), im Takt des Loopers. Speicher bei 44,1 kHz, 16 Bit, zwei Linien
  (Ping-Pong): 2 × Sekunden × 44 100 × 2 B.
- **Pool-Budget:** 344 064 − 110 344 (belegt mit Looper) − 8 192 (Reserve) = 225 528 B frei.

  | Delay je Seite | Delay | + Hall Rings (65 536) | bleibt | + Hall Clouds-Größe (32 768) | bleibt |
  | --- | --- | --- | --- | --- | --- |
  | 0,5 s | 88 200 B | 153 736 B | 71 792 B | 120 968 B | 104 560 B |
  | 0,75 s | 132 300 B | 197 836 B | 27 692 B | 165 068 B | 60 460 B |
  | 1,0 s | 176 400 B | 241 936 B | passt nicht | 209 168 B | 16 360 B |

  Ein Delay mit halber Rate (22,05 kHz, dunkler wie Band) bräuchte die Hälfte.
- **Rechenlast:** nicht gemessen. Der Hall rechnet je Sample etwa 14 Lese- und 12 Schreibzugriffe mit
  16-Bit-Umwandlung und rund 40 Gleitkomma-Operationen; wie viel das auf dem FM-1 ist, ist **unsicher**. Messen wie
  bei den Engines: erst relativ zu einer FM6-Stimme im Simulator, dann auf dem Gerät.

## Effekte: Umsetzung und Messungen (Stand 28.10.2026, nur Simulator)

- **Rings' Hall, wie Rings ihn belegt** (`rings/dsp/part.cc`, Stand `f4cfa76`, im Modell „String and reverb“):
  `set_diffusion(0.625f)`, `set_time(0.35f + 0.63f * damping)`, `set_input_gain(0.2f)`,
  `set_lp(0.3f + brightness * 0.6f)`, `set_amount(0.1f + damping * 0.5f)`. Übernommen: Diffusion und Eingang fest,
  DECAY 0–100 % = `set_time` 0,35 … 0,98, TONE 0–100 % = `set_lp` 0,3 … 0,9; `amount` = 1 (Send-Effekt: nur der Hall).
  Einstellbar sind in `reverb.h` nur `amount`, `input_gain`, `time`, `diffusion` und `lp`; die Längen der
  Verzögerungen stehen fest im Code (Reserve-Liste), daher kein SIZE. Der Hall nimmt `left + right` mono und gibt
  zwei Schleifen als links und rechts aus.
- **Speicher der Delay-Lines:** zehn Leitungen, jede ein Sample hinter der vorigen (`fx_engine.h`, `DelayLine::base`):
  150 + 214 + 319 + 527 + 2 182 + 2 690 + 4 501 + 2 525 + 2 197 + 6 312 = 21 617 Samples plus 10 = 21 627 ≤ 32 768
  (die Maske braucht eine Zweierpotenz, also 65 536 B).
- **Pool mit Effekten** (`tools/device_check.py`): 110 344 + 88 200 (Delay, 2 × 22 050 × 2 B) + 8 820 (PRE,
  4 410 × 2 B) + 65 536 (Hall) = 272 900 B von 344 064 B, gemessen 272 900 B; frei 71 164 B. RAM `.data` + `.bss`
  55 328 → 61 784 B (die Sends und Rückwege je Block: 2 × 256 × 4 + 2 × 512 × 4 = 6 144 B). App 226 936 → 235 452 B.
- **Rechenlast relativ zu FM6**, wie bei den Engines (Mac M3, `-O2 -ffp-contract=off`, 4 000 Blöcke zu 32 Frames,
  das Beste aus drei Läufen; eine FM6-Stimme = (6 Stimmen − 1 Stimme) / 5 = (8,84 − 1,68) / 5 = 1,43 ms):

  | Effekt | Zeit | relativ zu einer FM6-Stimme |
  | --- | --- | --- |
  | DELAY | 0,37 ms | 0,26 |
  | HALL (mit PRE) | 1,44 ms | 1,0 |
  | beide | 1,75 ms | 1,2 |

  Das ist ein Mac, nur das Verhältnis zählt; auf dem FM-1 **unsicher**. Ein Effekt, an den kein Part schickt, schläft,
  sobald sein Ausgang länger still war, als etwas in seinen Leitungen braucht (Delay 0,5 s, Hall 32 768 + 4 410
  Samples), und kostet dann nichts.
- **Pegel** (Host-Simulator, Part 1 SAW LEAD, MASTER 50 %, Send 100, LEVEL 0 dB, `tests/fx.txt`): das erste Echo
  223 038 gegen 223 166 der Note (gleich laut, −31,5 dBFS), nur links; das zweite 0,5 s später rechts 73 999
  (FDBK 35 % und TONE 70 % in der Rückkopplung). Der Hall 0,25–0,55 s nach dem Ende einer 600-ms-Note: −41 dBFS,
  etwa 10 dB unter der Note, links und rechts; bei DECAY 50 % fällt er im Test mit einem Impuls etwa 30 dB je Sekunde
  (RT60 also etwa 2 s, grob).
- **Delay-Zeit:** 44 100 × 60 / BPM × k / 24 = 110 250 × k / BPM Samples (k in 24steln einer Viertel: 1/32 = 3 …
  1/4 = 24); über 22 050 halbiert. Bei 40 BPM: 1/4 = 66 150 → 33 075 → 16 537 (1/16), 1/8. = 49 612 → 24 806 →
  12 403 (1/32.); mehr als zwei Halbierungen kommen bei 40–240 BPM nicht vor.

## LFO: was die Engines annehmen (Stand 29.10.2026, nur Simulator)

Quellen: `engines/src/felucca_engine.h` (`vmod_t`: Tonhöhe, Lautstärke-Rampe, `cutoff`, `shape`, `fine`, MIT),
`engines/src/eng_analog.c`, `eng_phase.c`, `eng_wheel.c`; KLASSIKs `dsp/eng_fm6.c`, `dsp/fm6/msfa.c`,
`dsp/eng_acid.c`, `dsp/acid/acid.c`.
- ANALOG (VA): `m->cutoff` ins Filter, `m->shape` als Pulsbreite (`analog_osc`, `pw`) bzw. bei SUB/SYNC als
  Tonhöhe von Oszillator 2 (`analog_render_x`); SAW, SQR, TRI, SIN ändern sich mit SHAPE nicht.
- PHASE (PD): `m->cutoff` und `m->shape` addieren sich beide zur DCW-Tiefe (`phase_loop`): ein Ziel, „DCW“.
- WHEEL (ORGAN): nur `m->inc` (Tonhöhe) und die Lautstärke; kein Filter, keine Form.
- FM6 (msfa): nur die Tonhöhe hat einen LFO-Eingang (`pitchmod`), keine Amplitudenmodulation; KLASSIK gibt eine
  Tonhöhen-Zugabe (Q24 je Oktave) und multipliziert den Block mit einer Rampe.
- ACID (Open303): keine Modulationseingänge; KLASSIK setzt je Block den Cutoff und einen Frequenzfaktor.

Messung (Simulator, 1/4 bei 120 BPM = 2 Hz, Tiefe 100, gehaltene C4, 25-ms-Fenster; Schwankung = größter / kleinster
Wert, ohne LFO → mit LFO): VA PITCH Nulldurchgänge 2,1 → 5,2, FILTER Pegel 1,8 → 10,2, AMP Pegel 1,8 → 190, SHAPE
(SAW) unverändert, SHAPE mit SYNC Helligkeit 1,08 → 1,57; PD DCW Helligkeit 1,05 → 1,95, PITCH Nulldurchgänge
1,1 → 4,3; ORGAN PITCH 1,3 → 4,6, AMP Pegel 1,4 → 263; FM6 PITCH 1,2 → 4,3, AMP Pegel 2,1 → 921; ACID FILTER
Nulldurchgänge 4,4 → 12,6, PITCH Periode bis 86 statt 168 Samples (eine Oktave). Helligkeit = Effektivwert der
ersten Differenz durch den Effektivwert. Nach Gehör noch nicht geprüft.

## Hüllkurve von VA, PD, ORGAN: Auflösung (Stand 29.10.2026, aus dem Code)

Quelle: `env_tick` in `firmware/klassik/dsp/engines.c`, einmal je Block (32 Samples = 32 / 44 100 s = 0,7256 ms);
die Werte ATK, DEC, SUS, REL (0–127) und ENV > FILTER (`fenv`, −64 … 63) stehen im Preset (`preset_t.env[4]`,
`preset_t.fenv` in `engines/src/felucca_engine.h`).

- ATK: je Block `+ 2^24 / (1 + ATK² / 8)`, also 1 + ATK²/8 Blöcke bis oben: ATK 0 → 1 Block (0,7 ms), 64 → 513
  Blöcke (372 ms), 127 → 2017 Blöcke (1,46 s). Fein, jeder Schritt ändert etwas.
- DEC: je Block `− (env − SUS) >> (1 + DEC / 16)`: die Zeitkonstante ist 2^(1 + DEC/16) Blöcke, DEC/16 ganzzahlig,
  also **8 Stufen**: 2 … 256 Blöcke = 1,5 … 186 ms. 16 Reglerschritte klingen gleich.
- REL: je Block `− env >> (2 + REL / 16)`: 2^(2…9) Blöcke = 2,9 … 371 ms, ebenfalls **8 Stufen**; bis −66 dB
  (`2^24 / 2000`) dauert es ln(2000) ≈ 7,6 Zeitkonstanten, höchstens etwa 2,8 s.
- SUS: `SUS << 17`, 127 → 99,2 % von 2^24. Fein.

Folge für v0.8: Werden die Hüllkurven einstellbar, brauchen DEC und REL eine feine Kurve (eine Zeitkonstante je
Wert, z. B. aus einer Tabelle), sonst ändert sich bei 15 von 16 Reglerschritten nichts. Welche Längen (bis wie viele
Sekunden) gut klingen, nach Gehör; mit Gerät nachmessen (CONCEPT.md „eigene Hüllkurve verfeinern“).

**Umgesetzt (v0.8, 29.10.2026):** je Block `− ((x >> 9) · k) >> 7` mit k = 2^−s in Q16, s = 1 + DEC/16 (REL:
2 + REL/16) mit Bruchteil (`ENV_FRAC`: 65536 · 2^(−j/16)); (x >> 9) · k passt in 32 Bit (2^15 · 2^15). Angezeigt
die Zeit bis −60 dB: ln(1000) / −ln(1 − 2^−s) Blöcke (`ENV_T60`): DEC 7 ms … 2,5 s, REL 17 ms … 4,9 s. Gemessen im
Simulator (`tests/env.txt`, Probe `envq`): SUS 0, DEC 98 (697 ms): nach 100 / 171 / 250 / 343 ms 38 / 19 / 8 / 3 %
(erwartet 10^(−3t/697): 37 / 18 / 8,4 / 3,4 %); REL 82 (697 ms) ab 79 %: nach 171 / 343 ms 14 / 2 % (erwartet 14,6 /
2,7 %).

## Filter von ANALOG (VA): was die Kurve auf FLT zeigt (Stand 29.10.2026, aus dem Code)

- Simpers trapezoidaler State-Variable-Filter, 2-polig, als Tiefpass (12 dB/Oktave): `tsvf_coef_k`, `tsvf_lp` in
  `engines/src/dsp.c`; KLASSIK setzt den Typ `P_FTYPE` auf 0 (Tiefpass, `load` in `dsp/engines.c`).
- Cutoff: CUT 0–127 → 30 Hz · (16000 / 30)^(CUT/127), also 30 Hz … 16 kHz (`cutoff_hz` in
  `engines/tools/gen_engine_tables.py`); dazu ENV > FILTER und der LFO (`m->cutoff`, je 1/256 Schritt) und KTR
  (Abstand zur Taste C4, `eng_analog.c` Zeile 62).
- Resonanz: Dämpfung k = (8192 − RES · 7600 / 127) / 4096 = 2,0 … 0,144 (Q = 1/k = 0,5 … 6,9, Spitze +16,8 dB).
- Die Kurve auf FLT: |H|² = 1 / ((1 − r²)² + (k r)²), r = f / Cutoff (der analoge Prototyp; der trapezoidale Filter
  weicht nahe der halben Abtastrate ab, die Tabelle begrenzt den Cutoff auf 0,45 · 44 100 Hz). Ohne KTR, ENV und LFO.
- Geprüft (`tests/edit.txt`, Probe `fc`): CUT 64 → 710 Hz, 0 → 30 Hz, 127 → 16 000 Hz.

## FM6: Algorithmen als Bild (Stand 29.10.2026)

Quelle: `ALGORITHMS[32][6]` in `dsp/fm6/msfa.c` (msfas FmCore-Flags; abgefragt über `fm_algorithm_flags`, nicht in
die App kopiert, Apache-2.0). Je Operator (FmCore-Reihenfolge: OP6 zuerst) Bits 0–1 der Bus, in den er schreibt (0:
Ausgang = Träger), Bit 2 addiert, Bits 4–5 der Bus, den er liest (seine Modulatoren: wer zuletzt auf diesem Bus
stand), Bit 6/7 Feedback in/aus. `kl_fm6_algo` (`dsp/eng_fm6.c`) macht daraus Träger, Modulatoren je Operator und die
Feedback-Schleife. Alle 32 als Bild mit der DX7-Algorithmentabelle verglichen (Screenshots im Simulator, 29.10.);
im Test (`tests/fm6.txt`) 5 (drei Paare, FB auf 6), 16 (OP1 unter 2, 3 + 4, 5 + 6), 4 (Feedback 4 → 6), 32 (sechs
Träger).

## Presets v1.0: Messungen (Stand 02.11.2026, nur Simulator)

- **Pegel**, Host-Simulator, MASTER 50 %, eine Note C4 (Taste 7, Anschlag 100) 1 s gehalten, Peak in dBFS
  (`tests/presets.txt`, gleiche Reihenfolge; die Grenzen dort: gemessen −4 … +3 dB). Zum Vergleich die alten Presets
  derselben Engine, gemessen mit derselben Note (Skript im Scratchpad, nicht im Repo):

  | Engine | neu (Peak dBFS) | alte Presets (Spanne) |
  | --- | --- | --- |
  | VA | SYNC LEAD −29,7, FAT BASS −31,2, POLY KEYS −34,3 | −34,6 … −24,9 |
  | PD | BASS −27,2, E.PIANO −28,4, SWEEP PAD −31,5, RESO LEAD −30,3, FOLD BASS −26,9, CHIME −28,0 | −32,8 … −28,3 |
  | ORGAN | BLUES −30,9, BALLAD −31,2, MELLOW −31,6, CHAPEL −35,0, REED −32,2, CLARINET −32,8, BRIGHT −32,2 | −37,7 … −30,9 |
  | FM6 | HARPSI −31,3, VIBES −32,9, STRINGS −32,9, FLUTE −36,0 | −35,8 … −29,3 |
  | ACID (ohne Accent) | DARK −30,5, OPEN −28,3, HOLLOW −32,0, CHIRP −27,4 | −33,2 … −27,1 |
  | DRUMS BD / SD / CH | TECH −23,4 / −25,5 / −26,9, BOOM −25,4 / −27,5 / −28,8, LOFI −23,6 / −26,6 / −28,4, TIGHT −26,8 / −24,8 / −32,1 | BD −26,1 … −22,7, SD −29,0 … −24,3, CH −30,2 … −29,0 |

  Korrigiert nach der ersten Messung: PD CHIME (RTRI/RTRP mit RING) maß −38,7 dBFS Peak, RMS −62,4 dBFS (BELL
  −53,8): als DSIN/RSAW mit RING und FOLD 30 neu, von drei Varianten die lauteste. LOFI: CH −24,9, Tamburin −25,2
  dBFS, 4 dB über den anderen Kits; DRIVE 55 → 40 und Hats/Becken leiser (CH −27,7). TECH CP −23,3 → −25,1 dBFS.
- **PD mit zweiter Linie schwankt je Note.** `phase_note_on` (`engines/src/eng_phase.c`) setzt die Phase der zweiten
  Linie auf 0, die der ersten nicht. Mit MIX und kleinem DTN addieren sich beide je nach Startphase oder löschen sich
  teilweise aus: E.PIANO (DTN 4 Cent, bei C4 eine Schwebung alle 1/(261,6 Hz × (2^(4/1200) − 1)) ≈ 1,7 s) maß
  einmal −32,2 und einmal −37,2 dBFS. Deshalb E.PIANO mit DTN 0 (danach −28,4 dBFS). Die Flächen und Leads mit DTN
  (SWEEP PAD 8, RESO LEAD 7, wie die alten STRING 12, WIRE 7) behalten das Schweben; das ist gewollt.
- **Glyphen:** jede neue Glyphe liegt mindestens 143 (Summe der acht Unterschiede auf 0–255, wie GLYPHS sortiert)
  von der nächsten ihrer Engine; unter den alten Presets ist der kleinste Abstand 38 (VA). Die GLYPHS-Reihenfolge ab
  BRASS in `tests/sounds.txt` ist in Python nachgerechnet und stimmt mit dem Simulator überein (POLY KEYS, 144, jetzt
  an vierter Stelle; MARIMBA an neunter). Der Tab GLYPHS ist seit dem 02.11. gestrichen (DECISIONS.md); der Abstand
  bleibt das Maß dafür, dass sich die Glyphen in LIST und in der Kopfzeile unterscheiden.
- **FM6:** die beschreibenden Werte der vier neuen Stimmen nach der Regel im Kopf von `eng_fm6.c` gerechnet
  (ATK, DEC, REL = (99 − Rate des langsamsten klingenden Trägers) × 99 / 80, gerundet; SUS höchster L3 der Träger;
  MOD lautester Modulator); dieselbe Rechnung ergibt für E.PIANO dessen Werte 5, 95, 48.
- **Stimmen-Kosten je Preset** (Mac M3, `-O2`, `kl_render` über 4000 Blöcke, das Beste aus drei Läufen, 6 Stimmen
  klingen; nur das Verhältnis zählt): FM6 E.PIANO 8,9 ms; PD BRASS 2,5, E.PIANO 3,2, STRING 3,8, SWEEP PAD 4,3,
  CHIME 6,5 ms; ORGAN FULL ORGAN 5,2, CHAPEL 1,3 ms; VA SOFT PAD 2,8, POLY KEYS 3,4 ms. Je Stimme also PD BRASS
  ~0,3, CHIME ~0,7 FM6-Stimmen; `COST` rechnet PD mit 0,5. **Unsicher** bis zur Messung auf dem Gerät (DECISIONS.md,
  offene Punkte).
- **Speicher** (`tools/device_check.py`): App 261 144 → 263 188 B (+2 044 B) von 581 564 B, RAM `.data` + `.bss`
  75 624 → 75 656 B (+32 B: `npre` in `set` und `set_kept`, die Tabelle `MORE`), Pool unverändert 330 244 B.

## Neuheits-Check der Signatur-Ideen

Klang-Atlas, Glyphen und Klang-Stammbaum wurden in den genannten Verzeichnissen nicht gefunden (Stand 26.10.).
Verwandtes gibt es: UNDO/COMPARE/MORPH (Clipper), MORPH (DUELL), Undo-Stufen (Skiff), Kategorien/Favoriten (Melodee,
Skiff). Jede einzelne Firmware wurde nicht geprüft: Neuheit **unsicher**.

## Entwicklungsumgebung (Mac M3)

- JieLi-Toolchain ist nur Linux x86-64: Geräte-Build in einem linux/amd64-Docker-Container (Rosetta).
  Quellen: github.com/charlesvestal/fm1-loom/blob/main/BUILDING.md, github.com/isod89/sloop-fm1/blob/main/BUILDING.md.
- Host-Simulator baut nativ mit `cc` (bei uns getestet), Browser-Emulator braucht Emscripten.
- Fonts: Pillow braucht libraqm; die Pillow-Wheels laden libfribidi zur Laufzeit, auf Apple Silicon unter
  `/opt/homebrew/lib` nur mit `DYLD_FALLBACK_LIBRARY_PATH`. Quellen: pillow.readthedocs.io (Building from source),
  Pillow-Quellcode 11.3.0 `src/thirdparty/fribidi-shim/fribidi.c`, fm1-loom BUILDING.md.
- PyCharm hat keine C/C++-Unterstützung, CLion schon (frei für nicht-kommerzielle Nutzung).
  Quelle: intellij-support.jetbrains.com (Thread „PyCharm from CLion“).
- Claude Code: Plugin für JetBrains-IDEs, lädt `CLAUDE.md` zu Beginn jeder Sitzung.
  Quellen: code.claude.com/docs/en/jetbrains, code.claude.com/docs/en/memory.
- Zum Prüfen auf echter Hardware später: **Mocky** zeigt Bilder per USB auf dem 240×240-Display; **fm1-emu** führt
  `.fwsc`-Pakete im Browser und nativ auf Apple Silicon aus.

## Sicherheit beim Flashen (für später)

- Single-Bank-Flash, kein etablierter Rückweg bei abgebrochenem Schreiben (altstrument.org).
- Jede Firmware muss in den Update-Modus zurückfinden, sonst ist das Gerät für Updates gesperrt
  (github.com/aroum/fm1-custom-fw). fm1-base bringt diesen Weg mit; nie entfernen.
- Neuere Geräte (Flash UC25HQ80): Firmwares, die nur den alten Flash kennen, speichern nicht, und manche können keine
  andere Firmware mehr installieren, bis eine USB-Rettung läuft. Der Katalog der Firmware Hub kennzeichnet jede
  Firmware mit `chip` old, new oder any. Rettungs-Werkzeuge, die den Flash lesen und zurückschreiben: FM-1 Transporter
  (kurogedelic), MvaveFM1Unbricker (Quixotic7), jl-uboot-tool (kagaimiq). Quelle: learn.adafruit.com/fm-1-firmware-flasher
  (20.12.2026).
- Andere Firmware über die Firmware Hub (thefirmwarehub.com, gelesen 20.12.2026: Startseite, `/kb/`,
  `/tools/rescue/`): Install in Chrome oder Edge über Web MIDI. Die laufende Firmware liest das Paket und startet
  dessen Update-Loader. Der Update-Weg ist laut Startseite „Felucca's“, derselbe wie in fm1-base. fm1-base lässt die
  Flash-ID absichtlich aus der Identitäts-Antwort, sonst meldet der Installer der Hub „No FM-1 found“
  (`base/device/unity.c:439`). Aus dem laufenden KLASSIK hat ein Update am 20.12. geklappt (`fm1_install.py`).
  **Am Gerät bestätigt (21.12.):** Fabio hat OberVave über die Hub aus dem laufenden KLASSIK installiert. Danach
  meldet das FM-1 `FM-1_9540  [running]` (`fm1_install.py --info`), laut Hub-Katalog OberVave 4.0.
  - Laut `/kb/` nie eine Firmware mit `"chip": "old"` auf das neuere FM-1. Laut Startseite hält eine solche Firmware
    Gespeichertes nur im RAM, und „updates from it may fail“.
  - Laut Startseite ist m-bootloader auf dem neueren Chip „not proven yet“. Auf Fabios Gerät (B36014) liefen am 20.12.
    beide Modi: REC beim Einschalten (Backup mit M-Flasher) und PLAY → MIDI MODE (KLASSIK aufgespielt).
  - „Back to official V15“ installiert M-VAVEs V15. Ein offizielles Update schreibt den ganzen Boot-Bereich seines
    Pakets zurück (m-bootloader `docs/SPEC.md`, Abschnitt zum Konfigurations-Blob). Danach ist m-bootloader also weg,
    samt Wiederherstellungsmenü (PLAY beim Einschalten). Ob V15 das neuere Flash kennt, steht auf den gelesenen Seiten
    nicht.
  - **Abbruch und Fortsetzen, am Gerät (21.12., abends):** Fabio hat Felucca 1.8.5 (Hub-Katalog `chip: new`,
    612 216 B, SHA-256 `c4d82ec1…`) über die Hub aus dem laufenden KLASSIK installiert, während FM-1 Big Screen offen
    war. Die Hub blieb bei 1 % stehen: „stopped: the loader stopped after 1389 requests. Replug and press Install
    again to resume.“ Das Display war schwarz, Big Screen zeigte „The install stopped … close other apps that use it“.
    **Vermutete Ursache, nicht bewiesen:** zwei Programme zugleich am Port des Loaders. Nach dem Schließen von Big
    Screen und dem Hub-Tab meldete `fm1_install.py --info` `ota-FM-1_900  [update loader (update not finished)]
    port: Felucca Update`; `fm1_install.py` mit demselben Paket (Release v1.8.5 auf GitHub, SHA-256 wie im Katalog)
    hat das Update beendet, Fabio: „hat geklappt“. Das bestätigt am Gerät, was `base/bsp/loader/ldr_core.c` verspricht:
    Der Update-Eintrag bleibt, der Loader wartet, ein Installer setzt fort. Den Tipp der Hub „Hold OCT– while
    switching on“ kennt fm1-base nicht (nicht ausprobiert); M-VAVEs Seite oder M-Upgrade, die Big Screen vorschlägt,
    würden den Boot-Bereich samt m-bootloader überschreiben (siehe oben).
  - Ein Wechsel kann Gespeichertes kosten: Die neue Firmware liest das Alte vielleicht nicht oder überschreibt es
    (`/tools/rescue/`, „Back up first“ in `/kb/`). KLASSIKs Daten liegen bei 0xFC000/0xFD000 und 0xDC000/0xDD000.
