Jede Position hat einen Steuersatz und eine Steuerkategorie. Ohne Angabe gilt 19 % im
Regelsatz. Der Satz allein genügt nicht, denn 0 % kann Nullsatz, Befreiung oder Reverse
Charge heißen; die Kategorie sagt, warum keine Umsatzsteuer anfällt, und mit ihr
entscheidet der Generator, was auf dem Blatt stehen muss.

Code: [`TaxCategory`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/TaxCategory.kt),
[`VatIdCheck`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/VatIdCheck.kt),
die Prüfungen in
[`TaxCategoryRules`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules/TaxCategoryRules.kt)
und
[`VatIdCheckRules`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules/VatIdCheckRules.kt).

> Die Prüfungen bilden Steuerrecht ab, Stand August 2026. Sie ersetzen keine Beratung:
> Welche Kategorie für eine Leistung gilt, klärt der Steuerberater.

## Die Steuerkategorien

`steuerkategorie` nimmt den Code nach UNCL 5305 (BT-151):

| Code | Bedeutung | Satz | Befreiungsgrund | USt-IdNr. des Kunden | Bestätigungsabfrage |
|---|---|---|---|---|---|
| `S` | Regelsatz (Vorgabe) | über 0 %, auch 7 % | keiner | – | – |
| `Z` | Nullsatz | 0 % | keiner | – | – |
| `E` | steuerbefreit | 0 % | Pflicht | – | – |
| `AE` | Steuerschuldnerschaft des Leistungsempfängers (Reverse Charge) | 0 % | vorgegeben | Pflicht | bei einem Kunden in einem anderen EU-Staat |
| `K` | innergemeinschaftliche Lieferung | 0 % | vorgegeben | Pflicht | immer |
| `G` | Ausfuhrlieferung | 0 % | vorgegeben | – | – |
| `O` | nicht steuerbar | 0 % | Pflicht | – | – |

„Vorgegeben“ heißt: Ohne `steuerbefreiungsgrund` setzt der Generator den Wortlaut, den
das Gesetz verlangt, bei `AE` etwa „Steuerschuldnerschaft des Leistungsempfängers
(Reverse Charge)“ nach §14a UStG. Ein eigener Grund ersetzt ihn.

## Mehrere Steuersätze

[`gemischte-steuersaetze.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/gemischte-steuersaetze.yaml)
mischt 19 %, 7 %, eine steuerfreie Position und einen Nullsatz:

```yaml
positionen:
  - bezeichnung: IT-Beratungsleistungen
    menge: 10
    einheit: Std.
    einzelpreis: 95.00
  # …
  - bezeichnung: Fachbuch Kotlin kompakt
    menge: 2
    einheit: Stück
    einzelpreis: 39.90
    ust-satz: 7
  # …
  - bezeichnung: Schulung
    menge: 1
    einheit: pauschal
    einzelpreis: 500.00
    ust-satz: 0
    steuerkategorie: E
    steuerbefreiungsgrund: Steuerfrei nach §4 Nr. 21 UStG
  - bezeichnung: Photovoltaikmodul
    menge: 1
    einheit: Stück
    einzelpreis: 5000.00
    ust-satz: 0
    steuerkategorie: Z
```

<p align="center"><img src="images/gemischte-steuersaetze.png" alt="Rechnung R26-043 mit Steuerzeilen zu 19 %, 7 % und 0 % und dem Satz zur steuerfreien Schulung" width="560"></p>

Die Steuer wird je Satz und Kategorie auf die Summe der Positionen gerechnet, nicht je
Position. Der Nullsatz `Z` ist eine Besteuerung mit 0 % und steht deshalb als
Steuerzeile im Summenblock. Eine Befreiung steht dagegen als Satz unter den Summen, mit
dem Betrag, auf den sie sich bezieht, und ihrem Grund. Je Kategorie trägt die
Aufschlüsselung nur einen Grund; zwei verschiedene brechen ab
(`BEFREIUNGSGRUENDE_UNEINHEITLICH`).

## Reverse Charge

Eine Leistung an ein Unternehmen in einem anderen EU-Staat:
[`reverse-charge.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/reverse-charge.yaml).

```yaml
kunde:
  name: Beispiel Software GmbH
  anschrift:
    strasse: Ringstraße 1
    plz: "1010"
    ort: Wien
    land: AT
  umsatzsteuer-id: ATU12345678
  ust-id-geprueft:
    am: 2026-08-01
    verfahren: qualifiziert
    nachweis: BZSt-Protokoll 2026-08-01-4711
positionen:
  - bezeichnung: IT-Beratungsleistungen
    menge: 40
    einheit: Std.
    einzelpreis: 95.00
    ust-satz: 0
    steuerkategorie: AE
  # … ein Workshop, ebenfalls AE
```

