`art` sagt, worüber ein Dokument abrechnet. Ohne Angabe ist es die gewöhnliche
Rechnung. Der Unterschied ist keine Formsache: Wer einen Abschlag wie eine gewöhnliche
Rechnung abrechnet und später noch einmal die Gesamtleistung, weist die Umsatzsteuer
zweimal aus und schuldet sie nach §14c Abs. 1 UStG auch zweimal.

Code: [`InvoiceType`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/InvoiceType.kt) in
[`core/model/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model),
die Regeln je Art in
[`core/rules/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules)
(`InvoiceKindRules`, `PrepaymentRules`, `FinalInvoiceRules`, `CancellationRules`), das
Kommando `abschlaege` in
[`prepayments/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/prepayments).
Warum es so gebaut ist: ADR-0001 bis ADR-0003, ADR-0006, ADR-0008 und ADR-0009.

| `art` | rechnet ab | Code der E-Rechnung | Beispiel |
|---|---|---|---|
| `rechnung` | eine erbrachte Leistung (Vorgabe) | 380 | [`rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung.yaml) |
| `teilrechnung` | eine abgeschlossene, gesondert abgenommene Teilleistung | 326 | [`teilrechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/teilrechnung.yaml) |
| `abschlagsrechnung` | einen Teil des Entgelts, bevor geleistet wurde | 386 | [`abschlagsrechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/abschlagsrechnung.yaml) |
| `schlussrechnung` | die Gesamtleistung, abzüglich der vereinnahmten Abschläge | 380 | [`schlussrechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/schlussrechnung.yaml) |
| `stornorechnung` | nichts: sie hebt eine ausgestellte Rechnung auf | 384 | [`stornorechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/stornorechnung.yaml) |

## Rechnung und Teilrechnung

Beide rechnen eine erbrachte Leistung ab und sehen gleich aus; die Teilrechnung heißt
auf dem Blatt so und trägt in der E-Rechnung ihren eigenen Code. Eine Teilrechnung
setzt eine *Teilleistung* voraus: einen wirtschaftlich abgrenzbaren, gesondert
abgenommenen Teil. Ein Meilenstein oder ein Arbeitspaket allein ist das noch nicht.

Das Rechnungsdatum darf nicht vor dem Ende der Leistung liegen
(`ZEITRAUM_NACH_RECHNUNGSDATUM`). Skonto gibt es nur auf diesen beiden Arten.

## Abschlagsrechnung

Eine Abschlagsrechnung fordert Geld für eine Leistung, die noch aussteht. Ihr
Leistungszeitraum ist deshalb der *voraussichtliche*, und er darf nach dem
Rechnungsdatum enden. Ganze Monate genügen (UStAE 14.8); umfasst er sie, steht er als
„Juni bis Oktober 2026“ auf dem Blatt. Das PDF trägt den Pflichtsatz, dass die Leistung
noch aussteht und eine Schlussrechnung folgt.

```yaml
nummer: R26-009
art: abschlagsrechnung
datum: 2026-06-15
leistungszeitraum:
  von: 2026-06-01
  bis: 2026-10-31
vereinnahmt-am: 2026-06-10
positionen:
  - bezeichnung: Abschlag auf Projekt Nord
    beschreibung: 1. von 3 Abschlägen (30 % des Auftragswerts)
    menge: 1
    einheit: pauschal
    einzelpreis: 4000.00
```

Prozentsätze kennt das Format nicht: „30 % von 40.000 €“ rechnet man einmal aus und
schreibt den Betrag hin, woher er stammt, gehört in die `beschreibung`.

`vereinnahmt-am` steht nur, wenn der **ganze** Abschlag schon eingegangen ist, und nur
auf der Abschlagsrechnung (`VEREINNAHMUNG_FALSCHE_ART`): Nur bei ihr entsteht die
Steuer mit dem Geldeingang statt mit der Leistung. Kam das Geld spätestens am
Rechnungsdatum, nennt die Rechnung den Tag und fordert nichts mehr, ohne Zahlungsziel
und Bankverbindung. Ein späteres Datum lehnt der Generator ab
(`VEREINNAHMUNG_NACH_RECHNUNGSDATUM`); steht der Tag noch nicht fest, bleibt das Feld
weg. Eine Abschlagsrechnung über 0,00 bricht
ab (`ABSCHLAGSRECHNUNG_OHNE_BETRAG`).

