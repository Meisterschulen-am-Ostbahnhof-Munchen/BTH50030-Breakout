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
| J2 | Versorgung: 1 GND, 2 VS+, 3 VS+, 4 GND | Würth WR-RAST 637101110104, Kodierung 0A |
| J3 | Last: 1 GND, 2 OUT, 3 OUT, 4 GND | Würth WR-RAST 637101110204, Kodierung 0B |
| J1 | 1 GND, 2 DEN, 3 IN, 4 IS, 5 GND | Stiftleiste 2,54 mm |

WR-RAST ist mit 16 A je Kontakt angegeben. Über 16 A immer beide Kontakte eines Netzes anschließen: Bei 22,5 A trägt dann jeder rund 11,3 A, gleichmäßige Aufteilung vorausgesetzt. Bezugstemperatur und Belastung aller vier Kontakte im Würth-Datenblatt prüfen.

Die Belegung ist symmetrisch, ein um 180° gedrehter Stecker bleibt also richtig gepolt. Ob sich 0A und 0B wirklich nicht ineinander stecken lassen, vor dem Einsatz am Muster prüfen. Einzelne 6,3-mm-Steckhülsen passen notfalls auch, dann entfällt aber der Schutz durch die Kodierung.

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
- Würth WR-RAST (rev26d): ebenfalls nicht im Repo, Symbole und Footprints sind eingebettet. KiCad-Paket von der [Produktseite](https://www.we-online.com/de/components/products/WTB_WR-RAST_MALE) laden und den Inhalt nach `libs/wuerth-rast/` entpacken. Die 3D-Modelle findet KiCad dann über die Projektvariable `WE_3DMODEL_DIR`.
- Rest: KiCad-Standardbibliothek
