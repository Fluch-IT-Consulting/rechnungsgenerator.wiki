Das Repository bringt einen Skill für [Claude Code](https://claude.com/claude-code) mit:
`rechnung`. Mit ihm reicht ein Satz wie „Mach die August-Rechnung für Beispiel
Software fertig, 86,5 Stunden Beratung“. Claude ermittelt die nächste freie Nummer,
holt Anschrift und Gewohnheiten des Kunden aus früheren Rechnungen, fragt nach dem, was
fehlt, schreibt die Rechnungsdatei und erzeugt das PDF. Gerechnet wird dabei nur vom
Generator: Claude schreibt die YAML, das Programm rechnet, prüft und setzt.

Code: [`.claude/skills/rechnung/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/.claude/skills/rechnung)
mit
[`SKILL.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/SKILL.md),
[`schlussrechnung.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/schlussrechnung.md)
und zwei Skripten in
[`scripts/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/.claude/skills/rechnung/scripts).

## Einrichten

Der Skill liegt im Repository und wirkt, wenn Claude Code in einem Klon davon läuft. Er
ruft das Programm aus `build/install/` auf, also einmal bauen:

```
git clone https://github.com/Fluch-IT-Consulting/rechnungsgenerator.git
cd rechnungsgenerator
./gradlew installDist
```

Die Skripte brauchen `python3` ab 3.9 mit PyYAML. Fehlt PyYAML, nennt das Skript den
Befehl, der bei dem Python geht, das gerade läuft.

Wo die Rechnungen liegen, steht nicht im Repository, sondern in der Umgebungsvariablen
`RECHNUNGEN_DIR`, am besten in `.claude/settings.local.json`, die git nicht
mitnimmt:

```json
{
  "env": {
    "RECHNUNGEN_DIR": "/Users/erika/Rechnungen"
  }
}
```

Das Verzeichnis ist eine [Wurzel](Einrichten) mit den Stammdaten, darunter liegen die
Rechnungen in `Outgoing/`:

```
$RECHNUNGEN_DIR/
  .rechnungsgenerator/
    stammdaten.yaml
    logo.tex
  Outgoing/
    Rechnung_R26-011-beispiel.yaml    ← Quelle
    Rechnung_R26-011-beispiel.pdf     ← Ergebnis
    2025/                             ← abgeschlossene Jahrgänge
```

## Was der Skill tut

1. **Die Nummer ermitteln**, mit
   [`naechste-nummer.py`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/scripts/naechste-nummer.py),
   nie durch Zählen. Das Skript durchsucht auch die Jahrgänge und liest das Feld
   `nummer` jeder YAML, damit keine Nummer doppelt vergeben wird. Es zählt im Schema
   `R{JJ}-{NNN}` und prüft das Ergebnis gegen `rechnungsnummer-muster` aus den
   Stammdaten.
2. **Die Angaben sammeln.** Anschrift, Sprache, Währung, Kundennummer und
   Ansprechpartner kommen aus der letzten Rechnung an denselben Kunden. Was sich nicht
   ableiten lässt, fragt Claude nach; erfunden wird nichts. Einen Umrechnungskurs nennt
   es nie aus dem Gedächtnis.
3. **Die YAML schreiben**, als `Outgoing/Rechnung_{Nummer}-{kunde}.yaml`.
4. **Das PDF erzeugen** mit `rechnungsgenerator erzeuge`, mit `--zugferd`, wenn eine
   E-Rechnung verlangt ist. Eine vorhandene Datei ersetzt Claude nur, wenn es sie in
   derselben Sitzung selbst erzeugt hat; eine verschickte Rechnung wird storniert,
   nicht überschrieben.
5. **Vorlegen**: das PDF zeigen und Nummer, Kunde, Zeitraum und Gesamtbetrag in einem
   Satz nennen, dazu jeden Hinweis des Generators.

## Abschläge und Schlussrechnung

Für eine Schlussrechnung sucht
[`offene-abschlaege.py`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/scripts/offene-abschlaege.py)
die Abschlagsrechnungen des Kunden, die noch in keiner Schlussrechnung abgesetzt sind:

```
offene-abschlaege.py "$RECHNUNGEN_DIR/Outgoing" "Beispiel Software GmbH"
```

Es nennt Nummer, Datum und Datei, keine Beträge, und meldet Widersprüche der Ablage:
einen Abschlag, den zwei Schlussrechnungen absetzen, einen stornierten, der trotzdem
abgesetzt wird, und eine Währung, die nicht passt. Stornos zählen in beide Richtungen
mit.

Den `abschlaege`-Block schreibt danach `rechnungsgenerator abschlaege`, nicht Claude
(ADR-0003). Den Tag der Vereinnahmung je Abschlag fragt Claude nach. Wie das im
Einzelnen läuft, steht unter [Rechnungsarten](Rechnungsarten#schlussrechnung).

## Was der Skill nicht kann

Diese Fälle spricht Claude an, statt etwas Falsches zu bauen:

- **Ein Nachlass auf die ganze Rechnung** (EN 16931 BG-20) oder ein Bonus: Rabatt gibt
  es nur auf der Position.
- **Eine Rechnungskorrektur**, die eine Rechnung teilweise berichtigt: Es gibt nur das
  Storno.
- **Die Überzahlung einer Schlussrechnung**: Ein negativer Restbetrag bricht ab.
- **Eine Teilvereinnahmung**: Der Block des Generators gilt nur für den vollen Betrag
  eines Abschlags.

## Unter Test

Die YAML-Beispiele des Skills und seine Skripte stehen unter Test: `SkillExamplesTest`
rechnet jedes Beispiel aus `SKILL.md` und `schlussrechnung.md` durch, und der Build ruft die Skripte auf. Wer den
Skill ändert, baut danach.