<p align="center"><img src="images/abschlagsrechnung.png" alt="Die Abschlagsrechnung R26-009, vereinnahmt, ohne Zahlungsziel" width="560"></p>

## Schlussrechnung

Die Schlussrechnung rechnet die ganze Leistung ab und setzt darunter die vereinnahmten
Abschläge ab, jeden mit Netto und Steuer je Steuersatz (ADR-0002). Was übrig bleibt, ist
der Restbetrag.

Die Abschläge stehen ausgeschrieben in der Datei: Der Generator schlägt nichts im
Verzeichnis nach, damit dieselbe Datei in einem Jahr dasselbe PDF ergibt (ADR-0001).

```yaml
art: schlussrechnung
positionen:
  - bezeichnung: Projekt Nord, Gesamtleistung
    menge: 1
    einheit: pauschal
    einzelpreis: 20000.00
abschlaege:
  - rechnungsnummer: R26-009
    rechnungsdatum: 2026-06-15
    vereinnahmt-am: 2026-06-10
    steueranteile:
      - steuerkategorie: S
        ust-satz: 19
        netto: 4000.00
        ust: 760.00
```

`steueranteile` ist eine Liste, denn ein Abschlag darf mehrere Steuersätze tragen.
`ust` ist eine Prüfsumme: Sie muss zu `netto` × `ust-satz` passen.

<p align="center"><img src="images/schlussrechnung.png" alt="Die Schlussrechnung R26-014 mit zwei abgesetzten Abschlägen und dem Restbetrag" width="560"></p>

