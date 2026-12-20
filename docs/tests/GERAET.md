# Gerät – Testprotokoll (FM-1, neueres Modell)

Stand: KLASSIK `FM-1_7700` (fm1-base `290bd39`, Paket `klassik.fwsc` mit SHA-256 `a7e0b45b…`), am 20.12. über den
MIDI-Modus des m-bootloader aufgespielt; in Teil G kommt das Paket mit der Reparatur des Dauertons (`f9c8d3d2…`). Die erwarteten Ergebnisse stammen aus dem Handbuch
(`firmware/klassik/docs/MANUAL.md`), dem Code (`firmware/klassik/app.c`, `dsp/engines.c`) und fm1-base. Es geht um das,
was nur das Gerät zeigt: Tasten und Regler, Klang aus Lautsprecher und Kopfhörer, Rechenlast, MIDI, Strom und den
Update-Weg. Funktionen, die im Browser-Emulator schon getestet sind, kommen nur kurz vor.

Schon bestätigt (20.12.): die Farben, der Ton, SAVE über einen Neustart.

| Getestet am | Gehört über (Kopfhörer / Lautsprecher / Line) | Dauer |
| --- | --- | --- |
| | | |

## So markierst du

- `[x]` wie erwartet
- `[!]` Abweichung, darunter eine Zeile `  - Notiz: …` (was du gemacht hast, was passiert ist)
- `[-]` nicht getestet

Wenn du fertig bist: Datei speichern und mir „Protokoll fertig“ schreiben. Fotos vom Display gern als
`docs/tests/GERAET-<Punkt>.jpg` daneben legen.

**Werkseinstellungen:** KLASSIK hat auf dem Gerät keinen Reset; du startest mit dem, was du gespeichert hast. Loops
sind nur im RAM: nach dem Ausschalten leer.

**Wenn etwas hängt:** ausschalten und wieder an. Startet KLASSIK nicht mehr: PLAY beim Einschalten → Rettungsmenü
des m-bootloader (wie beim Aufspielen); zurück zu SLOOP: REC beim Einschalten → M-Flasher → RESTORE FULL FLASH.

## A Display, Taster, Regler

- [ ] A1 Das Display ist ruhig: kein Rauschen, keine Streifen, kein Flackern, auch wenn du PRESET schnell drehst
  (das Bild wird dann oft neu geschickt).
  - (Rauscht es: Es gibt eine langsamere Einstellung des Display-Takts, `lcd_slow_newer`.)
- [ ] A2 Die kleinste Schrift ist gut lesbar: Fußzeile (`K1 ENGINE`, `PRESET`, `OCTAVE`, `MASTER`) und die grauen
  Untertitel der Kacheln (`ANALOG`, `DRUM KITS`, …).
- [ ] A3 Jeder Taster tut, was auf ihm steht (im Rack, Part 1 VA; OCT− schließt jede Seite wieder):

  | Taster | Erwartet | ok |
  | --- | --- | --- |
  | SEL | nächster Part (`2 DRUMS`); zurück zu Part 1 mit SEL bis `1 VA` | · |
  | EDIT | Edit-Seite von VA | · |
  | ENV | Hüllkurve von VA (ENV-Seite) | · |
  | LFO | LFO-Seite von Part 1 | · |
  | ARP | ARP-Seite von Part 1 | · |
  | GLO | Mixer, Tab MIX; noch einmal GLO: SEND, noch einmal: LIST | · |
  | FX | Effekte, DELAY; noch einmal FX: HALL | · |
  | SEQ | Looper, Tab LOOP; noch einmal SEQ: STEP | · |
  | OCT+ / OCT− | im Rack: Oktave `OCT +1` / zurück `OCT +0` | · |
  | SAVE | `SAVED` in der Kopfzeile | · |
  | PLAY | ohne Loop: `EMPTY REC FIRST` | · |
  | REC | Vorzähler mit Klick (ein Takt), dann Aufnahme; REC noch einmal beendet sie | · |

