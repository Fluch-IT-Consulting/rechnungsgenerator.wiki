Bevor die erste Rechnung entsteht, braucht der Generator die Stammdaten des
Rechnungsstellers: Firma, Anschrift, Steuernummern und Bankverbindung, also alles, was
auf jeder Rechnung gleich ist. Sie liegen in einer **Wurzel**, einem Verzeichnis mit
dem Ordner `.rechnungsgenerator/`, und gelten für jede Rechnungsdatei darunter
(ADR-0015).

Code: [`SetupCommand`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/setup/SetupCommand.kt),
[`SellerConfig`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/SellerConfig.kt),
[`Root`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/Root.kt)
und die Vorlage
[`stammdaten-vorlage.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/resources/stammdaten-vorlage.yaml).

## Die Wurzel anlegen

```
cd ~/Rechnungen
rechnungsgenerator einrichten
```

Das legt `.rechnungsgenerator/stammdaten.yaml` an: eine Vorlage mit leeren
Pflichtfeldern, auskommentierten freiwilligen Feldern und je einem erfundenen Beispiel
als Kommentar. Auf stdout steht nur der Pfad der neuen Datei, also lässt sie sich
gleich öffnen:

```
open "$(rechnungsgenerator einrichten)"
```

Vorhandenes überschreibt das Kommando nie. Gibt es die Datei schon, bricht es ab, und
dagegen gibt es keinen Schalter. Liegt weiter oben schon eine Wurzel, entsteht die neue
trotzdem, mit einem Hinweis auf stderr. Ausgefüllt wird von Hand; danach schreibt das
Programm nie wieder in den Ordner.

Eine Ablage kann dann so aussehen:

```
Rechnungen/
  .rechnungsgenerator/
    stammdaten.yaml
    logo.tex
  2026/
    R26-009.yaml
    R26-009.pdf
```

Wer mit dem Skill für Claude Code arbeitet, hat im Ordner dazu das Vergabeskript
`rechnungsnummer-vergabe`, das die nächste Rechnungsnummer nennt; siehe
[Mit Claude Code](Mit-Claude-Code#die-rechnungsnummer). Der Generator liest es nie.

## Wie die Stammdaten gefunden werden

`erzeuge` sucht ab dem Verzeichnis der **Rechnungsdatei** den Pfad hinauf nach
`.rechnungsgenerator/stammdaten.yaml`, nicht ab dem Arbeitsverzeichnis. Derselbe Aufruf
auf dieselbe Datei findet so immer dieselben Stammdaten, egal wo man steht:

```
rechnungsgenerator erzeuge ~/Rechnungen/2026/R26-009.yaml
```

- **Die nächste Wurzel gewinnt.** Ein zweiter Rechnungssteller ist eine zweite Wurzel,
  daneben oder verschachtelt.
- **Eine halbe Wurzel hält die Suche an.** Ein Ordner `.rechnungsgenerator/` ohne
  `stammdaten.yaml` bricht ab, statt still die Stammdaten der äußeren Wurzel zu nehmen
  und den falschen Aussteller aufs Blatt zu setzen.
- **`-s` schaltet die Suche ab.** `rechnungsgenerator erzeuge -s andere.yaml R26-009.yaml`
  nimmt genau diese Datei.

Findet die Suche nichts, nennt die Meldung das Verzeichnis, ab dem gesucht wurde, und
beide Auswege, `einrichten` und `-s`.

## Die Stammdaten

Ein vollständiges Beispiel mit allen Pflichtfeldern und den meisten freiwilligen, aus
[`stammdaten.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/stammdaten.yaml)
der Tests:

```yaml
firma: Muster IT-Consulting UG (haftungsbeschränkt)
inhaber: Dr. Erika Musterfrau
anschrift:
  strasse: Beispielweg 42
  plz: "97070"
  ort: Würzburg
email: rechnung@muster-it-consulting.example
telefon: "+49 931 1234567"
webseite: https://muster-it-consulting.example
steuernummer: 257/123/45678
umsatzsteuer-id: DE123456788
registergericht: Würzburg
handelsregister-nummer: HRB 12345
geschaeftsfuehrer: Dr. Erika Musterfrau
bank:
  kontoinhaber: Muster IT-Consulting UG (haftungsbeschränkt)
  iban: DE89 3704 0044 0532 0130 00
  bic: MUSTDEFFXXX
  institut: Musterbank Würzburg
zahlungsziel-tage: 14
rechnungsnummer-muster: 'R\d{2}-\d{3}'
```

### Pflichtfelder

| Schlüssel | Bedeutung |
|---|---|
| `firma` | die Firmierung, wie sie oben auf dem Blatt steht |
| `inhaber` | der Name hinter der Firma; ohne `geschaeftsfuehrer` steht er im Kopf des Blatts, in helsinki auch unter dem Gruß |
| `anschrift` | `strasse`, `plz` und `ort`; `land` als Code nach ISO 3166-1, Vorgabe `DE` (BT-40) |
| `email` | die Adresse für Rückfragen |
| `umsatzsteuer-id` | die USt-IdNr. (BT-31) |
| `bank` | `kontoinhaber`, `iban`, `bic` und `institut` |

Die Postleitzahl gehört in Anführungszeichen, sonst verliert `"01067"` seine führende
Null.

### Freiwillige Felder