Unter den Summen steht dann „Auf 5.000,00 € entfällt keine Umsatzsteuer:
Steuerschuldnerschaft des Leistungsempfängers (Reverse Charge).“, und die USt-IdNr. des
Kunden steht unter seiner Anschrift.

Die innergemeinschaftliche Lieferung `K` sieht genauso aus, nur mit Waren:
[`innergemeinschaftliche-lieferung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/innergemeinschaftliche-lieferung.yaml).
Die Ausfuhr `G` in ein Land außerhalb der EU braucht keine USt-IdNr., die belegt der
Zoll:
[`ausfuhr.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/ausfuhr.yaml).

Nicht jede Rechnung ins Ausland ist steuerfrei. Eine Leistung an eine Privatperson in
Österreich kostet 19 % deutsche Umsatzsteuer und unterscheidet sich von einer
Inlandsrechnung nur durch `land`:
[`auslandsrechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/auslandsrechnung.yaml).

## Die Bestätigungsabfrage

Wer ohne Umsatzsteuer an ein Unternehmen in der EU leistet, muss die USt-IdNr. des
Kunden beim BZSt oder über VIES bestätigen lassen und das belegen können. Den Nachweis
trägt die Rechnungsdatei unter `kunde`:

```yaml
  ust-id-geprueft:
    am: 2026-08-01
    verfahren: qualifiziert
    nachweis: BZSt-Protokoll 2026-08-01-4711
```

| Schlüssel | Pflicht | Bedeutung |
|---|---|---|
| `am` | ja | der Tag der Abfrage, spätestens das Rechnungsdatum |
| `verfahren` | ja | `einfach` (gültig oder ungültig) oder `qualifiziert` (gleicht auch Name und Anschrift ab) |
| `nachweis` | nein | das Aktenzeichen des Protokolls |

Die Abfrage selbst macht das Programm nicht. Sie setzt eine Registrierung beim BZSt
voraus und muss ein Protokoll liefern, das man aufbewahrt.

Verlangt wird der Nachweis bei `K` immer (§6a UStG) und bei `AE`, wenn der Kunde in
einem anderen EU-Staat sitzt: Seit 2024 ist er dort keine Voraussetzung mehr, aber ohne
ihn gibt es keinen Vertrauensschutz. Fehlt er, bricht die Rechnung ab
(`BESTAETIGUNGSABFRAGE_FEHLT`), ebenso bei einer Abfrage nach dem Rechnungsdatum
(`BESTAETIGUNGSABFRAGE_NACH_RECHNUNGSDATUM`). Einen Hinweis gibt es, wenn

- die Abfrage nur einfach war (`ABFRAGE_EINFACH`): Nur die qualifizierte verschafft
  Vertrauensschutz,
- kein Nachweis vermerkt ist (`ABFRAGE_OHNE_NACHWEIS`),
- sie bei einer Rechnung, die eine Leistung abrechnet, zwölf Monate oder älter ist
  (`ABFRAGE_ALT`),
- der Kunde bei `AE` außerhalb der EU sitzt (`KEIN_VIES_MOEGLICH`): Dort gibt es keine
  Abfrage, die Akte braucht einen anderen Nachweis, etwa eine
  Unternehmerbescheinigung,
- die hinterlegte Liste der EU-Mitgliedstaaten zwölf Monate oder älter ist
  (`EU_LISTE_ALT`); das prüft der Generator nur bei Kunden im Ausland.

## Was abbricht

| Kennung | Fall |
|---|---|
| `SATZ_MUSS_NULL_SEIN` | eine Kategorie außer `S` mit einem Satz über 0 % |
| `REGELSATZ_MIT_NULL` | `S` mit 0 %; gemeint ist vermutlich `Z`, `E` oder `AE` |
| `STEUERSATZ_NEGATIV` | ein negativer Satz; einen negativen Betrag ergibt eine negative Menge |
| `BEFREIUNGSGRUND_UNZULAESSIG` | ein `steuerbefreiungsgrund` bei `S` oder `Z` |
| `BEFREIUNGSGRUND_FEHLT` | `E` oder `O` ohne `steuerbefreiungsgrund` |
| `KUNDEN_UST_ID_FEHLT` | `AE` oder `K` ohne `kunde: umsatzsteuer-id` |
| `BEFREIUNGSGRUENDE_UNEINHEITLICH` | zwei Gründe in derselben Kategorie |

Eine Rechnung in fremder Währung mit Umsatzsteuer hat eigene Regeln, siehe
[Sprachen und Währungen](Sprachen-und-Währungen).