- [ ] A4 Die Drehregler: je Raste genau ein Schritt (keiner doppelt, keiner ausgelassen), nach rechts mehr:
  SELECT (Part 1 → 2 → 3; nach links zurück), PRESET (Sound `02/15`, `03/15` …), K1 (Engine VA → DRUMS → ACID …;
  danach wieder auf VA stellen), auf der Edit-Seite K2–K4 (Werte in der Fußzeile).
- [ ] A5 MASTER: ganz links leise (Fußzeile `MASTER 0%`), ganz rechts `100%`, dazwischen gleichmäßig.
- [ ] A6 LEDs: SAVE leuchtet nach einer Änderung (z. B. PRESET gedreht) und geht nach SAVE aus; der Taster der offenen
  Seite (FX, GLO, SEQ, ARP, LFO, EDIT) leuchtet.
- [ ] A7 Falls Taster oder Regler vertauscht sind: OCT− und OCT+ beim Einschalten halten → HARDWARE CALIBRATION fragt
  jeden Taster und Regler einzeln ab (fm1-base, `base/device/panel.c`).

Notizen:

## B Tasten

- [ ] B1 Part 1 VA, `OCT +0`: alle 27 Tasten von links nach rechts, je ein Halbton höher (F3 … G5); keine stumm,
  keine bleibt hängen.
- [ ] B2 Anschlag: leicht angeschlagen leiser, fest angeschlagen lauter.
- [ ] B3 Ein Druck = ein Ton: Part 2 DRUMS, Taste C (die BD) einzeln antippen: je ein Schlag, nie zwei.
- [ ] B4 DRUMS, eine Oktave: C BD, C# RS, D SD, D# CP, E CB, F LT, F# CH, G MT, G# (je Kit), A HT, A# OH, B CY.
- [ ] B5 ACID (Part 3): ENV halten und Tasten spielen: `ACC` in der Kopfzeile, die Noten lauter und schärfer.

Notizen:

## C Klang

- [ ] C1 SEL durch Part 1–6, je ein paar Tasten: alle sechs klingen (VA, DRUMS, ACID, FM6, PD, ORGAN).
- [ ] C2 GLO dreimal (Tab LIST): mit PRESET durch die Sounds; jeder spielt kurz ein C (DRUMS: BD, SD, Hi-Hat).
  K1 eine Raste nach links (`ALL`): alle 71 Presets (dazu USER-Sounds, falls gespeichert) durchgehen; auf ALL wechselt
  dabei die Engine des Parts mit. Kein Knacken beim Wechseln. Zum Schluss zurück auf VA `SAW LEAD`, OCT− schließt.
- [ ] C3 Stille: MASTER ganz auf, keine Taste: kein Rauschen, Brummen oder Pfeifen (mit und ohne USB-Kabel).
- [ ] C4 MASTER ganz auf, ein VA-Akkord: laut, aber sauber (der Limiter fängt Spitzen ab).
  - Bekannt: ACID in hohen Lagen mit viel Resonanz und Accent kann bei vollem MASTER übersteuern.
- [ ] C5 Kopfhörer einstecken: der Lautsprecher verstummt (macht die Hardware), der Kopfhörer spielt; ausstecken:
  wieder der Lautsprecher.
- [ ] C6 (nach Teil G, mit dem reparierten Paket) Looper: REC (Vorzähler mit Klick), REC, PLAY stoppt. Danach ist
  Stille, auch bei vollem MASTER: kein Pfeifton mehr (vor der Reparatur blieb nach dem ersten Klick ein Sinus von
  1,5 kHz stehen).

Notizen:

## D Rechenlast (Schwerpunkt)

KLASSIK begrenzt, wie viele Stimmen zusammen klingen dürfen: höchstens 240 Zehntel einer FM6-Stimme
(`KL_BUDGET`, eine Schätzung). Eine Stimme kostet: VA 8, PD 5, ORGAN 11, FM6 10, DRUMS 14, ACID 74 (`COST` in
`dsp/engines.c`). Wird es mehr, endet die älteste Stimme früh (so gewollt). Schafft das Gerät die Rechnung nicht,
**knackt** es oder setzt aus (ein Fehler). Gesucht: Was kommt zuerst, und ab wann?