Ist der Restbetrag null, steht dort ein Satz statt einer Zahl, und Zahlungsziel und
Bankverbindung entfallen; die IBAN in der Fußzeile bleibt
([`schlussrechnung-ausgeglichen.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/schlussrechnung-ausgeglichen.yaml)).

### Den Block vorbereiten lassen

Abtippen muss man den Block nicht. `rechnungsgenerator abschlaege` rechnet die
übergebenen Abschlagsrechnungen und gibt den `abschlaege`-Block auf stdout aus
(ADR-0003). An eine Schlussrechnung, die noch keinen hat, lässt er sich direkt anhängen:

```
rechnungsgenerator abschlaege R26-009.yaml R26-011.yaml >> R26-014.yaml
```

- Wo `vereinnahmt-am` in keiner Datei steht, bleibt das Feld leer und trägt einen
  Hinweis: Dort gehört das Datum der Vereinnahmung hin.
- Bei einem Fehler steht nichts auf stdout; ein halber Block landet nie in der
  Schlussrechnung.
- Die Abschlagsrechnungen müssen denselben Kunden, dieselbe Währung und dieselbe Wurzel
  haben, und keine darf doppelt übergeben werden
  (`ABSCHLAGSRECHNUNGEN_VERSCHIEDENE_KUNDEN`, `ABSCHLAGSRECHNUNGEN_VERSCHIEDENE_WAEHRUNGEN`,
  `ABSCHLAGSRECHNUNG_DOPPELT`); jede muss eine Abschlagsrechnung sein
  (`KEINE_ABSCHLAGSRECHNUNG`).

Welche Abschlagsrechnungen eines Vorgangs noch offen sind, weiß der Generator nicht, er
sieht immer nur die Dateien, die man ihm gibt. Das Ablageverzeichnis liest das Skript
`offene-abschlaege.py` des Skills, siehe [Mit Claude Code](Mit-Claude-Code).

### Was abbricht

Abgeschriebene Zahlen übernimmt der Generator nicht stillschweigend. Jede Meldung nennt
den betroffenen Abschlag. Er lehnt ab, wenn

- `abschlaege` auf einer anderen Art steht oder eine Schlussrechnung keine trägt
  (`ABSCHLAEGE_FALSCHE_ART`, `ABSCHLAEGE_FEHLEN`),
- `vereinnahmt-am` fehlt oder nach dem Rechnungsdatum liegt
  (`ABSCHLAG_OHNE_VEREINNAHMUNG`, `ABSCHLAG_NACH_RECHNUNGSDATUM`),
- ein Abschlag später datiert ist als die Schlussrechnung (`ABSCHLAG_SPAETER_DATIERT`),
- `steueranteile` leer sind oder `ust` nicht zu `netto` × `ust-satz` passt
  (`ABSCHLAG_OHNE_STEUERANTEILE`, `ABSCHLAG_PRUEFSUMME`),
- eine Kombination aus Steuerkategorie und Satz in der Rechnung gar nicht vorkommt
  (`ABSCHLAG_KOMBINATION_FEHLT`),
- dieselbe Rechnungsnummer zweimal abgesetzt wird (`ABSCHLAG_DOPPELT`),
- mehr abgesetzt würde, als die Rechnung ausmacht (`RESTBETRAG_NEGATIV`).

Nicht abgebildet sind ein Abschlag, auf den nur ein Teil des Geldes kam, und eine
Überzahlung: Den Block gibt es nur für den vollen Betrag, und ein negativer Restbetrag
bricht ab, statt eine Erstattung auszuweisen.

## Storno

Eine falsche Rechnung wird nicht überschrieben, sondern aufgehoben: mit einer eigenen
Nummer aus derselben Reihe, dem Bezug auf die Ursprungsrechnung und denselben
Positionen mit **negativer Menge** (ADR-0006).

```yaml
art: stornorechnung
nummer: R26-043
datum: 2026-08-21
storniert:
  rechnungsnummer: R26-042
  rechnungsdatum: 2026-08-14
leistungszeitraum:
  von: 2026-07-01
  bis: 2026-07-31
positionen:
  - bezeichnung: IT-Beratungsleistungen
    beschreibung: Rahmenvertrag vom 01.02.2026
    menge: -86.5
    einheit: Std.
    einzelpreis: 95.00
```

Die Positionen, `sprache`, `waehrung` und `umrechnung` übernimmt man unverändert aus der
Ursprungsrechnung und setzt nur vor jede Menge ein Minus. Der Einzelpreis bleibt
positiv: EN 16931 verbietet den negativen Einzelpreis (BR-27), weil er offenließe, ob
Gutschrift, Rabatt oder Erfassungsfehler gemeint ist.

<p align="center"><img src="images/stornorechnung.png" alt="Die Stornorechnung R26-043 mit Bezug auf R26-042 und negativen Mengen" width="560"></p>

Das PDF nennt die Ursprungsrechnung mit Nummer und Datum im Pflichtsatz und lässt
Fälligkeit und Bankverbindung weg: Ein Storno fordert kein Geld, es kündigt eine
Erstattung an. Seinen Zeitraum beschriftet es neutral als „Zeitraum der
Ursprungsrechnung“, denn bei einer stornierten Abschlagsrechnung war er nur eine
Prognose. Der Generator lehnt ab, wenn

- `storniert` fehlt oder auf einer anderen Art steht (`STORNO_OHNE_BEZUG`,
  `BEZUG_OHNE_STORNO`),
- das Storno seine eigene Nummer nennt (`STORNO_AUF_SICH_SELBST`),
- die Ursprungsrechnung später datiert ist als das Storno
  (`URSPRUNGSRECHNUNG_SPAETER_DATIERT`),
- der Gesamtbetrag nicht negativ ist (`STORNO_NICHT_NEGATIV`).

Eine Rechnung nur *teilweise* zu berichtigen, geht nicht; der Weg ist, ganz zu
stornieren und richtig neu zu stellen.

Ein Storno wirkt über seine Datei hinaus, aber nur dort, wo jemand das
Ablageverzeichnis liest: `offene-abschlaege.py` nimmt eine stornierte
Abschlagsrechnung aus der Liste der offenen und gibt die Abschläge einer stornierten
Schlussrechnung wieder frei.