| Schlüssel | Vorgabe | Bedeutung |
|---|---|---|
| `telefon`, `webseite` | keine | stehen auf dem Blatt, wenn vorhanden |
| `steuernummer` | keine | die Steuernummer beim Finanzamt; §14 Abs. 4 Nr. 2 UStG verlangt sie oder die USt-IdNr. |
| `registergericht`, `handelsregister-nummer` | keine | nur zusammen, siehe unten |
| `geschaeftsfuehrer` | keiner | für Kapitalgesellschaften nach §35a GmbHG |
| `zahlungsziel-tage` | `14` | Tage bis zur Fälligkeit; eine Rechnung darf mit `zahlungsziel-tage` abweichen |
| `rechnungsnummer-muster` | keines | ein regulärer Ausdruck, dem jede Rechnungsnummer genügen muss (ADR-0045), siehe [Die Rechnungsdatei](Die-Rechnungsdatei#die-rechnungsnummer) |
| `design` | `helsinki` | das Satzbild, `helsinki` oder `prag`, siehe [Designs](Designs) |
| `akzentfarbe` | `8D313A` | die Farbe des Titelbalkens in helsinki, siehe [unten](#akzentfarbe) |
| `logo` | keines | ein Logo als TikZ-Fragment, siehe [unten](#logo) |
| `signatur` | keine | der Schlüssel, mit dem `erzeuge` jede Rechnung signiert, siehe [Signieren](Signieren) |
| `schlusssatz` | je Sprache ein Dank für die Zusammenarbeit | der Satz über der Grußformel; eine Rechnung ersetzt ihn mit `bemerkung` |

Der Schlusssatz steht je Sprache der Rechnung da. Ein Schlüssel darf auch nur die
Sprache nennen, dann gilt er für jede ihrer Varianten ohne eigenen Eintrag:

```yaml
schlusssatz:
  de: Vielen Dank für den Auftrag.
  en-US: Thank you for your business.
```

### Was schon beim Einlesen abbricht

Die Kennungen werden geprüft, bevor gerechnet wird:

- **IBAN:** Form und Prüfsumme.
- **BIC:** 8 oder 11 Zeichen nach ISO 9362.
- **USt-IdNr.:** Länderpräfix und Kennung; eine deutsche braucht neun Ziffern und eine
  stimmige Prüfziffer.
- **Steuernummer:** 10 bis 13 Ziffern, wahlweise mit Schrägstrichen und Leerzeichen.

Registergericht und Handelsregisternummer stehen nur zusammen da. Fehlt eins, bricht
die Rechnung mit `REGISTERANGABEN_UNVOLLSTAENDIG` ab, denn §35a GmbHG verlangt beides,
und Blatt und XML sagten sonst Verschiedenes.

## Akzentfarbe

helsinki setzt den Titel der Rechnung in einen farbigen Balken. Die Farbe steht als
sechs Hexadezimalziffern in den Stammdaten (ADR-0024):

```yaml
akzentfarbe: 31AE34
```

Ohne `#`: In YAML beginnt mit `#` ein Kommentar, und `akzentfarbe: #31AE34` wäre ein
Schlüssel ohne Wert. Der Generator bricht dann ab, statt die Farbe still zu verlieren.
prag hat keine Akzentfarbe.

## Logo

Ein Logo ist ein Stück LaTeX, das eine TikZ-Zeichnung als Makro definiert, keine
Bilddatei: Eine Bilddatei per `\includegraphics` bräche PDF/A-1 (ADR-0046). Die
Stammdaten nennen die Datei, ein relativer Pfad gilt ab dem Ordner der Stammdaten:

```yaml
logo: logo.tex
```

Das Fragment definiert `\logozeichnung`, den Rumpf der `tikzpicture`, und bringt Farben
und Schrift selbst mit. `\logoskalierung` ist freiwillig und ein Faktor auf die Höhe,
die das Design einem Logo gibt, 12 mm: `1.2` heißt 20 % größer. Ein gekürzter
Ausschnitt aus dem Beispiellogo
[`logo.tex`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/logo.tex):

```latex
\newfontfamily{\logoschrift}{texgyreheros}[
  Extension   = .otf,
  UprightFont = *-regular,
  BoldFont    = *-bold,
]
\definecolor{logodunkel}{HTML}{1B2A4A}
\definecolor{logohell}{HTML}{4FB3F0}
\definecolor{logomittel}{HTML}{2F7FD8}
\newcommand{\logozeichnung}{%
  \shade[top color=logohell, bottom color=logomittel, rounded corners=3pt]
    (0,0) -- (0,2.6) -- (0.8,2.6) -- (0.8,0) -- cycle;
  % …
  \node[anchor=south west, inner sep=0,
    font=\logoschrift\fontsize{40}{40}\selectfont\bfseries]
    at (4.0,0.95) {\textcolor{logodunkel}{MUSTER}\textcolor{logohell}{IT}};
}
```

Beide Designs setzen das Logo oben links auf der ersten Seite. Eigene Hilfsmakros
benennt das Fragment so, dass sie nicht mit der Vorlage kollidieren; ein doppelt
definierter Name bricht laut ab. Fehlt die Datei oder hat sie eine andere Endung als
`.tex`, bricht schon das Einlesen ab und nennt beide Dateien.

Wer das Logo austauscht und eine alte Rechnung neu setzt, bekommt das neue Logo, wie
bei einer geänderten Anschrift. Die gültige Rechnung ist das archivierte PDF.

Aus einem Bild des Logos legt Claude Code die Datei an, siehe
[Mit Claude Code](Mit-Claude-Code#ein-logo-aus-einem-bild).

## Weiter

Mit den Stammdaten steht alles für die erste Rechnung bereit:
[Die Rechnungsdatei](Die-Rechnungsdatei).