- [ ] D1 Part 4 FM6 (E.PIANO): sechs Tasten zugleich halten (6 × 10 = 60): sauber?
- [ ] D2 Part 6 ORGAN: sechs Tasten halten (6 × 11 = 66): sauber?
- [ ] D3 Part 3 ACID: schnell Noten spielen, mit ENV (Accent): sauber? (eine Stimme kostet 74)
- [ ] D4 Schleife Part für Part aufbauen. Nach jedem Schritt hinhören, ob es knackt:
  1. Part 1 VA: REC, einen Takt Vorzähler abwarten, zwei Takte Akkorde (drei bis vier Tasten), REC: die Schleife
     läuft weiter.
  2. SEL zu Part 2 DRUMS: REC, BD/SD/Hi-Hat (C, D, F#) dazu spielen, REC.
  3. SEL zu Part 3 ACID: REC, eine Basslinie, REC.
  4. SEL zu Part 4 FM6: REC, Akkorde mit vier Tasten, REC.
  5. SEL zu Part 5 PD: REC, Akkorde, REC.
  6. SEL zu Part 6 ORGAN: REC, Akkorde, REC.

  Rechnung bei Akkorden mit vier Tasten: VA 4 × 8 = 32, DRUMS drei Instrumente 3 × 14 = 42, ACID 74, FM6 4 × 10 = 40,
  PD 4 × 5 = 20, ORGAN 4 × 11 = 44; zusammen 252, also über 240: ab Schritt 6 können Noten früher enden (gewollt).

  | nach Schritt | knackt? | enden Noten früh? |
  | --- | --- | --- |
  | 1 VA | · | · |
  | 2 DRUMS | · | · |
  | 3 ACID | · | · |
  | 4 FM6 | · | · |
  | 5 PD | · | · |
  | 6 ORGAN | · | · |

- [ ] D5 Effekte dazu: GLO, GLO (Tab SEND); für jeden Part (SEL) K1 DELAY und K2 HALL auf etwa 50. Mit beiden
  Effekten: knackt es jetzt?
- [ ] D6 Arp dazu: SEL zu Part 5 PD, ARP: K1 MODE `UP`, K2 RATE ganz rechts (`1/32`), ARP noch einmal (`LATCH ON`),
  einen Akkord anschlagen und loslassen: der Arp läuft weiter. Knackt es?
- [ ] D7 Unter dieser Last: PRESET drehen, Seiten wechseln (GLO, FX, SEQ, OCT−). Reagiert das Display flüssig?
- [ ] D8 PLAY stoppt die Schleife; der Arp mit LATCH läuft weiter, bis du auf seiner Seite (Part 5, ARP) K1 MODE auf
  `OFF` stellst. Ausschalten leert die Schleife.

Notizen (wann knackt es zuerst, wie klingt es: kurzes Knacken, Aussetzer, verzerrt):

## E MIDI über USB (Mac)

Das FM-1 per USB am Mac, KLASSIK läuft. Im Terminal, im Repo (`cd ~/Projects/fm1-klassik`):

- [ ] E1 Der Port ist da:
  ```
  .venv/bin/python -c "import mido; print(mido.get_input_names(), mido.get_output_names())"
  ```
  Erwartet: `['FM-1'] ['FM-1']` (so meldet sich KLASSIK am Mac, gesehen am 20.12.).
- [ ] E2 MIDI-In: Kanal 1–6 spielen Part 1–6, egal welcher gewählt ist. Dieser Befehl spielt C4 nacheinander auf
  Kanal 1 … 6:
  ```
  .venv/bin/python - <<'EOF'
  import mido, time
  name = [p for p in mido.get_output_names() if p.startswith("FM-1")][0]
  out = mido.open_output(name)
  for ch in range(6):
      out.send(mido.Message("note_on", channel=ch, note=60, velocity=100))
      time.sleep(0.6)
      out.send(mido.Message("note_off", channel=ch, note=60))
      time.sleep(0.3)
  EOF
  ```
  Erwartet: VA, BD (DRUMS), ACID, FM6, PD, ORGAN nacheinander.
- [ ] E3 MIDI-Out: Dieser Befehl zeigt, was das FM-1 sendet (beenden mit Ctrl+C):
  ```
  .venv/bin/python - <<'EOF'
  import mido
  name = [p for p in mido.get_input_names() if p.startswith("FM-1")][0]
  for msg in mido.open_input(name):
      print(msg)
  EOF
  ```
  Auf Part 1 Tasten spielen: `note_on channel=0 …` (mido zählt ab 0: `channel=0` = Kanal 1), die `velocity` je nach
  Anschlag; SEL zu Part 2: `channel=1`.
- [ ] E4 (nur mit einem Gerät am TRS-MIDI-In) Ein externes Keyboard spielt KLASSIK wie oben (Kanal 1–6 = Part 1–6).

Notizen:

## F Speichern und Strom

- [ ] F1 Eigener Sound: Part 1, EDIT, K1 drehen (der Name bekommt `*`), SAVE: `SAVED USER`. Aus und an: Mit PRESET
  nach den 15 Presets kommt `USER` mit deiner Änderung.
- [ ] F2 Dreimal hintereinander aus- und einschalten: KLASSIK startet jedes Mal, die Einstellungen sind da.
- [ ] F3 USB-Kabel ab: KLASSIK läuft auf Akku weiter, das Akku-Symbol oben rechts zeigt einen plausiblen Stand.

Notizen:

## G Update-Weg aus KLASSIK

Der zweite Teil der Korrektur für dein Modell: KLASSIK muss ein Update über USB annehmen (mit dem alten fm1-base ging
das auf dem UC25HQ80 nicht). Wir spielen das Paket mit der Reparatur des Dauertons auf (20.12.), diesmal ohne
Rettungsmenü. KLASSIK läuft, USB am Mac.

- [ ] G1 Das Paket ist das geprüfte:
  ```
  shasum -a 256 firmware/klassik/build/klassik.fwsc
  ```
  Erwartet: beginnt mit `f9c8d3d2`. Sonst nicht weitermachen und mir schreiben.
- [ ] G2 KLASSIK meldet sich:
  ```
  .venv/bin/python base/tools/fm1_install.py --info
  ```
  Erwartet: `FM-1_7700  [running]  port: FM-1` (ohne Flash-Angabe: fm1-base lässt sie absichtlich weg,
  `base/device/unity.c`).
- [ ] G3 Aufspielen aus dem laufenden KLASSIK (ohne `--classic`):
  ```
  .venv/bin/python base/tools/fm1_install.py firmware/klassik/build/klassik.fwsc
  ```
  `y` und Enter. Erwartet: `starting the update on FM-1_7700`, `switching to update mode`, `the loader writes only the
  sectors that changed (fast install)`, `restarting`, `done: the FM-1 runs FM-1_7700`. Kabel nicht ziehen.
- [ ] G4 Danach sind deine Einstellungen und der USER-Sound aus F1 noch da (sie liegen über dem Bereich, den ein
  Update schreibt). Dann C6 prüfen.
  - Geht G3 schief: PLAY beim Einschalten → MIDI MODE → Aufspielen wie am 20.12. (`--classic`).

Notizen:

## H Auf dem Gerät gesehen

- [ ] H1 Was fällt dir auf dem echten Display anders auf als im Emulator (Größe, Farben, Glyphen, Lesbarkeit)?
- [ ] H2 Wie fühlt sich die Bedienung an (Tasten, Regler, Wege zwischen den Seiten)?

Notizen:

## Auswertung (Claude)

(folgt nach „Protokoll fertig“)
