# KLASSIK – klassische Synth-Klänge für den M-VAVE FM-1

Eine eigene Firmware für den M-VAVE FM-1: mehrere klassische Synth-Engines in einem „Rack“, mit einer
übersichtlichen Oberfläche, in der jeder Sound ein eigenes Symbol hat (seine **Glyphe**: die acht Parameter des
Sounds als acht Strahlen).

**Status: v1.0 (71 Presets), experimentell.** Getestet im Host-Simulator (bei jedem Push in der CI), im
Browser-Emulator, im [fm1-emu](https://github.com/joakimeriksson/fm1-emu) und seit dem 20.12.2026 auf **einem** FM-1
(dem neueren Modell, siehe unten). Auf dem Gerät geprüft: Farben, Ton, Speichern über Aus- und Einschalten, Updates
aus dem laufenden KLASSIK, die Anzeige in FM-1 Big Screen. Dort noch offen: alle Parts im Einzelnen,
Anschlagdynamik, Looper, Effekte, MIDI, Rechenlast mit vielen Stimmen, Pegel. Stand der Prüfungen:
[docs/RESEARCH.md](docs/RESEARCH.md), offene Punkte: [docs/DECISIONS.md](docs/DECISIONS.md).

![Rack im Host-Simulator (240×240)](docs/img/rack-va.png)
![DRUMS: die Tasten einer Oktave als Pads (240×240)](docs/img/drums-edit.png)
![ACID: die Filterseite mit Live-Glyphe (240×240)](docs/img/acid-edit.png)

## Was es kann (Stand v1.0)

- Sechs Parts gleichzeitig (am Anfang jede Engine einmal), jeder mit eigener Engine, eigenem Sound und eigener
  Oktave; SEL oder SELECT wählt den Part, MIDI-Kanal 1–6 spielt Part 1–6.
- Sechs Engines, sechs Stimmen je Part, 71 Presets:
  - **FM6**: sechs Operatoren wie ein DX7, 32 Algorithmen, auf dem FM-Kern
    [msfa](https://github.com/google/music-synthesizer-for-android) (Apache-2.0, nach C portiert); zwölf eigene
    Presets (keine DX7-Werksklänge).
  - Drei aus [Felucca-Engines](https://github.com/hugelton/Felucca-Engines) (MIT): **VA** (ANALOG),
    **PD** (PHASE, Phase Distortion), **ORGAN** (WHEEL, Zugriegel-Orgel); Presets von Felucca und eigene,
    zusammen VA 15, PD 12, ORGAN 12.
  - **DRUMS**: vier Kits im Stil von TR-606, TR-707, TR-808 und TR-909 und vier eigene (TECH, BOOM, LOFI, TIGHT),
    zwölf Instrumente je Kit, eins je Taste einer Oktave; berechnet auf den Drum-Modellen von
    [Plaits](https://github.com/pichenettes/eurorack) (MIT, nach C portiert) und eigenen (Toms, Clap, Rimshot,
    Cowbell), keine Samples aus den Geräten.
  - **ACID**: ein einstimmiger Bass im Stil der TB-303 mit Slide (gebunden gespielt) und Accent (ENV gehalten), auf
    [Open303](https://github.com/RobinSchmidt/Open303) von Robin Schmidt (MIT, nach C portiert); zwölf eigene Presets.
- Rack-Bildschirm mit Glyphen, Kopfzeile und Reglerzeile.
- Edit-Seiten (EDIT): je Seite vier Parameter auf K1–K4, VA, PD und ORGAN mit vier Seiten (dazu Hüllkurve ENV und
  MORE), die anderen mit zwei; Bilder von Hüllkurve, VA-Filter und FM6-Algorithmus. Die Glyphe verformt sich beim
  Drehen, der Klang ändert sich sofort. HOME halten und einen Regler drehen setzt ihn auf den Wert seines Sounds
  zurück.
- Sounds (GLO, Tab LIST): alle Presets und USER-Sounds als Liste, mit Probenote.
- Eigener Sound: SAVE speichert einen geänderten Sound als USER-Sound seiner Engine (einer je Engine).
- Mixer (GLO): je Part Pegel, Pan, Mute, Solo und die Sends an Delay und Hall (Tab SEND); Ausgang stereo mit Limiter.
- Effekte (FX): ein Ping-Pong-Delay im Takt des Loopers (bis 0,5 s je Seite) und der Hall von
  [Rings](https://github.com/pichenettes/eurorack) (MIT, nach C portiert) mit Vorverzögerung.
- LFO (LFO): je Part einer, im Takt oder in Hz, auf Tonhöhe, Filter, Form oder Lautstärke (je nach Engine, DRUMS
  keiner).
- Arpeggiator (ARP): je Part einer, UP, DOWN, UP-DN, RAND, ORDER, bis 4 Oktaven, LATCH; REC nimmt seine Noten auf.
- Noten-Looper (SEQ, PLAY, REC): eine Schleife für alle sechs Parts, Overdub, die erste Aufnahme legt die Länge fest,
  Vorzähler und Klick, QUANT, eine Stufe Rückgängig je Part (HOME + REC); die Kopfzeile zeigt Takt und Schlag.
- Step-Sequencer (Tab STEP der Looper-Seite): 16 Steps je Takt auf denselben Noten, die weißen Tasten als Steps mit
  Lauflicht, DRUMS je Instrument wie bei einer TR; Note, Anschlag und Länge je Step.
- Speichern über den Neustart hinaus (SAVE): Parts, Sounds, Mixer, Effekte, LFO und Arp. **Die Loops nicht**: Sie
  liegen nur im RAM und sind nach dem Ausschalten weg (Entscheidung vom 27.10.2026, `docs/DECISIONS.md`).
- Tasten mit Anschlagdynamik, MIDI-In (USB, TRS), MIDI-Out (USB), Oktave, Screenreader-Ansagen (fm1-reader).
- Das Display am Computer: [FM-1 Big Screen](https://github.com/pfkellogg/fm1-big-screen) zeigt es über USB, mit
  Klicks auf Tasten, Taster und Regler (siehe unten).

Bedienung: das Handbuch [firmware/klassik/docs/MANUAL.md](firmware/klassik/docs/MANUAL.md), dazu ein Glossar
([GLOSSARY.md](firmware/klassik/docs/GLOSSARY.md)). Als Seite mit Bilderfolgen aus dem Simulator baut es
`firmware/klassik/tools/gen_manual.py` (siehe unten); die CI legt es bei jedem Push als Artefakt `manual` ab.
Konzept und Fahrplan: [docs/CONCEPT.md](docs/CONCEPT.md).

## Aufbau

| Pfad | Was |
| --- | --- |
| `base/` | [fm1-base](https://github.com/charlesvestal/fm1-base) (Git-Submodul, MPL-2.0): Plattform, Host-Simulator, Browser-Emulator, Build- und Installationswerkzeuge |
| `engines/` | [Felucca-Engines](https://github.com/hugelton/Felucca-Engines) (Git-Submodul, MIT) |
| `firmware/klassik/app.c` | die App: Bildschirm, Bedienung, Einstellungen, Audio-Ausgabe, Mixer, LFO, Arp, Looper |
| `firmware/klassik/dsp/engines.c` | der Stimmen-Host für die Engines (MIT, nach `engines/tests/fe_host.c`) |
| `firmware/klassik/dsp/presets.c` | eigene Presets für VA, PD und ORGAN |
| `firmware/klassik/dsp/eng_fm6.c` | FM6: die acht Parameter und die Presets |
| `firmware/klassik/dsp/fm6/` | msfa, nach C portiert (Apache-2.0, Lizenztext in `LICENSE`) |
| `firmware/klassik/tools/gen_fm6_tables.py` | rechnet msfas Tabellen beim Build (Apache-2.0) |
| `firmware/klassik/dsp/eng_drums.c` | DRUMS: die Kits, die Tastenbelegung, Toms, Clap, Rimshot und Cowbell |
| `firmware/klassik/dsp/drums/` | die Drum-Modelle von Plaits, nach C portiert (MIT) |
| `firmware/klassik/dsp/eng_acid.c` | ACID: die acht Parameter und die Presets |
| `firmware/klassik/dsp/acid/` | Open303, nach C portiert (MIT) |
| `firmware/klassik/tools/gen_acid_tables.py` | rechnet die Wellenform-Tabellen und Filter-Koeffizienten von Open303 beim Build (MIT) |
| `firmware/klassik/dsp/fx.c` | die Effekte: Ping-Pong-Delay, Vorverzögerung des Halls |
| `firmware/klassik/dsp/hall/` | der Hall von Rings, nach C portiert (MIT) |
| `firmware/klassik/fm1.toml` | Build-Einstellungen |
| `firmware/klassik/tests/*.txt` | Tests für den Host-Simulator (mit Screenshots und WAV) |
| `firmware/klassik/docs/` | das Handbuch (`MANUAL.md`, `GLOSSARY.md`), seine Szenen (`scenes/`, laufen als Tests) und seine Seite (`manual/`) |
| `firmware/klassik/tools/gen_manual.py` | baut das Handbuch als Seite nach `firmware/klassik/build/manual/` |
| `firmware/klassik/tools/serve_emu.py` | zeigt Browser-Emulator und Handbuch auf localhost:8000 (ohne Cache) |
| `firmware/klassik/tools/device_check.py` | Geräte-Build mit den Prüfungen von fm1-base (Größe, RAM, Pool), ohne Paket |
| `docs/` | Konzept, Recherche mit Quellen (`RESEARCH.md`), Entscheidungen (`DECISIONS.md`), Mockups (`design/`), Testprotokolle (`tests/`) |
| `tools/setup.sh` | holt die Submodule in den getesteten Versionen |

## Erste Schritte (Mac)

Voraussetzungen: Git, ein C-Compiler (`xcode-select --install`), [Homebrew](https://brew.sh), Python 3.

1. FriBiDi installieren. Der Build rendert die Schriften mit Pillow (`base/tools/gen_font.py`); Pillow nutzt dafür
   libraqm, und libraqm lädt FriBiDi zur Laufzeit:

       brew install fribidi

2. Eine Python-Umgebung im Repository anlegen (`.venv/` steht in `.gitignore`). Pillow für den Build; `mido` und
   `python-rtmidi` (die Versionen aus `base/pyproject.toml`) nur zum Aufspielen aufs Gerät:

       python3 -m venv .venv
       .venv/bin/pip install Pillow mido==1.3.3 python-rtmidi==1.5.8

3. Prüfen, ob Pillow FriBiDi findet. Erwartet: `True` und eine Versionsnummer, z. B. `True 1.0.17`:

       .venv/bin/python -c "from PIL import features; print(features.check('raqm'), features.version('fribidi'))"

   Steht dort `False`, findet macOS die Bibliotheken von Homebrew nicht von selbst. Dann vor dem Build (oder
   dauerhaft in `~/.zshrc`):

       export DYLD_FALLBACK_LIBRARY_PATH="$(brew --prefix)/lib"

4. Submodule holen, den Host-Simulator bauen, alle Tests laufen lassen (jede Zeile „ok“):

       sh tools/setup.sh
       .venv/bin/python base/tools/build.py firmware/klassik --host
       for t in firmware/klassik/tests/*.txt; do firmware/klassik/build/host/klassik_host "$t" firmware/klassik/build/host || break; done

Die Screenshots (u. a. `boot.png`, `edit-va-1.png`, `fm6.png`, `fm6-edit-1.png`, `drums.png`, `drums-edit-1.png`,
`acid.png`, `acid-edit-1.png`) und die WAVs (`va.wav`; `edit-cut.wav`, ein Filter-Sweep beim Drehen; `fm6-*.wav`,
je FM6-Preset ein Akkord; `drums-606.wav` … `drums-909.wav`, je Kit ein Takt; `acid-line.wav`, eine Basslinie mit
Slides und Accents) liegen danach in `firmware/klassik/build/host/`.

Im Browser (braucht Emscripten, z. B. `brew install emscripten`), danach unter localhost:8000:

    .venv/bin/python base/tools/build.py firmware/klassik --web      # firmware/klassik/build/emu/
    python3 firmware/klassik/tools/serve_emu.py

Das Handbuch als Seite (nach dem Host-Build), danach unter localhost:8000/manual/:

    .venv/bin/python firmware/klassik/tools/gen_manual.py

## Auf den FM-1

### Bauen

Das Paket braucht Docker Desktop, die JieLi-Toolchain und drei Dateien aus JieLis AC79-SDK (siehe
`base/README.md`; die SDK-Dateien holt `base/tools/setup_toolchain.sh --only ac79-sdk`):

    JIELI_TOOLCHAIN=~/.jieli/toolchain .venv/bin/python firmware/klassik/tools/device_check.py   # nur prüfen
    JIELI_TOOLCHAIN=~/.jieli/toolchain .venv/bin/python base/tools/build.py firmware/klassik     # firmware/klassik/build/klassik.fwsc

### Das neuere FM-1

Seit Herbst 2026 gibt es FM-1 mit M-VAVE-Logo unter dem Display und einem anderen Flash (UC25HQ80 statt Puya
P25Q80). KLASSIK läuft darauf erst mit fm1-base ab `290bd39` (20.12.2026): Ein älterer Stand kann dort nicht
speichern und nimmt kein Update über USB an. `tools/setup.sh` holt diesen Stand. Quellen und Einzelheiten:
`docs/RESEARCH.md`, „Neuere FM-1“.

### Aufspielen

Vorher den ganzen Flash sichern, z. B. mit M-Flasher; ein Wechsel der Firmware kann Gespeichertes kosten. Beim
Aufspielen nur ein Programm am FM-1: FM-1 Big Screen und andere MIDI-Programme vorher schließen. Bleibt ein Update
stehen, wartet das FM-1 im Update-Modus (`--info` zeigt `update loader (update not finished)`), und derselbe Befehl
setzt fort (am Gerät erlebt, 21.12.2026, `docs/RESEARCH.md`).

- **Aus einer laufenden Firmware mit Felucca-Update-Weg** (KLASSIK selbst; am 21.12.2026 auch aus OberVave 4.0):

      .venv/bin/python base/tools/fm1_install.py --info
      .venv/bin/python base/tools/fm1_install.py firmware/klassik/build/klassik.fwsc

  Erwartet am Ende: `done: the FM-1 runs FM-1_7700`. Ein Update von KLASSIK behält die Einstellungen.
- **Über das Rettungsmenü des m-bootloader** (falls er auf dem Gerät ist): PLAY beim Einschalten → MIDI MODE, dann
  dasselbe mit `--classic` vor dem Paket.

Andere Firmware lässt sich aus dem laufenden KLASSIK über [The Firmware Hub](https://thefirmwarehub.com) installieren
(am Gerät bestätigt, 21.12.2026). Auf ein neueres FM-1 nie eine Firmware, die der Hub mit `chip: old` kennzeichnet.

Die Faustregel der Community, vor jedem Wechsel zwischen Custom-Firmwares erst auf M-VAVEs V15 zurückzugehen
(altstrument.org, atlas-fm-1), ist auf die Werkzeuge für V15 ausgelegt. Auf einem FM-1 mit m-bootloader ging der
direkte Wechsel KLASSIK → OberVave → KLASSIK (ein Gerät, 21.12.2026); V15 würde den m-bootloader und damit sein
Rettungsmenü wieder entfernen. Ob der direkte Wechsel immer geht, ist nicht geprüft. Einzelheiten und Quellen: `docs/RESEARCH.md`, „Sicherheit beim Flashen“.

### Am Computer: FM-1 Big Screen

[FM-1 Big Screen](https://github.com/pfkellogg/fm1-big-screen) (kostenlos, Mac, Windows, Linux, Android) zeigt das
Display des FM-1 groß, mit Klaviatur, Tastern und Reglern zum Klicken. KLASSIK schickt sein Bild über USB
(`mirror = true` in `fm1.toml`); Bluetooth hat KLASSIK nicht. Am Gerät geprüft (21.12.2026): Bild, Tasten, Taster,
Regler und Lichter gehen; eine Verzögerung der Tasten war nicht zu hören (nicht gemessen). Andere Firmwares zeigen
ihr Bild dort nur, wenn sie es selbst schicken.

## Lizenz

Eigene Dateien: MPL-2.0 (`LICENSE`), Details zu allen Teilen in [LICENSING.md](LICENSING.md).
