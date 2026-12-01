Mit `--zugferd` entsteht statt des PDF/A-1b eine E-Rechnung nach ZUGFeRD im Profil
EXTENDED: ein PDF/A-3u, das die Rechnung zusätzlich als XML trägt. Das Blatt sieht aus
wie ohne den Schalter. Das Kommando `xml` liest dieses XML wieder aus, aus eigenen
E-Rechnungen und aus fremden.

Code: [`CiiWriter`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/generate/einvoice/CiiWriter.kt)
schreibt das XML, das Einbetten liegt in
[`generate/typesetting/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/generate/typesetting),
das Kommando `xml` in
[`xml/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/xml).
Die Entscheidungen stehen in ADR-0002, ADR-0034 und ADR-0035.

## Eine E-Rechnung erzeugen

```
rechnungsgenerator erzeuge --zugferd Rechnungen/2026/R26-042.yaml
```

```
Rechnungen/2026/R26-042.pdf
PDF/A-3u: gültig
```

Zieldatei und Überschreibschutz sind dieselben wie ohne den Schalter. Das geht mit jeder
[Rechnungsart](Rechnungsarten), jeder [Steuerkategorie](Steuern), jeder
[Sprache und Währung](Sprachen-und-Währungen), samt Rabatt und Skonto.

So läuft ein Aufruf:

1. Aus der fertig gerechneten Rechnung entstehen die LaTeX-Quellen fürs Blatt und,
   unabhängig davon, das XML.
