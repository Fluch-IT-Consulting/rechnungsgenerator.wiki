Diese Seite ist für alle, die am Generator selbst arbeiten. Wie man im Repository
arbeitet, sagt
[`CLAUDE.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/CLAUDE.md),
warum etwas so ist, sagen die
[ADRs](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/docs/adr), und
was ein Wort bedeutet, sagt das Glossar
[`CONTEXT.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/CONTEXT.md).
Diese Seite gibt den Überblick und verweist dorthin.

## Der Weg einer Rechnung

```
rechnung.yaml + stammdaten.yaml
        │  YamlLoader
        ▼
     Invoice, SellerConfig          das Modell, wie es in der Datei steht
        │
        ▼
   CalculatedInvoice                Summen, Steuer, Fälligkeit; in BigDecimal
        │  core/rules
        ▼
   AcceptedInvoice                  nur ohne Abbruch; trägt Rechnungsart und Hinweise
        │
        ├──► InvoiceRenderer ──► LaTeX-Quellen ──┐
        │                                        ├──► Typesetter ──► PDF/A-1b oder -3u
        └──► CiiWriter ──────► XML (--zugferd) ──┘        │
                                                          ▼
                                                  PdfAValidator
```

- **Eingelesen** wird nur über `YamlLoader`. Er übersetzt die Lesefehler samt Dateiname,
  auch die der YAML-Bibliothek.
- **Gerechnet** wird in Kotlin, nie in der Vorlage. Geld ist `BigDecimal`: Einzelpreise
  als `Price`, Beträge als `Money`, und der einzige Übergang ist
  `Price.roundToAmount()` (ADR-0042, ADR-0043).
- **Geprüft** wird das fertig gerechnete Ergebnis, alle Befunde auf einmal
  (ADR-0004). Nur eine Rechnung ohne Abbruch wird eine `AcceptedInvoice`, und nur die
  lässt sich setzen (ADR-0007).
- **Gesetzt** wird mit LuaLaTeX über `ProcessRunner`, geprüft mit der eingebauten
  Bibliothek von veraPDF (ADR-0047). Ans Ziel kommt nur ein gültiges PDF/A.
- **Signiert** wird, wenn die Stammdaten einen Schlüssel nennen, erst nach PDF/A-Prüfung
  und Pflichtangaben-Netz; das signierte PDF prüft dieselbe Wahl des Prüfers noch einmal
  (ADR-0051). Siehe [Signieren](Signieren).

## Pakete

```
Main.kt           Einstieg; übersetzt die Fachfehler aller Kommandos
generate/         erzeuge
design/           design pruefen
pdf/              die Strecke von der AcceptedInvoice zum geprüften PDF;
                  ihr Eingang InvoicePdf
  render/         LaTeX aus der AcceptedInvoice
  einvoice/       XML der E-Rechnung (CiiWriter)
  sheet/          das gesetzte PDF zurückgelesen; das Pflichtangaben-Netz
  typesetting/    Satz und Einbetten hinter der Naht Typesetter
prepayments/      abschlaege
setup/            einrichten – kennt aus dem Kern nur model
xml/              xml – kennt den Kern gar nicht
toolchain/        gemeinsamer Rand: ToolchainException, XmlParser
  process/        Adapter auf ein Programm hinter ProcessRunner
  signing/        Schlüssel und Signierer des PDF
  validation/     Prüfer für PDF/A und das XML der E-Rechnung
core/             accepted → rules → calculation → model → localization → values
                  Blätter ohne Projektimporte: text, serialization
```

Ein Kommando importiert aus seinem Paket, der Strecke `pdf`, dem Rand und dem Kern, nie
aus einem anderen Kommando. Rand und Strecke sind nach Art geschnitten, nicht nach
Verbraucher (ADR-0049). Welche Importe erlaubt sind, hält
`PackageStructureTest` fest; ein neues Paket kommt in seine Tabelle.

Ein Unterkommando gibt es je Art von Ergebnis, nicht einen Schalter, der die Ausgabe
wechselt (ADR-0003). stdout trägt nur das Ergebnis.

## Prüfungen

Eine Prüfung ist ein Befund mit einer Kennung in `Rule`, in einer Regelgruppe unter
`core/rules` neben ihrem gleichnamigen Test. Kennungen sind deutsch und nicht
nummeriert, und Tests fragen die Kennung, nicht den Wortlaut. Jede Kennung mit ihrer
Meldung steht unter [Meldungen](Meldungen).

Ein `when` über `InvoiceKind`, `InvoiceType` oder `Language` hat kein `else`: Eine neue
Rechnungsart oder Sprache muss so überall entscheiden, wo es auf sie ankommt
(ADR-0008, ADR-0009, ADR-0037).

## Satz

- **Der Renderer liefert Werte und Makroaufrufe, das Satzbild steht in der Vorlage**
  (ADR-0050, ADR-0042). Jedes Design ist ein Ordner unter
  [`src/main/resources/designs/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/resources/designs):
  `design.yaml`, `vorlage.tex` und je Sprache eine Sprachdatei. Die gemeinsame
  `grundlage.sty` liegt in [`templates/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/resources/templates).
- **In `grundlage.sty` gehört nur, was in einem anderen Design falsch wäre**, nicht was
  nur anders wäre (ADR-0022).
- **Zahlen** kommen als `\betrag{8337.50}`, die Schreibweise wählt die Sprachdatei
  (ADR-0043).
