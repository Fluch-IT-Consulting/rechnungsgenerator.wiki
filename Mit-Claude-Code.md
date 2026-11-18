Der Generator bringt einen Skill für [Claude Code](https://claude.com/claude-code) mit:
`rechnung`. Mit ihm reicht ein Satz wie „Mach die August-Rechnung für Beispiel
Software fertig, 86,5 Stunden Beratung“. Claude ermittelt die nächste freie Nummer,
holt Anschrift und Gewohnheiten des Kunden aus früheren Rechnungen, fragt nach dem, was
fehlt, schreibt die Rechnungsdatei und erzeugt das PDF. Gerechnet wird dabei nur vom
Generator: Claude schreibt die YAML, das Programm rechnet, prüft und setzt.

Code: [`.claude/skills/rechnung/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/.claude/skills/rechnung)
mit
[`SKILL.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/SKILL.md),
[`schlussrechnung.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/schlussrechnung.md),
[`logo.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/logo.md),
der Vorlage
[`rechnungsnummer-vergabe`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/rechnungsnummer-vergabe)
und zwei Skripten in
[`scripts/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/.claude/skills/rechnung/scripts);
das Kommando in [`skill/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/skill).

## Einrichten

Der Skill kommt mit dem Paket. Nach der [Installation](https://github.com/Fluch-IT-Consulting/rechnungsgenerator#installation)
über Homebrew hängt ihn ein Kommando bei Claude Code ein:

```
rechnungsgenerator skill installieren
```

Das legt `~/.claude/skills/rechnung` als Link auf den Skill im Paket an – unter
`CLAUDE_CONFIG_DIR`, wenn die Variable gesetzt ist. Danach kennt Claude Code den Skill
in jeder Sitzung, und eine neue Fassung kommt mit `brew upgrade` von selbst.

| Kommando | Was es tut |
|---|---|
| `skill installieren` | legt den Link an; wiederholbar. Liegt dort schon ein anderer Link oder ein Ordner, bricht es ab. |
| `skill status` | zeigt in einer Zeile, ob der Skill eingehängt ist und wohin der Link zeigt |
| `skill entfernen` | nimmt den Link weg; einen echten Ordner löscht es nie |

Vor `brew uninstall` kommt `rechnungsgenerator skill entfernen`, denn danach gibt es das
Kommando nicht mehr. Ist das vergessen, genügt `rm ~/.claude/skills/rechnung`.

Die Skripte brauchen `python3` ab 3.9 mit PyYAML. Fehlt PyYAML, nennt das Skript den
Befehl, der bei dem Python geht, das gerade läuft.

### Wo die Rechnungen liegen

Der Skill sucht die Ablage in dieser Reihenfolge:

1. in der Umgebungsvariablen `RECHNUNGEN_DIR`,
2. sonst in der [Wurzel](Einrichten) über dem Arbeitsverzeichnis. Wer Claude Code in
   seiner Ablage startet, braucht also keine Variable.
3. Findet er keines von beiden, fragt er nach.

Die Variable steht am besten unter `env` in `~/.claude/settings.json`:

```json
{
  "env": {
    "RECHNUNGEN_DIR": "/Users/erika/Rechnungen"
  }
}
```

Das Verzeichnis ist die Wurzel mit den Stammdaten, und in ihr liegen die Rechnungen:

```
$RECHNUNGEN_DIR/
  .rechnungsgenerator/
    stammdaten.yaml
    logo.tex
    rechnungsnummer-vergabe           ← nennt die nächste Nummer
  Rechnung_R26-011-beispiel.yaml      ← Quelle
  Rechnung_R26-011-beispiel.pdf       ← Ergebnis
```

Wer Rechnungen in Unterordner wegsortiert, etwa nach Jahrgängen, kann das tun: Die
Skripte durchsuchen sie mit.

### Im Klon des Repositorys

Für die Arbeit am Skill selbst: Claude Code findet ihn auch in einem Klon, unter
`.claude/skills/rechnung/`. Mit `rechnungsgenerator` ist dort das Programm aus
`build/install/` gemeint, also einmal bauen:

```
git clone https://github.com/Fluch-IT-Consulting/rechnungsgenerator.git
cd rechnungsgenerator
./gradlew installDist
```

Ein benutzerweit eingehängter Skill verdrängt den gleichnamigen im Klon. Wer am Skill
arbeitet, ruft vorher `rechnungsgenerator skill entfernen`.

## Was der Skill tut

1. **Die Nummer ermitteln**, mit
   [`naechste-nummer.py`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/scripts/naechste-nummer.py),
   nie durch Zählen. Die Nummer nennt das Vergabeskript der Ablage; wie, steht unten
   unter [Die Rechnungsnummer](#die-rechnungsnummer).
2. **Die Angaben sammeln.** Anschrift, Sprache, Währung, Kundennummer und
   Ansprechpartner kommen aus der letzten Rechnung an denselben Kunden. Was sich nicht
   ableiten lässt, fragt Claude nach; erfunden wird nichts. Einen Umrechnungskurs nennt
   es nie aus dem Gedächtnis.
3. **Die YAML schreiben**, als `Rechnung_{Nummer}-{kunde}.yaml` in der Wurzel. Zeichen,
   die in einem Dateinamen stören, werden dabei zu Bindestrichen: Aus `2026/0042` wird
   `Rechnung_2026-0042-beispiel.yaml`. Im Feld `nummer` steht die Nummer unverändert.
4. **Das PDF erzeugen** mit `rechnungsgenerator erzeuge`, mit `--zugferd`, wenn eine
   E-Rechnung verlangt ist. Eine vorhandene Datei ersetzt Claude nur, wenn es sie in
   derselben Sitzung selbst erzeugt hat; eine verschickte Rechnung wird storniert,
   nicht überschrieben.
5. **Vorlegen**: das PDF zeigen und Nummer, Kunde, Zeitraum und Gesamtbetrag in einem
   Satz nennen, dazu jeden Hinweis des Generators.

## Die Rechnungsnummer

Wie die eigenen Nummern aussehen, weiß nur ein kleines Programm in der Ablage, das
**Vergabeskript** `.rechnungsgenerator/rechnungsnummer-vergabe` (ADR-0031). Es bekommt
die belegten Nummern und das Rechnungsdatum und nennt die nächste:

```
printf 'R26-011\nR26-012\n' | .rechnungsgenerator/rechnungsnummer-vergabe 2026-11-16
R26-013
```

`naechste-nummer.py` sammelt dafür das Feld `nummer` aus jeder YAML der Ablage, auch in
Unterordnern; Dateinamen zählen nicht. Bevor es eine Nummer ausgibt, prüft es, dass sie
nicht schon belegt ist und zu `rechnungsnummer-muster` aus den Stammdaten passt.

### Das Vergabeskript einrichten

Fehlt es, bricht `naechste-nummer.py` ab und nennt die Vorlage. Das gilt auch für eine
Ablage, die schon Rechnungen hat, einmal nach dem Upgrade auf die Fassung mit dieser
Vergabe. Claude richtet es dann im Gespräch ein: Es fragt, wie die Nummern aussehen,
kopiert die Vorlage aus dem Skill und trägt zwei Zeilen ein.

| Nummer | `NUMMERNKREIS` | `FORMAT` |
|---|---|---|
| `R26-012` | `r"R%y-(\d{3})"` | `"R%y-{:03d}"` |
| `2026-0042` | `r"%Y-(\d{4})"` | `"%Y-{:04d}"` |
| `2026-07-002` | `r"%Y-%m-(\d{3})"` | `"%Y-%m-{:03d}"` |
| `RE-1042` | `r"RE-(\d{4})"` | `"RE-{:04d}"` |
| `0008/2026` | `r"(\d{4})/%Y"` | `"{:04d}/%Y"` |

`%y`, `%Y` und `%m` stehen für Jahr und Monat des Rechnungsdatums und bestimmen damit
den Nummernkreis. Die Klammer in `NUMMERNKREIS` ist der Zähler; vergeben wird der
höchste plus eins, Lücken bleiben. Widersprechen sich die zwei Zeilen oder ist der
Nummernkreis voll, etwa nach `R26-999`, bricht die Vorlage ab. Ohne Claude Code geht
dasselbe mit `cp` und einem Editor:

```
cp ~/.claude/skills/rechnung/rechnungsnummer-vergabe "$RECHNUNGEN_DIR/.rechnungsgenerator/"
```

Ein `rechnungsnummer-muster` für die Stammdaten schlägt Claude gleich mit vor und trägt
es erst nach einem Ja ein. Die Kopie in der Ablage ändert kein Upgrade.

Wer seine Nummern aus einem anderen Programm bezieht, schreibt sein eigenes
Vergabeskript, in jeder Sprache: ausführbar, die belegten Nummern auf stdin, das
Rechnungsdatum als `JJJJ-MM-TT` im Argument, die Nummer als einzige Zeile auf stdout.
Derselbe Aufruf muss dieselbe Nummer ergeben.

### Die erste Nummer eines Nummernkreises

Gibt es im Nummernkreis des Rechnungsdatums noch keine YAML-Rechnung, ist die Nummer
nur ein **Vorschlag**: `naechste-nummer.py` nennt ihn und endet mit dem Code 3. Dort
können Rechnungen aus der Zeit vor dem Generator liegen, die es nicht sieht. Claude
fragt deshalb, ob es in diesem Jahr (oder Monat) schon Rechnungen aus einem anderen
Programm gibt, und nimmt die Nummer erst mit der Antwort:

```
naechste-nummer.py "$RECHNUNGEN_DIR" --rechnungsdatum 2027-01-11
Im Nummernkreis dieses Datums gibt es noch keine Rechnung. Vorschlag: R27-001

naechste-nummer.py "$RECHNUNGEN_DIR" --rechnungsdatum 2027-01-11 --rechnungsnummer R27-001
R27-001
```

Das kommt einmal je Nummernkreis vor: am Jahresanfang, bei einer rückdatierten Rechnung
und bei der ersten Rechnung überhaupt. Danach zählt die Vergabe von der bestätigten
Nummer aus weiter.

## Abschläge und Schlussrechnung

Für eine Schlussrechnung sucht
[`offene-abschlaege.py`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/scripts/offene-abschlaege.py)
die Abschlagsrechnungen des Kunden, die noch in keiner Schlussrechnung abgesetzt sind:

```
offene-abschlaege.py "$RECHNUNGEN_DIR" "Beispiel Software GmbH"
```

Es nennt Nummer, Datum und Datei, keine Beträge, und meldet Widersprüche der Ablage:
einen Abschlag, den zwei Schlussrechnungen absetzen, einen stornierten, der trotzdem
abgesetzt wird, und eine Währung, die nicht passt. Stornos zählen in beide Richtungen
mit.

Den `abschlaege`-Block schreibt danach `rechnungsgenerator abschlaege`, nicht Claude
(ADR-0003). Den Tag der Vereinnahmung je Abschlag fragt Claude nach. Wie das im
Einzelnen läuft, steht unter [Rechnungsarten](Rechnungsarten#schlussrechnung).

## Ein Logo aus einem Bild

Ein Logo ist eine TikZ-Zeichnung, keine Bilddatei (siehe [Einrichten](Einrichten#logo)).
Gibt man Claude ein Bild des Logos, eine PNG-, PDF- oder SVG-Datei oder einen
Screenshot, zeichnet es das Logo in TikZ nach; wie, steht in
[`logo.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/.claude/skills/rechnung/logo.md).
Aus einer SVG übernimmt es die Pfade unmittelbar.

Geprüft wird mit einer Kopie der Stammdaten: Claude setzt eine vorhandene Rechnung
in ein temporäres Verzeichnis und zeigt die erste Seite. Erst mit Zustimmung kommt
das Logo nach `.rechnungsgenerator/` und in die Stammdaten. Eine Nachzeichnung bleibt
eine Annäherung, etwa wenn es die Schrift des Logos in TeX Live nicht gibt; das sagt
Claude dazu.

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
rechnet jedes Beispiel aus `SKILL.md` und `schlussrechnung.md` durch, `ToolchainIntegrationTest`
setzt das Beispiellogo aus `logo.md` in jedem Design, und der Build ruft die Skripte auf. Wer den
Skill ändert, baut danach.