2. Der Validator von [Mustang](https://www.mustangproject.org/) prüft das XML gegen
   Schema und Schematron des Profils.
3. LuaLaTeX setzt das Blatt als PDF/A-1b.
4. Mustang macht daraus ein PDF/A-3u und bettet das XML als `factur-x.xml` ein.
5. Das Ergebnis wird als PDF/A-3u geprüft.

Ans Ziel kommt nur, was beide Prüfungen besteht. Ein ungültiges XML ist ein Fehler des
Generators und nicht der Rechnung; dann entsteht kein PDF. Ein Lauf dauert mit dem
Schalter einige Sekunden länger, fast alles für die Prüfung des XML.

### Warum EXTENDED

Nur das Profil EXTENDED kann die Abschläge einer Schlussrechnung so abbilden, wie das
Blatt sie zeigt: je Abschlag mit Betrag, Tag der Vereinnahmung und Steueranteilen
(ADR-0002). Ein Profil für alle Arten heißt ein Writer und kein Zweig je Art.

### Warum ein eigenes XML

Mustang brächte ein eigenes Modell mit, das XML erzeugt. Das rechnet die Positionen aber
selbst und anders als der Generator: Bei 10.000 zufälligen Positionen mit Rabatt wich
das Netto bei 404 um einen Cent ab. Das XML ist die maßgebliche Fassung der E-Rechnung
und darf keine andere Zahl tragen als das Blatt daneben. Deshalb schreibt der Generator
das XML selbst, jede Zahl aus derselben gerechneten Rechnung wie das Blatt.

## Woher die Angaben kommen

Ein Ausschnitt aus
[`rechnung-erwartet.xml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung-erwartet.xml),
dem XML zu
[`rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung.yaml):

```xml
<rsm:ExchangedDocument>
  <ram:ID>R26-042</ram:ID>
  <ram:TypeCode>380</ram:TypeCode>
  <ram:IssueDateTime>
    <udt:DateTimeString format="102">20260814</udt:DateTimeString>
  </ram:IssueDateTime>
</rsm:ExchangedDocument>
<rsm:SupplyChainTradeTransaction>
  <ram:IncludedSupplyChainTradeLineItem>
    <ram:AssociatedDocumentLineDocument>
      <ram:LineID>1</ram:LineID>
    </ram:AssociatedDocumentLineDocument>
    <ram:SpecifiedTradeProduct>
      <ram:Name>IT-Beratungsleistungen</ram:Name>
      <ram:Description>Rahmenvertrag vom 01.02.2026</ram:Description>
    </ram:SpecifiedTradeProduct>
    <!-- … -->
    <ram:SpecifiedLineTradeDelivery>
      <ram:BilledQuantity unitCode="HUR">86.5</ram:BilledQuantity>
    </ram:SpecifiedLineTradeDelivery>
```

Die wichtigsten Felder der Rechnungsdatei und ihr Platz nach EN 16931:

| Rechnungsdatei | BT | im XML |
|---|---|---|
| `nummer` | BT-1 | `ExchangedDocument/ID` |
| `datum` | BT-2 | `IssueDateTime` |
| `art` | BT-3 | `TypeCode`: 380, 326, 386 oder 384, siehe [Rechnungsarten](Rechnungsarten) |
| `waehrung` | BT-5 | `InvoiceCurrencyCode` |
| `umrechnung` | BT-6, BT-111 | `TaxCurrencyCode` und die Steuersumme in Euro |
| `kunde: referenz` | BT-10 | `BuyerReference` |
| `auftragsnummer` | BT-14 | `SellerOrderReferencedDocument` |
| `kunde: kundennummer` | BT-46 | `BuyerTradeParty/ID` |
| `kunde: ansprechpartner` | BT-56 | `DefinedTradeContact/PersonName` |
| `leistungszeitraum` | BT-73, BT-74 | `BillingSpecifiedPeriod` |
| `einheit` | BT-130 | `unitCode`, siehe unten |
| `steuerkategorie` | BT-151 | `CategoryCode` |
| `steuerbefreiungsgrund` | BT-120 | `ExemptionReason` |

Die Einheiten stehen als Code nach UN/ECE Rec. 20:

| `einheit` | Code |
|---|---|
| `Std.` | `HUR` |
| `Tage` | `DAY` |
| `Wochen` | `WEE` |
| `Monate` | `MON` |
| `Stück` | `H87` |
| `pauschal` | `LS` |
| `km` | `KMT` |

Die Schlussrechnung schreibt je abgesetztem Abschlag ein `SpecifiedAdvancePayment` mit
gezahltem Betrag, Tag der Vereinnahmung und je Steueranteil Kategorie, Satz und Steuer.
Die Summe der Abschläge steht als `TotalPrepaidAmount`, der Restbetrag als
`DuePayableAmount`. Ein vollständiges Beispiel:
[`schlussrechnung-erwartet.xml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/schlussrechnung-erwartet.xml).

## Das XML auslesen

```
rechnungsgenerator xml Rechnungen/2026/R26-042.pdf > R26-042.xml
```

`xml` prüft, ob das PDF eine gültige E-Rechnung nach ZUGFeRD ist, und gibt dann ihr XML
auf stdout aus, Byte für Byte, wie es eingebettet ist. Stammdaten und LuaLaTeX braucht
das Kommando nicht.

Das geht mit jeder E-Rechnung nach ZUGFeRD oder Factur-X, nicht nur mit den eigenen:

- **Profile:** jedes, das der EN 16931 genügt, also BASIC, EN16931, EXTENDED und
  XRECHNUNG. MINIMUM, BASIC-WL und ZUGFeRD 1 lehnt es ab, auch wenn die Prüfungen
  bestehen: Sie tragen nicht alle Pflichtangaben und sind nach dem BMF-Schreiben vom
  15.10.2024 keine E-Rechnung.
- **Anhang:** unter jedem Namen, den die Fassungen vorsehen, `factur-x.xml`,
  `zugferd-invoice.xml`, `xrechnung.xml` oder `ZUGFeRD-invoice.xml`.
- **Prüfung:** das PDF gegen das PDF/A-3, als das es sich ausgibt (a, b oder u), und
  das XML gegen Schema und Regeln seines Profils.

Besteht die Datei eine Prüfung nicht, bleibt stdout leer, der Exitcode ist 1, und auf
stderr stehen alle Gründe auf einmal:

```
R26-042.pdf ist keine gültige E-Rechnung nach ZUGFeRD.
Es gibt sich als PDF/A-1b aus. Eine E-Rechnung nach ZUGFeRD ist ein PDF/A-3.
Es trägt kein XML einer E-Rechnung, gesucht unter factur-x.xml, zugferd-invoice.xml, xrechnung.xml, ZUGFeRD-invoice.xml.
```

Zwei Fälle sind nur ein Hinweis auf stderr, und das XML kommt trotzdem:

- **Eine Warnung im XML** macht es nicht ungültig.
- **Ein Fehler im PDF/A innerhalb Deutschlands.** Sitzen Verkäufer und Käufer beide in
  Deutschland und gibt die Datei sich als PDF/A-3 aus, ist nach der Geschäftsregel
  BR-FX-DE-03 das XML die Rechnung. Ein Fehler im PDF/A ist dann ein Formfehler, und
  der Empfänger kann eine berichtigte Fassung verlangen. Für alles, was der Generator
  selbst erzeugt, gilt das nicht: Das muss das PDF/A bestehen.

## Die PDF/A-Prüfung

Eingebaut prüft die Bibliothek von veraPDF. Mit `--externe-pdfa-pruefung` prüft
stattdessen das installierte Programm `verapdf` (Homebrew `verapdf`), etwa um das
Urteil mit einer anderen Fassung zu vergleichen (ADR-0014). Der Schalter gehört zu
`erzeuge`, mit und ohne `--zugferd`; `xml` prüft immer eingebaut.
