Eine Rechnung steht ganz in einer Sprache und ganz in einer Währung. Beides wählt die
Rechnungsdatei, ohne Angabe gilt Deutsch und Euro. Jede Rechnungsart, jede
Steuerkategorie und Skonto gehen in jeder Sprache.

Code: [`Language`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/values/Language.kt),
[`Currency`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/values/Currency.kt),
[`CurrencyRules`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules/CurrencyRules.kt)
und die Sprachdateien der Designs in
[`designs/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/resources/designs), je Design und Sprache eine wie `designs/prag/en-gb.tex`.
Die Entscheidungen stehen in ADR-0025 (Sprache), ADR-0026 (Währung) und ADR-0027
(Umrechnung).

## Sprachen

`sprache` nimmt einen Tag nach BCP 47, immer mit Variante:

| Wert | Sprache | Datum lang | Zahl |
|---|---|---|---|
| `de-DE` (Vorgabe) | Deutsch | 14. August 2026 | 1.234,50 € |
| `en-GB` | britisches Englisch | 14 August 2026 | £1,234.50 |
| `en-US` | amerikanisches Englisch | August 14, 2026 | $1,234.50 |

Die Sprache wählt alles, was der Empfänger liest: die Beschriftungen, die
Einheiten in Einzahl und Mehrzahl, die Pflichtsätze, die vorgegebenen
Befreiungsgründe, die Schreibweise von Datum und Zahl. Ein kurzes Datum, etwa im
Zeitraum einer Position, steht im Englischen als `2026-07-20`, denn `01/07/2026` läsen
Briten und Amerikaner verschieden.

Deutsch bleibt alles, was sich an den Rechnungssteller richtet: die Schlüssel und Werte
der YAML (`einheit: Std.` auch auf einer englischen Rechnung), die Meldungen und die
Befunde. Was der Rechnungssteller selbst schreibt, `bezeichnung`, `beschreibung`,
`einleitung` oder `steuerbefreiungsgrund`, schreibt er in der Sprache der Rechnung.
Den Schlusssatz nehmen die Stammdaten je Sprache, siehe
[Einrichten](Einrichten#freiwillige-felder).

[`englische-rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/englische-rechnung.yaml),
in Pfund an einen Kunden in London:

```yaml
sprache: en-GB
waehrung: GBP
nummer: R26-051
datum: 2026-08-14
leistungszeitraum:
  von: 2026-07-01
  bis: 2026-07-31
kunde:
  name: Example Ltd
  ansprechpartner: Accounts Payable
  kundennummer: "0017"
  referenz: PO-4711
  anschrift:
    strasse: 1 Example Street
    plz: EC1A 1BB
    ort: London
    land: GB
einleitung: For the consulting services in July 2026 we invoice as follows.
positionen:
  - bezeichnung: IT consulting
    beschreibung: Framework agreement of 1 February 2026
    menge: 86.5
    einheit: Std.
    einzelpreis: 95.00
    ust-satz: 0
    steuerkategorie: O
    steuerbefreiungsgrund: Not taxable in Germany, place of supply abroad
  # … sechs Positionen mehr, mit Rabatt, Bruchteil und Gutschrift
```

<p align="center"><img src="images/englische-rechnung.png" alt="Rechnung R26-051 auf Englisch in Pfund, mit Rabatt und negativer Position" width="560"></p>

