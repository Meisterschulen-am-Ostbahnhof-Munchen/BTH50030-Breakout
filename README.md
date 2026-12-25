# BTH50030-Breakout

Breakout-Board für den Infineon BTH50030-1LUA (Power PROFET+ 24/48V, Smart High-Side-Schalter).

![Board](docs/board.png)

**Status: Entwurf, noch nicht gefertigt oder getestet.**

- Versorgung 12...54 V, Nennstrom des ICs 22,5 A (Datenblatt: TA = 85 °C, JEDEC-2s2p-Platine). Für dieses Board ist der Strom noch thermisch zu prüfen.
- 76 x 64 mm, 6 Lagen, Außenlagen 70 µm, Innenlagen 35 µm
- **Via-in-Pad an U1: Vias gefüllt und gedeckelt bestellen**
- [Schaltplan als PDF](docs/Schaltplan.pdf)

## Anschlüsse

| Ref | Netz | Teil |
|---|---|---|
| A1, A2 | VS+ | Würth 7471287, 6,35-mm-Flachstecker |
| A3, A4 | GND Versorgung | Würth 7471287 |
| A5, A6 | OUT | Würth 7471287 |
| A7, A8 | GND Last | Würth 7471287 |
| J1 | 1 GND, 2 DEN, 3 IN, 4 IS, 5 GND | Stiftleiste 2,54 mm |

Der 7471287 ist mit **max. 15 A bei 20 °C** angegeben. Über 15 A immer beide Stecker eines Netzes benutzen: Bei 22,5 A trägt dann jeder rund 11,3 A, gleichmäßige Aufteilung vorausgesetzt. Bei höherer Umgebungstemperatur ist weniger zulässig. Leitungsquerschnitt und Steckhülsen passend wählen.

## Hinweise

- **IS:** Über R3 (2 kOhm) entstehen bei 22,5 A typ. etwa 1,3 V. Im Fehlerfall liefert IS bis 5,2 mA, also rechnerisch bis etwa 10 V. R4 (4,7 kOhm) begrenzt den Strom, der ADC-Eingang braucht trotzdem eine Klemmung.
- **JP1:** Geschlossen zieht R7 (47 kOhm) OUT nach VS, zur Leerlauferkennung im Aus-Zustand. Das erhöht den Ruhestrom, D3 kann schwach leuchten.
- **D1:** Eine 54-V-TVS klemmt bei vollem Stoßstrom über 70 V (Grenzwert von VS). Sie dämpft Transienten, garantiert den Grenzwert aber nicht. Bei reinem 24-V-Betrieb eine 33-V-Type bestücken.
- **Kein Verpolschutz.** Versorgung extern absichern.
- Induktive Lasten: Energiegrenzen EAS/EAR im Datenblatt beachten.

## Bekannte ERC/DRC-Meldungen

Die Hersteller-Libs sind unverändert. Daraus folgen erklärbare Meldungen:

- ERC, 3x "Output und Output verbunden": Das Infineon-Symbol definiert OUT1...OUT4 als Output, sie gehören laut Datenblatt parallel.
- DRC, 5x an U1: Das Kupferpolygon des Infineon-Footprints verbindet die Pads 5...8 (alle OUT). KiCad wertet es als netzlos.

## Bibliotheken

- Infineon: aus Lizenzgründen nicht im Repo. Symbol und Footprint sind in Schaltplan und Board eingebettet. Für die Bibliothek das KiCad-Paket auf der [Produktseite](https://www.infineon.com/part/BTH50030-1LUA) laden und ablegen als
  - `libs/infineon/BTH50015-1LUA.kicad_sym` (heißt im Original so, gleiche Pinbelegung)
  - `libs/infineon/Infineon_BTH500xx.pretty/IFX-PG-HSOF-8-5-6-V.kicad_mod`
- `libs/wuerth`: Würth Elektronik WA-MTAB rev26b, CC BY-SA 4.0, siehe `Disclaimer_READ_ME.txt`
- Rest: KiCad-Standardbibliothek

Alternative zu den Flachsteckern: Würth WR-RAST (16 A je Kontakt, kodiertes Gehäuse).
