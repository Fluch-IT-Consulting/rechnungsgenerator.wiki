Der Generator prüft eine Rechnung, bevor er sie setzt, und meldet alles auf einmal statt
beim ersten Fehler aufzuhören. Was er meldet, ist entweder ein **Abbruch**, dann
entsteht keine Rechnung, oder ein **Hinweis**, dann entsteht sie trotzdem.

Code: [`Rule`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules/Findings.kt)
mit allen Kennungen, die Prüfungen in
[`core/rules/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/rules),
übersetzt in Meldungen in
[`Main.kt`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/Main.kt).
Warum gesammelt wird, steht in ADR-0004.

## Wie eine Meldung aussieht

stdout trägt nur das Ergebnis, alles andere steht auf stderr. Der Exitcode ist 0, wenn
die Rechnung entstanden ist, sonst 1.

**Abbruch.** Eine Rechnung mit verdrehtem Zeitraum, negativem Einzelpreis und 0 % im
Regelsatz:

```
Der Gesamtbetrag wäre -928.00. Ein negativer Betrag gehört in eine Stornorechnung (art: stornorechnung), nicht in eine Rechnung.
Position 1 (Workshop): Der Einzelpreis -1200.00 ist negativ. EN 16931 lässt das nicht zu (BR-27).
Position 2 (Schulung): Kategorie S (Regelsatz) mit 0% ist widersprüchlich. Gemeint ist vermutlich Z (Nullsatz), E (steuerbefreit) oder AE (Steuerschuldnerschaft des Leistungsempfängers).
Der Leistungszeitraum beginnt am 2026-08-31, endet aber schon am 2026-08-01.
```

Betrifft ein Befund eine Position, steht sie mit Nummer und Bezeichnung davor, bei einem
Abschlag seine Rechnungsnummer. Die Meldung sagt, was nicht stimmt, und meist auch,
was gemeint sein könnte.

**Hinweis.** Die Rechnung entsteht, der Hinweis steht nach dem Ergebnis:

```
R26-098.pdf
PDF/A-1b: gültig
Hinweis: Position 2 (Reisekosten): Menge 0 – die Position steht mit 0.00 auf der Rechnung. Ist das gewollt?
```

**Lesefehler.** Lässt sich die Datei gar nicht lesen, kommt keine Prüfung zum Zug, und
die Meldung nennt die Datei und die Fundstelle:

```
Die Datei R26-097.yaml konnte nicht gelesen werden:
positionen[1].einheit (Zeile 25, Spalte 14): Unbekannte Einheit 'Stunden'. Zulässig sind: Std., Tage, Wochen, Monate, Stück, pauschal, km
```

So enden ein Tippfehler im YAML, ein unbekannter Schlüssel, ein leerer Wert, ein Betrag
mit zu vielen Nachkommastellen und eine IBAN mit falscher Prüfsumme, siehe
[Die Rechnungsdatei](Die-Rechnungsdatei#schreibweisen) und
[Einrichten](Einrichten#was-schon-beim-einlesen-abbricht).

**Satz und Prüfung.** Ein Fehler von LuaLaTeX oder ein PDF, das die PDF/A-Prüfung nicht
besteht, bricht ebenfalls mit Exitcode 1 ab; ein PDF, das nicht gültig ist, kommt nie
ans Ziel. Was der Satz nur bemängelt, steht unter [Designs](Designs#wenn-der-satz-etwas-meldet).

## Die Kennungen

Jede Prüfung hat eine Kennung, deutsch und nicht nummeriert, etwa
`ABSCHLAG_PRUEFSUMME`. Die Ausgabe nennt sie nicht, sie steht im Code, in den Tests, in
Issues und auf den Seiten dieses Wikis. Die Tabellen ordnen jeder Kennung den Anfang
ihrer Meldung zu, so findet man von einer Meldung zur Kennung und zur Seite, die sie
erklärt.

### Rechnungsnummer

Siehe [Die Rechnungsdatei](Die-Rechnungsdatei#die-rechnungsnummer).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `RECHNUNGSNUMMER_MIT_LEERRAUM` | Die Rechnungsnummer '…' beginnt oder endet mit Leerraum. |
| `RECHNUNGSNUMMER_OHNE_DATEINAMEN` | Von der Rechnungsnummer '…' bleibt kein Dateiname übrig |
| `RECHNUNGSNUMMER_PASST_NICHT` | Die Rechnungsnummer '…' passt nicht zum Muster '…' aus den Stammdaten |

### Stammdaten und Anschrift

| Kennung | Die Meldung beginnt mit |
|---|---|
| `REGISTERANGABEN_UNVOLLSTAENDIG` | Die Stammdaten nennen die Handelsregisternummer '…', aber kein Registergericht. (oder umgekehrt) |
| `POSTLEITZAHL_FEHLT` | Die Anschrift des Kunden in … nennt keine Postleitzahl |

### Freitext

Ein Wert, der mit Leerzeichen oder Zeilenumbruch beginnt oder endet. Tragen kann ihn nur
ein Wert in Anführungszeichen oder ein Block mit `|`.

| Kennung | Die Meldung beginnt mit |
|---|---|
| `ANSPRECHPARTNER_MIT_LEERRAUM` | Der Ansprechpartner '…' beginnt oder endet mit Leerraum. |
| `KUNDENNUMMER_MIT_LEERRAUM` | Die Kundennummer '…' beginnt oder endet mit Leerraum. |
| `AUFTRAGSNUMMER_MIT_LEERRAUM` | Die Auftragsnummer '…' beginnt oder endet mit Leerraum. |
| `EINLEITUNG_MIT_LEERRAUM` | Die Einleitung '…' beginnt oder endet mit Leerraum. |

### Positionen und Rabatt

Siehe [Die Rechnungsdatei](Die-Rechnungsdatei).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `KEINE_POSITION` | Eine Rechnung braucht mindestens eine Position |
| `EINZELPREIS_NEGATIV` | Der Einzelpreis … ist negativ. |
| `RABATT_DOPPELT` | Die Position trägt 'rabatt' und 'rabatt-betrag'. |
| `RABATT_AUSSERHALB_BEREICH` | Der Rabatt … liegt außerhalb des zulässigen Bereichs. |
| `RABATT_BETRAG_AUSSERHALB_BEREICH` | Der Rabattbetrag … liegt außerhalb des zulässigen Bereichs. |

### Steuern

Siehe [Steuern](Steuern).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `SATZ_MUSS_NULL_SEIN` | Kategorie … verlangt einen Steuersatz von 0% |
| `REGELSATZ_MIT_NULL` | Kategorie S (Regelsatz) mit 0% ist widersprüchlich. |
| `STEUERSATZ_NEGATIV` | Kategorie S (Regelsatz) verlangt einen Steuersatz über 0% |
| `BEFREIUNGSGRUND_UNZULAESSIG` | Kategorie … trägt keinen Steuerbefreiungsgrund. |
| `BEFREIUNGSGRUND_FEHLT` | Kategorie … verlangt einen Steuerbefreiungsgrund |
| `BEFREIUNGSGRUENDE_UNEINHEITLICH` | Kategorie … hat zwei verschiedene Befreiungsgründe |
| `KUNDEN_UST_ID_FEHLT` | Kategorie … verlangt die USt-IdNr. des Kunden |
| `BESTAETIGUNGSABFRAGE_FEHLT` | Ohne dokumentierte Bestätigungsabfrage keine Rechnung ohne Umsatzsteuer. |
| `BESTAETIGUNGSABFRAGE_NACH_RECHNUNGSDATUM` | Die Bestätigungsabfrage vom … liegt nach dem Rechnungsdatum |

### Zeiten, Beträge und Fristen

| Kennung | Die Meldung beginnt mit |
|---|---|
| `ZEITRAUM_VERDREHT` | Der Leistungszeitraum beginnt am …, endet aber schon am … |
| `ZEITRAUM_NACH_RECHNUNGSDATUM` | Der Leistungszeitraum endet am …, nach dem Rechnungsdatum … |
| `GESAMTBETRAG_NEGATIV` | Der Gesamtbetrag wäre … Ein negativer Betrag gehört in eine Stornorechnung |
| `ZAHLUNGSZIEL_NEGATIV` | Das Zahlungsziel … ist … Tage, die Fälligkeit läge also vor dem Rechnungsdatum. |

### Skonto

Siehe [Die Rechnungsdatei](Die-Rechnungsdatei#zahlungsziel-und-skonto).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `SKONTO_AUF_DIESER_ART_NICHT_MOEGLICH` | Skonto steht nur auf einer Rechnung oder Teilrechnung |
| `SKONTO_OHNE_ZAHLUNGSAUFFORDERUNG` | Dieses Dokument fordert nicht zur Zahlung auf |
| `SKONTOSATZ_UNGUELTIG` | Der Skontosatz … ist ungültig. |
| `SKONTOFRIST_NEGATIV` | Die Skontofrist von … Tagen endete vor dem Rechnungsdatum. |
| `SKONTOFRIST_NICHT_VOR_ZAHLUNGSZIEL` | Die Skontofrist von … Tagen endet nicht vor dem Zahlungsziel |
| `SKONTOFRIST_DOPPELT` | Zwei Skontostufen haben dieselbe Frist |
| `SKONTOSTUFE_WERTLOS` | Die Skontostufe … bis … Tage ist wertlos |

### Abschlags- und Schlussrechnung

Siehe [Rechnungsarten](Rechnungsarten#abschlagsrechnung).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `VEREINNAHMUNG_FALSCHE_ART` | 'vereinnahmt-am' gehört nur auf eine Abschlagsrechnung |
| `VEREINNAHMUNG_NACH_RECHNUNGSDATUM` | Die Vereinnahmung am … liegt nach dem Rechnungsdatum |
| `ABSCHLAGSRECHNUNG_OHNE_BETRAG` | Der Gesamtbetrag ist 0.00. Eine Abschlagsrechnung ohne Betrag fordert nichts |
| `ABSCHLAEGE_FALSCHE_ART` | Abschläge werden nur in einer Schlussrechnung abgesetzt |
| `ABSCHLAEGE_FEHLEN` | Eine Schlussrechnung setzt die vereinnahmten Abschläge ab, hier ist keiner angegeben. |
| `ABSCHLAG_DOPPELT` | Abschlag …: steht …-mal in dieser Schlussrechnung. |
| `ABSCHLAG_OHNE_VEREINNAHMUNG` | Abschlag …: ohne 'vereinnahmt-am' keine Absetzung. |
| `ABSCHLAG_NACH_RECHNUNGSDATUM` | Abschlag …: vereinnahmt am …, also nach dem Rechnungsdatum |
| `ABSCHLAG_SPAETER_DATIERT` | Abschlag …: Rechnungsdatum …, also nach dem Datum dieser Schlussrechnung |
| `ABSCHLAG_OHNE_STEUERANTEILE` | Abschlag …: keine 'steueranteile' angegeben. |
| `ABSCHLAG_PRUEFSUMME` | Abschlag …: … netto zu … ergeben … Umsatzsteuer, angegeben sind … |
| `ABSCHLAG_KOMBINATION_FEHLT` | Abschlag …: … zu … kommt in dieser Schlussrechnung nicht vor. |
| `RESTBETRAG_NEGATIV` | Der Restbetrag wäre … Es sind mehr Abschläge abgesetzt |

Nur von `rechnungsgenerator abschlaege`, vor jeder Meldung die Rechnungsnummer der
Datei, aus der sie stammt:

| Kennung | Die Meldung beginnt mit |
|---|---|
| `ABSCHLAGSRECHNUNGEN_VERSCHIEDENE_KUNDEN` | Die Abschlagsrechnungen gingen an verschiedene Kunden |
| `ABSCHLAGSRECHNUNGEN_VERSCHIEDENE_WAEHRUNGEN` | Die Abschlagsrechnungen stehen in verschiedenen Währungen |
| `ABSCHLAGSRECHNUNG_DOPPELT` | …: ist …-mal angegeben. |
| `KEINE_ABSCHLAGSRECHNUNG` | …: ist eine …, keine Abschlagsrechnung. |

### Storno

Siehe [Rechnungsarten](Rechnungsarten#storno).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `STORNO_OHNE_BEZUG` | Eine Stornorechnung nennt die Rechnung, die sie aufhebt – 'storniert' fehlt. |
| `BEZUG_OHNE_STORNO` | 'storniert' gehört nur auf eine Stornorechnung |
| `STORNO_AUF_SICH_SELBST` | Die Stornorechnung nennt ihre eigene Nummer |
| `URSPRUNGSRECHNUNG_SPAETER_DATIERT` | Die Ursprungsrechnung ist auf … datiert, nach dem Rechnungsdatum |
| `STORNO_NICHT_NEGATIV` | Der Gesamtbetrag wäre … Eine Stornorechnung hebt eine Rechnung auf |

### Währung

Siehe [Sprachen und Währungen](Sprachen-und-Währungen#umsatzsteuer-in-fremdwährung).

| Kennung | Die Meldung beginnt mit |
|---|---|
| `WAEHRUNG_MIT_UMSATZSTEUER` | Kategorie S steht in …, die Umsatzsteuer einer Rechnung in … muss aber umgerechnet in Euro dastehen. |
| `WAEHRUNG_MIT_UMSATZSTEUER_AUF_DIESER_ART_NICHT_MOEGLICH` | Eine … in … weist keine Umsatzsteuer aus |
| `UMRECHNUNG_BEI_EURO` | Eine Rechnung in EUR rechnet nichts um. |
| `UMRECHNUNG_OHNE_UMSATZSTEUER` | Keine Position trägt Umsatzsteuer, umzurechnen ist nichts. |

### Hinweise

Die Rechnung entsteht, der Hinweis betrifft die eigene Akte.

| Kennung | Die Meldung beginnt mit |
|---|---|
| `MENGE_NULL` | Menge 0 – die Position steht mit 0.00 auf der Rechnung. |
| `GESAMTBETRAG_NULL` | Gesamtbetrag 0.00 – das Dokument fordert nichts. |
| `RECHNUNG_SPAET` | Die Rechnung vom … kommt mehr als sechs Monate nach dem Ende der Leistung |
| `ABFRAGE_EINFACH` | Die Abfrage vom … war einfach, nicht qualifiziert. |
| `ABFRAGE_OHNE_NACHWEIS` | Zur Abfrage vom … ist kein Nachweis vermerkt |
| `ABFRAGE_ALT` | Die Bestätigungsabfrage ist … Monate alt. |
| `KEIN_VIES_MOEGLICH` | … ist kein EU-Mitgliedstaat – eine VIES-Abfrage gibt es dafür nicht. |
| `EU_LISTE_ALT` | Die hinterlegte Liste der EU-Mitgliedstaaten ist … Monate alt |

## Eine neue Prüfung

Eine neue Prüfung ist ein Befund mit Kennung in `Rule`, in einer Regelgruppe unter
`core/rules` neben ihrem gleichnamigen Test, geprüft am fertig gerechneten Ergebnis.
Tests fragen die Kennung, nicht den Wortlaut. Mehr unter [Architektur](Architektur).
