# Power-PROFET-Breakout: zwei Leistungsklassen

Breakout-Boards für Infineon Power PROFET+ 24/48V (Smart High-Side-Schalter). Beide haben dieselbe Schaltung, denselben Formfaktor und dieselbe Logik-Stiftleiste. Unterschiedlich sind Strom und Anschlusstechnik.

**Status: Entwurf, noch nicht gefertigt oder getestet.**

| | [BTH50060-RAST](BTH50060-RAST) | [BTH50030-M5](BTH50030-M5) |
|---|---|---|
| | ![RAST](BTH50060-RAST/docs/board.png) | ![M5](BTH50030-M5/docs/board.png) |
| IC | BTH50060-1LUA | BTH50030-1LUA |
| RDS(on) typ. bei 25 °C | 6 mOhm | 3 mOhm |
| Nennstrom des ICs (min.) | 15,9 A | 22,5 A |
| Kurzschluss-Abschaltschwelle (min.) | 40 A | 55 A |
| Sense-Verhältnis (typ., Übersicht im Datenblatt) | 31000 | 34000 |
| Spannung an IS bei Nennstrom (typ.) | etwa 1,0 V | etwa 1,3 V |
| Verlustleistung I²R bei Nennstrom, 25 °C | etwa 1,5 W | etwa 1,5 W |
| Anschluss | Würth WR-RAST 2-polig, 16 A | Würth REDCUBE 74651195, M5, 85 A bei 20 °C |
| Schaltplan | [PDF](BTH50060-RAST/docs/Schaltplan.pdf) | [PDF](BTH50030-M5/docs/Schaltplan.pdf) |

Der Nennstrom der ICs gilt laut Datenblatt bei TA = 85 °C auf einer JEDEC-2s2p-Platine. Für diese Boards ist er noch thermisch zu prüfen.

Gemeinsam: 12...54 V, 76 x 64 mm, 6 Lagen, 1,6 mm dick, Außenlagen 70 µm, Innenlagen 35 µm. **Via-in-Pad an U1: Vias gefüllt und gedeckelt bestellen.**

## Anschlüsse

J1 (beide): 1 GND, 2 DEN, 3 IN, 4 IS, 5 GND

**BTH50060-RAST**

| Ref | Belegung | Teil |
|---|---|---|
| J2 Versorgung | 1 VS+, 2 GND | 637101110102, Kodierung 0A |
| J3 Last | 1 OUT, 2 GND | 637101110202, Kodierung 0B |

- **Der Stecker begrenzt den Strom.** Je Netz gibt es nur einen Kontakt mit 16 A, der IC-Nennstrom von 15,9 A nutzt ihn praktisch voll aus. Für Dauerbetrieb Reserve einplanen und die Erwärmung messen. Bezugstemperatur und Derating stehen im Würth-Datenblatt.
- Ob sich 0A und 0B wirklich nicht ineinander stecken lassen, vor dem Einsatz am Muster prüfen.
- Einzelne 6,3-mm-Steckhülsen passen notfalls auch. Dann schützt keine Kodierung vor Verpolung.

**BTH50030-M5**

| Ref | Netz |
|---|---|
| MP1 | VS+ |
| MP2 | GND Versorgung |
| MP3 | OUT |
| MP4 | GND Last |

- Anzugsdrehmoment 2,2 Nm. Beim Anziehen den Kabelschuh gegenhalten.
- Die Bolzen sind blank: Abdecken oder isolieren, Kabelschuhe gegen Verdrehen sichern.
- Der zulässige Strom hängt laut Würth auch von Platine, Kabelschuh und Leitungsquerschnitt ab.
- Laut Datenblatt Reflow löten, Wellenlöten ist nicht zulässig. Empfohlene Lotpastendicke: 150 µm.

## Hinweise

- **Kein Verpolschutz.** Versorgung extern absichern.
- **IS:** Im Fehlerfall liefert IS bis 5,2 mA, an R3 (2 kOhm) also rechnerisch bis etwa 10 V. R4 (4,7 kOhm) begrenzt den Strom, der ADC-Eingang braucht trotzdem eine Klemmung.
- **JP1:** Geschlossen zieht R7 (47 kOhm) OUT nach VS, zur Leerlauferkennung im Aus-Zustand. Das erhöht den Ruhestrom, D3 kann schwach leuchten.
- **D1:** Eine 54-V-TVS klemmt bei vollem Stoßstrom über 70 V (Grenzwert von VS). Sie dämpft Transienten, garantiert den Grenzwert aber nicht. Bei reinem 24-V-Betrieb eine 33-V-Type bestücken.
- Induktive Lasten: Energiegrenzen EAS/EAR im jeweiligen Datenblatt beachten.

## Bekannte ERC/DRC-Meldungen

Die Hersteller-Libs sind unverändert. Daraus folgen je Board erklärbare Meldungen:

- ERC, 3x "Output und Output verbunden": Das Infineon-Symbol definiert OUT1...OUT4 als Output, sie gehören laut Datenblatt parallel.
- DRC, 5x an U1: Das Kupferpolygon des Infineon-Footprints verbindet die Pads 5...8 (alle OUT). KiCad wertet es als netzlos.

## Bibliotheken

Symbole und Footprints sind in Schaltplan und Board eingebettet, beide Projekte lassen sich also auch ohne die Bibliotheken öffnen.

- `libs/wuerth-thrsh`: Würth WP-THRSH rev26b, CC BY-SA 4.0, siehe `Disclaimer_READ_ME.txt`
- Nicht im Repo, weil keine Lizenz zur Weitergabe beiliegt:
  - Infineon, KiCad-Paket von der [Produktseite](https://www.infineon.com/part/BTH50030-1LUA):
    - `libs/infineon/BTH50015-1LUA.kicad_sym` (heißt im Original so; gleiche Pinbelegung bei BTH50030 und BTH50060)
    - `libs/infineon/Infineon_BTH500xx.pretty/IFX-PG-HSOF-8-5-6-V.kicad_mod`
  - Würth WR-RAST rev26d von der [Produktseite](https://www.we-online.com/de/components/products/WTB_WR-RAST_MALE), Inhalt nach `libs/wuerth-rast/` entpacken
- Rest: KiCad-Standardbibliothek