- **Ein Logo ist ein TikZ-Fragment.** Eine Bilddatei bräche PDF/A-1 (ADR-0046).
- **Dieselbe Rechnungsdatei ergibt dasselbe PDF**, Byte für Byte. Was die Bytes
  bestimmt, gehört in `PdfSources` und geht in die Trailer-ID ein. Eine Signatur hängt
  nur ein Update an; das PDF davor bleibt Byte für Byte dasselbe (ADR-0051).

### Ein neues Design

Nach ADR-0050 braucht ein neues eingebautes Design einen Ordner unter `designs/` (#621)
mit

1. einer `vorlage.tex`, die die Grundlage und `\input{sprache}` lädt und die Folgeseiten
   selbst setzt (ADR-0039);
2. je Sprache einer Sprachdatei wie `en-gb.tex` mit allen `\wort…`, jedem `\zeichen…`
   und `\eurobetrag` (ADR-0037, ADR-0038, ADR-0027);
3. einer `design.yaml` mit `vertrag`, `sprachen`, `waehrungen` und unter `pruefung` den
   Wörtern, an denen das Pflichtangaben-Netz eine Lücke erkennt (ADR-0036);

dazu

4. einen Eintrag in `Design.BUILT_IN`;
5. je Sprache einen Volltext als Vergleichsdatei;
6. einen Eintrag mit den Seitenzahlen in `PflichtangabenRun.designs`, damit das
   Pflichtangaben-Netz es setzt.

Ein eigenes Design neben den Stammdaten braucht nur den Ordner; siehe
[Eigene Designs](Eigene-Designs).

### Eine neue Sprache oder Währung

- **Sprache** (ADR-0037): ein Wortlaut in jedem `when` über `Language`, je Design eine
  Sprachdatei und in seiner `design.yaml` ein Eintrag unter `sprachen` und die Wörter
  unter `pruefung`. Deutsch bleibt, was sich an den Rechnungssteller richtet: Befunde,
  Meldungen, YAML-Schlüssel und -Werte.
- **Währung** (ADR-0038): ein Eintrag in `Currency`. Ein Design, das sie setzt, nennt
  sie unter `waehrungen` in seiner `design.yaml` und hat ein `\zeichen…` in jeder
  Sprachdatei. Jedes andere Design lehnt eine Rechnung in ihr ab
  (`WAEHRUNG_NICHT_IM_DESIGN`, #625).

Den Vertrag der Designs ändert keines von beiden: Sein Abdruck nennt nur die Regel für
den Namen, `\zeichen<Code>` und `<sprache>.tex` (#663).

## Bauen und testen

```
./gradlew build                   # kompiliert, testet, lintet; setzt echte PDFs
./gradlew build -PohneToolchain   # ohne die Tests mit LuaLaTeX; so baut die CI
./gradlew test                    # nur die Tests
./gradlew ktlintFormat            # Formatierung korrigieren
./gradlew installDist             # Programm nach build/install/rechnungsgenerator/bin/
```

Der volle Build braucht TeX Live mit `lualatex`, `pdftotext` aus poppler und
`python3` ab 3.9 mit PyYAML; das Programm `verapdf` ist optional. Er zielt per Toolchain auf
JDK 21.

- **Ohne gültiges PDF/A kein grüner Build.** Ein Test, dem ein optionales Programm
  fehlt, gilt als übersprungen, nie als bestanden.
- **Das Pflichtangaben-Netz** setzt die Beispiele aus
  [`src/test/resources`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/test/resources)
  in jedem Design zu echten PDFs, liest ihren Text mit PDFBox und prüft die
  Pflichtangaben jeder Rechnungsart. Es steht in vier Klassen in
  `pdf/typesetting` (Test).
- **Vergleichsdateien** halten fest, was entstehen soll: `*-erwartet.tex` und
  `*-inhalt.tex` für den Satz, `*-erwartet.xml` für die E-Rechnung. Wird eine rot, ist
  das eine Frage und keine Aufgabe: erst klären, ob die Änderung gewollt ist, dann die
  Datei neu erzeugen und das PDF gegen das vorherige prüfen.
- **Das XML der E-Rechnung** prüft `CiiWriterTest` gegen Schema und Schematron von
  Mustang, für jede Rechnungsart und jede Einheit, dazu Beispiele in Fremdwährung.

## Release

Die Fassung steht in `build.gradle.kts`. Ein Patch kommt, wenn der Benutzer nichts tun
muss; eine neue Fähigkeit oder eine Datei, die nicht mehr gelesen wird, hebt die
Minor-Fassung.

1. Der Commit mit der neuen Fassung kommt auf `main`, danach das Tag `vX.Y.Z`.
2. Das Tag startet
   [`release.yml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.github/workflows/release.yml):
   Es baut `rechnungsgenerator-X.Y.Z.zip` und legt damit einen Entwurf des Releases an.
   Passt das Tag nicht zur Fassung im Build, bricht es ab.
3. Wird der Entwurf veröffentlicht, hebt
   [`tap-bump.yml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.github/workflows/tap-bump.yml)
   die Formel im Homebrew-Tap auf die neue Download-URL und Prüfsumme.

## Dokumentation

| Wo | Was |
|---|---|
| [`CONTEXT.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/CONTEXT.md) | das Glossar; es zieht die Grenze der Begriffe |
| [`docs/adr/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/docs/adr) | die Entscheidungen, samt „Verworfen“ und Nachträgen |
| [`docs/notizen/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/docs/notizen) | durchdachte, aber nicht entschiedene Fragen |
| [`CLAUDE.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/CLAUDE.md) | wie man im Repository arbeitet |
| dieses Wiki | wie man den Generator benutzt |

Ändert ein Pull Request etwas, das eine Seite dieses Wikis beschreibt, nennt er die
Seite unter `Wiki:`, und sie wird nach dem Merge nachgezogen.