Die Anschrift setzt der Generator so, wie die Post des Empfängerlandes sie erwartet,
nicht nach der Sprache: in Großbritannien den Ort über der Postleitzahl, in den USA
`San Francisco, CA 94105` mit dem Bundesstaat in `ort`. Ein Beispiel auf
amerikanischem Englisch mit Skonto:
[`amerikanische-rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/amerikanische-rechnung.yaml).

## Währungen

`waehrung` nimmt einen Code nach ISO 4217:

| Code | Deutsch | Englisch |
|---|---|---|
| `EUR` (Vorgabe) | `1.000,00 €` | `€1,000.00` |
| `USD` | `1.000,00 $` | `$1,000.00` |
| `GBP` | `1.000,00 £` | `£1,000.00` |
| `CHF`, `PLN`, `CZK`, `RON`, `SEK`, `NOK` | `1.000,00 CHF` | `CHF 1,000.00` |

Für Euro, Dollar und Pfund steht das Zeichen da, das der Empfänger kennt. Für die
übrigen steht der Code, wie es im internationalen Geschäftsverkehr üblich ist; er ist
auch dort eindeutig, wo sich zwei Währungen ein Zeichen teilen wie Schwedische und
Norwegische Krone das „kr“. Jeder Betrag der Rechnung steht in ihrer Währung, eine
Währung je Position gibt es nicht.

Eine Rechnung in Fremdwährung braucht nichts weiter, solange keine Position in der
Kategorie `S` steht (siehe [Steuern](Steuern)):
[`dollar-auf-deutsch.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/dollar-auf-deutsch.yaml).

## Umsatzsteuer in Fremdwährung

Weist eine Rechnung in Fremdwährung Umsatzsteuer aus, muss diese auch in Euro dastehen.
Den Kurs nennt die Rechnungsdatei; das Programm schlägt ihn nicht nach, sonst ergäbe
dieselbe Datei nicht mehr dasselbe PDF:

```yaml
waehrung: USD
umrechnung:
  kurs: 1.1685      # 1 € = 1,1685 $
  monat: 2026-07
```

`kurs` ist die Zahl der Einheiten der Fremdwährung je Euro, so wie BMF und EZB ihn
veröffentlichen, mit beliebig vielen Nachkommastellen. `monat` ist der Monat des
Kurses; er rechnet nichts, macht den Kurs aber nachprüfbar. Maßgeblich ist nach §16
Abs. 6 UStG der Monat der Leistung, wer nach vereinnahmten Entgelten versteuert, nimmt
den Monat der Vereinnahmung. Das prüft der Generator nicht, denn er kennt die
Versteuerung des Rechnungsstellers nicht. Unter den Summen steht dann
aus
[`umsatzsteuer-in-dollar.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/umsatzsteuer-in-dollar.yaml):

```
Nettobetrag                     9.000,00 $
zzgl. 19 % USt.                 1.710,00 $
Gesamtbetrag                   10.710,00 $

Umgerechnet in Euro beträgt die Umsatzsteuer 1.463,41 € (1 € = 1,1685 $,
Monatsdurchschnittskurs des BMF für Juli 2026).
```

Gerechnet wird die Summe der Umsatzsteuer geteilt durch den Kurs, mit genau einer
Rundung auf Cent. Die [E-Rechnung](E-Rechnung) trägt den Betrag in Euro als eigene
Steuersumme (BT-6, BT-111).

| Kennung | Fall |
|---|---|
| `WAEHRUNG_MIT_UMSATZSTEUER` | Kategorie `S` in Fremdwährung ohne `umrechnung` |
| `WAEHRUNG_MIT_UMSATZSTEUER_AUF_DIESER_ART_NICHT_MOEGLICH` | Kategorie `S` in Fremdwährung auf einer Abschlags- oder Schlussrechnung; dort steht der maßgebliche Kurs nicht fest |
| `UMRECHNUNG_BEI_EURO` | `umrechnung` auf einer Rechnung in Euro |
| `UMRECHNUNG_OHNE_UMSATZSTEUER` | `umrechnung`, obwohl keine Position Umsatzsteuer trägt |

Bei Abschlägen gilt dieselbe Währung für alle: `rechnungsgenerator abschlaege` bricht
ab, wenn die Abschlagsrechnungen in verschiedenen Währungen stehen
(`ABSCHLAGSRECHNUNGEN_VERSCHIEDENE_WAEHRUNGEN`), siehe
[Rechnungsarten](Rechnungsarten#schlussrechnung).
