Jede Rechnung ist eine eigene YAML-Datei. Sie nennt, was nur diese Rechnung betrifft:
Nummer, Datum, Kunde, Leistungszeitraum und Positionen. Was auf jeder Rechnung gleich
ist, Firma, Anschrift, Bankverbindung und Zahlungsziel, steht in den Stammdaten (siehe
[Einrichten](Einrichten)). Gerechnet wird in Kotlin, die Vorlage setzt nur; geprüft wird
das fertig gerechnete Ergebnis, und alle Befunde kommen auf einmal (ADR-0004).

Code: [`Invoice`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/Invoice.kt) und
[`YamlLoader`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/YamlLoader.kt) in
[`core/model/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model),
die Prüfungen in
[`core/rules/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules).

## Ein erstes Beispiel

[`rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung.yaml):
Beratungsstunden und eine Pauschale.

```yaml
nummer: R26-042
datum: 2026-08-14
leistungszeitraum:
  von: 2026-07-01
  bis: 2026-07-31
kunde:
  name: Beispiel Software GmbH
  anschrift:
    strasse: Industriestraße 1
    plz: "90402"
    ort: Nürnberg
  referenz: BST-2026-0815
positionen:
  - bezeichnung: IT-Beratungsleistungen
    beschreibung: Rahmenvertrag vom 01.02.2026
    menge: 86.5
    einheit: Std.
    einzelpreis: 95.00
  - bezeichnung: Fahrtkostenpauschale
    hinweis: Juli 2026
    menge: 1
    einheit: pauschal
    einzelpreis: 120.00
```

```
rechnungsgenerator erzeuge rechnung.yaml
```

<p align="center"><img src="images/rechnung.png" alt="Die gesetzte Rechnung R26-042 im Design helsinki" width="560"></p>

Ein voller Kalendermonat steht als „Juli 2026“ auf dem Blatt (§31 Abs. 4 UStDV), jeder
andere Zeitraum mit beiden Daten, ein einzelner Tag als ein Datum.

## Das PDF erzeugen

```
rechnungsgenerator erzeuge [OPTIONEN] <rechnung.yaml>

  -s, --stammdaten=<pfad>    Stammdaten des Rechnungsstellers
                             (ohne Angabe aus der Wurzel über der Rechnung)
  -o, --ausgabe=<pfad>       Zieldatei
                             (ohne Angabe neben der Rechnung, mit .pdf)
  --ueberschreiben           Eine vorhandene Zieldatei ersetzen
  --arbeitsdateien-behalten  Das .tex und die LaTeX-Hilfsdateien nicht löschen
  --oeffnen                  Die fertige Rechnung im PDF-Viewer des Systems öffnen
  --zugferd                  Eine E-Rechnung erzeugen
  --externe-pdfa-pruefung    Das installierte Programm verapdf prüfen lassen
```

```
rechnungsgenerator erzeuge Rechnungen/2026/R26-042.yaml
```

```
Rechnungen/2026/R26-042.pdf
PDF/A-1b: gültig
```

- **Das Ziel.** Ohne `-o` entsteht das PDF neben der Rechnungsdatei und heißt wie sie,
  mit `.pdf` statt ihrer Endung, egal aus welchem Verzeichnis man aufruft (ADR-0018).
  Ein Pfad hinter `-o` gilt wie jeder getippte Pfad ab dem Arbeitsverzeichnis. Die
  Rechnungsdatei selbst ist nie das Ziel.
- **Der Überschreibschutz.** Eine vorhandene Zieldatei bleibt ohne `--ueberschreiben`
  unangetastet, denn sie kann die Rechnung sein, die schon beim Kunden liegt. Der
  Schalter ist fürs Nachbessern eines Entwurfs. Ein PDF, das die PDF/A-Prüfung nicht
  besteht, kommt in keinem Fall ans Ziel.
- **Öffnen.** `--oeffnen` öffnet die gültige Rechnung mit dem Programm, das das System
  für PDFs eingerichtet hat, `open` auf macOS, `xdg-open` auf Linux. Klappt das nicht,
  steht ein Hinweis da, und der Exitcode bleibt 0.
- **Die Arbeitsdateien.** Gesetzt wird in einem eigenen Verzeichnis, das danach
  verschwindet. Mit `--arbeitsdateien-behalten` bleibt es samt `.tex` liegen, und die
  Ausgabe nennt es.

Die Stammdaten findet `erzeuge` über der Rechnungsdatei, siehe
[Einrichten](Einrichten#wie-die-stammdaten-gefunden-werden); `--zugferd` steht unter
[E-Rechnung](E-Rechnung). Was der Exitcode sagt und wie Meldungen aussehen, steht unter
[Meldungen](Meldungen). `rechnungsgenerator --version` nennt die Fassung.

## Der Kopf

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `nummer` | ja | die Rechnungsnummer, siehe [unten](#die-rechnungsnummer) |
| `datum` | ja | das Rechnungsdatum |
| `art` | nein | `rechnung` (Vorgabe), `teilrechnung`, `abschlagsrechnung`, `schlussrechnung` oder `stornorechnung`, siehe [Rechnungsarten](Rechnungsarten) |
| `leistungszeitraum` | ja | `von` und `bis`; auf der Abschlagsrechnung der voraussichtliche |
| `sprache` | nein | `de-DE` (Vorgabe), `en-GB` oder `en-US`, siehe [Sprachen und Währungen](Sprachen-und-Währungen) |
| `waehrung` | nein | `EUR` (Vorgabe) oder eine andere Währung, ebenda |
| `umrechnung` | nein | Kurs und Monat, wenn eine Fremdwährung Umsatzsteuer trägt, ebenda |
| `design` | nein | nur, wenn es von den Stammdaten abweicht, siehe [Designs](Designs#ein-anderes-design-für-einen-kunden) |
| `auftragsnummer` | nein | die eigene Nummer aus Angebot oder Auftragsbestätigung (BT-14) |
| `einleitung` | nein | ein Satz über den Positionen, etwa der Anlass |
| `zahlungsziel-tage` | nein | nur, wenn es von den Stammdaten abweicht; 0 heißt sofort fällig |
| `skonto` | nein | Stufen aus Satz und Frist, siehe [unten](#zahlungsziel-und-skonto) |
| `bemerkung` | nein | ersetzt den Schlusssatz |
| `vereinnahmt-am` | nein | nur auf der Abschlagsrechnung |
| `abschlaege` | — | nur auf der Schlussrechnung |
| `storniert` | — | nur auf der Stornorechnung, dort Pflicht |

Eine `einleitung` über mehrere Zeilen schreibt man als `>-`, nicht als `|`: Der
Zeilenumbruch, den `|` ans Ende setzt, bricht den Lauf ab (`EINLEITUNG_MIT_LEERRAUM`).

```yaml
einleitung: >-
  Für Projekt Süd berechnen wir den am 31.08.2026 abgenommenen
  Meilenstein 1:
```

## Der Kunde

```yaml
kunde:
  name: Beispiel Software GmbH
  ansprechpartner: Herrn Max Beispiel
  kundennummer: "K-017"
  anschrift:
    strasse: Industriestraße 1
    plz: "90402"
    ort: Nürnberg
    land: DE
  referenz: BST-2026-0815
```

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `name` | ja | Name des Kunden |
| `ansprechpartner` | nein | steht wörtlich unter dem Namen (BT-56); eine Anrede schreibt man mit |
| `anschrift` | ja | `strasse`, `plz`, `ort` und `land` |
| `kundennummer` | nein | die Nummer des Kunden beim Rechnungssteller (BT-46) |
| `referenz` | nein | eine Angabe des Kunden, etwa Bestellnummer oder Leitweg-ID (BT-10) |
| `umsatzsteuer-id` | nein | Pflicht bei Reverse Charge und innergemeinschaftlicher Lieferung, siehe [Steuern](Steuern) |
| `ust-id-geprueft` | nein | die dokumentierte Bestätigungsabfrage, ebenda |

`land` ist ein ISO-Code, ohne Angabe `DE`. Er bestimmt auch, wie Postleitzahl und Ort
auf dem Blatt stehen: so, wie die Post des Empfängerlandes sie erwartet, in
Großbritannien etwa unter dem Ort. In der Datei stehen beide immer getrennt. Die
Postleitzahl ist Text, damit eine führende Null bleibt; fehlen darf sie nur im Ausland,
für ein Land ohne Postleitzahlen (`POSTLEITZAHL_FEHLT`).

## Positionen

Jede Position hat drei Textfelder, und sie unterscheiden sich danach, worüber sie
sprechen. Auf dem Blatt stehen `beschreibung` und `hinweis` klein unter der
Bezeichnung.

| Schlüssel | EN 16931 | beantwortet |
|---|---|---|
| `bezeichnung` | BT-153 | Wie heißt die Leistung? Pflicht |
| `beschreibung` | BT-154 | Was umfasst sie? |
| `hinweis` | BT-127 | Was ist zur Abrechnung anzumerken? |

§14 Abs. 4 Nr. 5 UStG verlangt Art und Umfang der Leistung: Die Art gehört in die
`bezeichnung`, der Umfang in die `beschreibung`. Ein Projektkürzel allein sagt einem
Prüfer nicht, was geleistet wurde.

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `menge` | ja | auch mit Nachkommastellen, etwa `86.5` |
| `einheit` | nein | `Std.` (Vorgabe), `Tage`, `Wochen`, `Monate`, `Stück`, `pauschal`, `km` |
| `einzelpreis` | ja | netto, beliebig viele Nachkommastellen (BT-146); nie negativ |
| `rabatt` | nein | ein Satz über 0 bis 100 % |
| `rabatt-betrag` | nein | ein Betrag über 0 bis zur Basis aus Menge × Einzelpreis |
| `ust-satz` | nein | Vorgabe 19 |
| `steuerkategorie` | nein | Vorgabe `S`, siehe [Steuern](Steuern) |
| `steuerbefreiungsgrund` | nein | bei `E` und `O` Pflicht, ebenda |
| `positions-leistungszeitraum` | nein | `von` und `bis`, wenn die Position einen anderen Zeitraum hat als die Rechnung |

Die Liste der Einheiten ist geschlossen, weil die E-Rechnung für jede einen Code aus
UN/ECE Rec. 20 verlangt. In der Datei steht eine Schreibweise je Einheit, auch bei der
Menge 1: Das Blatt setzt dann von selbst die Einzahl, „1 Tag“.

Ein Rabatt mindert den Betrag der Position, nicht den Einzelpreis (ADR-0044). Er steht
als Satz oder als Betrag da, nie als beides (`RABATT_DOPPELT`). Aus
[`teilrechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/teilrechnung.yaml):

```yaml
  - bezeichnung: Einführungsworkshop
    menge: 1
    einheit: Stück
    einzelpreis: 800.00
    rabatt: 30
  - bezeichnung: Schulungsunterlagen
    menge: 40
    einheit: Stück
    einzelpreis: 12.50
    rabatt-betrag: 100.00
```

## Zahlungsziel und Skonto

Das Zahlungsziel kommt aus den Stammdaten; `zahlungsziel-tage` in der Rechnungsdatei
gilt nur für diese Rechnung. Das Blatt nennt, bis wann zu zahlen ist.

Skonto ist eine Vereinbarung mit dem Kunden und hat deshalb keine Vorgabe in den
Stammdaten. Es steht als Liste von Stufen da, jede mit Satz und Frist in Tagen ab
Rechnungsdatum. Aus
[`skonto.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/skonto.yaml):

```yaml
skonto:
  - satz: 1.5
    tage: 10
  - satz: 2
    tage: 7
```

Auf dem Blatt steht die Bedingung, kein Skontobetrag. Der Generator lehnt ab, wenn

- Skonto auf einer Abschlags-, Schluss- oder Stornorechnung steht
  (`SKONTO_AUF_DIESER_ART_NICHT_MOEGLICH`) oder auf einem Dokument, das nichts fordert
  (`SKONTO_OHNE_ZAHLUNGSAUFFORDERUNG`),
- ein Satz nicht über 0 und unter 100 % liegt oder mehr als zwei Nachkommastellen hat
  (`SKONTOSATZ_UNGUELTIG`),
- eine Frist negativ ist oder nicht vor dem Zahlungsziel endet
  (`SKONTOFRIST_NEGATIV`, `SKONTOFRIST_NICHT_VOR_ZAHLUNGSZIEL`),
- zwei Stufen dieselbe Frist haben (`SKONTOFRIST_DOPPELT`),
- eine Stufe wertlos ist, weil eine kürzere Frist schon mehr gibt (`SKONTOSTUFE_WERTLOS`).

## Die Rechnungsnummer

Sie darf nicht leer sein und keinen Leerraum am Rand tragen
(`RECHNUNGSNUMMER_MIT_LEERRAUM`): Schlussrechnung und Storno verweisen später auf sie,
Zeichen für Zeichen. Aus ihr entsteht auch der Name der Arbeitsdateien beim Satz;
dafür muss mindestens ein Buchstabe, eine Ziffer, ein Punkt, Unter- oder Bindestrich
übrig bleiben (`RECHNUNGSNUMMER_OHNE_DATEINAMEN`).

Welche Nummern darüber hinaus gültig sind, weiß nur der Rechnungssteller; UStAE 14.5
Abs. 10 erlaubt Ziffern und Buchstaben und verlangt keine lückenlose Folge. Die
Stammdaten dürfen deshalb ein Muster tragen, das die ganze Nummer überdeckt
(ADR-0045):

```yaml
rechnungsnummer-muster: 'R\d{2}-\d{3}'
```

Mehrere Nummernkreise stehen als Alternative darin: `(R|G)\d{2}-\d{3}`. Passt eine
Nummer nicht, bricht der Lauf ab (`RECHNUNGSNUMMER_PASST_NICHT`). Ob eine Nummer schon
vergeben ist, prüft der Generator nicht: Er liest beim Erzeugen eine einzige Datei. Die
nächste freie Nummer nennt der Skill, siehe [Mit Claude Code](Mit-Claude-Code#die-rechnungsnummer).

## Schreibweisen

- **Datum** nach ISO 8601: `2026-08-14`. `14.08.2026` bricht mit einer Meldung ab, die
  die erwartete Form nennt.
- **Beträge** wie `netto`, `ust` und `rabatt-betrag` haben höchstens zwei
  Nachkommastellen; eine dritte ist ein Tippfehler und wird abgewiesen, nicht
  gerundet. Der **Einzelpreis** darf mehr tragen.
- **Prozentsätze** haben höchstens sieben Nachkommastellen.
- **Texte** stehen in YAML ohne Anführungszeichen, solange sie nicht wie eine Zahl
  aussehen oder mit einem Sonderzeichen beginnen; eine Postleitzahl oder Kundennummer
  mit führender Null gehört in Anführungszeichen.
- **Leer** ist nicht dasselbe wie weggelassen: Ein leerer oder nur aus Leerraum
  bestehender Wert bricht ab, in jedem Feld, mit Pfad und Zeile. Ein optionales Feld,
  das nichts sagen soll, lässt man weg.
- **Steuerzeichen** wie ein Wagenrücklauf oder ein vertikaler Tabulator (`\x0B`)
  brechen ab; Tabulator und Zeilenumbruch bleiben erlaubt.
- **Unbekannte Schlüssel** brechen ab, und die Meldung nennt die bekannten: Ein
  Tippfehler wie `nummmer` soll nicht still übergangen werden.

Lesefehler nennen Datei, Zeile und Spalte. Alles, was erst beim Rechnen auffällt, steht
mit seiner Kennung auf [Meldungen](Meldungen).

## Was abbricht, was nur ein Hinweis ist

Eine widersprüchliche Rechnung entsteht nicht als PDF. Der Generator lehnt ab, wenn

- keine Position da ist (`KEINE_POSITION`),
- ein Zeitraum endet, bevor er beginnt (`ZEITRAUM_VERDREHT`),
- die Leistung nach dem Rechnungsdatum endet, außer auf der Abschlagsrechnung
  (`ZEITRAUM_NACH_RECHNUNGSDATUM`),
- ein Einzelpreis, das Zahlungsziel oder der Gesamtbetrag negativ ist
  (`EINZELPREIS_NEGATIV`, `ZAHLUNGSZIEL_NEGATIV`, `GESAMTBETRAG_NEGATIV`).

Zulässig, aber auffällig sind eine Menge 0 (`MENGE_NULL`), ein Gesamtbetrag von 0
(`GESAMTBETRAG_NULL`) und eine Rechnung, die mehr als sechs Monate nach dem Ende der
Leistung kommt (`RECHNUNG_SPAET`, §14 Abs. 2 UStG). Dafür steht nach dem Ergebnis ein
Hinweis; das PDF entsteht trotzdem.
