Neben `helsinki` und `prag` kann eine Wurzel eigene Designs haben. Ein eigenes Design
entsteht als Kopie eines vorhandenen und gehört danach ganz dir: Es wächst nicht mit
seinem Vorbild mit.

> **Experimentell.** Eigene Designs stehen auf Vertrag 0. Jede neue Fassung des
> Programms darf sie brechen, ohne dass die Nummer steigt. Dann lehnt `erzeuge` das
> Design ab und nennt, was es nicht mehr kennt, etwa einen alten Schlüssel.

Code: die Kommandos in
[`design/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/design),
das Laden in
[`OwnDesigns`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/OwnDesigns.kt)
und
[`DesignFolder`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/pdf/render/DesignFolder.kt),
die Prüfung der Pflichtangaben in
[`pdf/sheet/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/pdf/sheet).
Die Entscheidungen stehen in ADR-0036.

## Anlegen

```bash
rechnungsgenerator design neu mein-design --von prag
```

Das legt `.rechnungsgenerator/designs/mein-design/` neben den Stammdaten an, als
Kopie von prag. Ohne `--von` ist helsinki das Vorbild; es kann auch ein eigenes
Design sein. Der Name besteht aus Kleinbuchstaben, Ziffern, `-` und `_`. Der Name
eines eingebauten Designs ist vergeben, und einen Ordner, den es schon gibt, ersetzt
das Kommando nicht.

Gewählt wird das Design wie die eingebauten, in den Stammdaten:

```yaml
design: mein-design
```

Heißt ein eigenes Design wie ein eingebautes, gilt das eingebaute. Das eigene wird
dann nicht geladen, und `erzeuge` und `design pruefen` warnen auf stderr.

## Was im Ordner liegt

```
.rechnungsgenerator/
  stammdaten.yaml
  designs/
    mein-design/
      design.yaml     das Manifest
      vorlage.tex     das Satzbild
      de-de.tex       je Sprache eine Sprachdatei
      en-gb.tex
      en-us.tex
      dateien/        optional: Schriften, TikZ-Fragmente
```

Die Vorlage füllt derselbe Renderer wie bei den eingebauten Designs, mit denselben
Werten und Makros. Was eine Vorlage braucht, steht unter
[Architektur](Architektur#ein-neues-design). Die Dateien unter `dateien/` liegen beim
Satz neben der Vorlage. `grundlage.sty`, `sprache.tex` und `logo.*` sind vergeben,
denn diese Namen belegt der Satz selbst, in jeder Schreibweise. Versteckte Dateien wie
eine `.DS_Store` bleiben draußen.

Das Manifest `design.yaml` sagt, was die Vorlage nicht verrät:

```yaml
vertrag: 0
sprachen: [de-DE, en-GB, en-US]
waehrungen: [EUR, USD]
pruefung:
  zahlungszielsatz-vor-schlusssatz: true
  woerter:
    de-DE:
      faelligkeit: Die Zahlung ist
      rabatt: Rabatt
      fortsetzung: Fortsetzung auf der nächsten Seite
      seitenzahl: Seite <<SEITE>> von <<SEITEN>>
      einzelpreis: Einzelpreis
```

- **`vertrag`** ist die Version des Vertrags, für die das Design geschrieben ist.
- **`sprachen`** nennt, wofür es eine Sprachdatei gibt. Eine Rechnung in einer
  anderen Sprache lehnt `erzeuge` ab.
- **`waehrungen`** nennt, wofür jede Sprachdatei ein Zeichen setzt. Eine Rechnung in
  einer anderen Währung lehnt `WAEHRUNG_NICHT_IM_DESIGN` ab.
- **`pruefung`** nennt die Beschriftungen, an denen die Prüfung erkennt, dass eine
  Pflichtangabe fehlt. Sie stehen so da, wie der Text aus dem PDF zurückkommt:
  Versalien als Versalien. Steht ein solches Wort in dem, was du selbst schreibst,
  etwa in einer Position oder der Einleitung, zählt es dort nicht.

## Zeigen

```bash
rechnungsgenerator design liste
```

zeigt die eingebauten Designs und die eigenen, je mit Sprachen und Währungen. Kann
ein eigenes nicht geladen werden, sagt seine Zeile warum, etwa ein Fehler im Manifest.

## Prüfen

Ein eigenes Design wird dreimal geprüft:

1. **Beim Laden**: Fehlt der Vorlage ein Makro oder ein Platzhalter, oder der
   Sprachdatei ein Wort, ist das ein Eingabefehler mit Datei und Zeile.
2. **Bei jedem `erzeuge`**: Das fertige PDF wird zurückgelesen und auf die
   Pflichtangaben dieser Rechnung geprüft. Fehlt eine, etwa weil die Vorlage sie
   weiß auf weiß setzt, kommt das PDF nicht ans Ziel, wie bei ungültigem PDF/A. Die
   Meldung nennt jede Lücke.
3. **Vollständig** mit

   ```bash
   rechnungsgenerator design pruefen mein-design
   ```

   Das setzt elf mitgelieferte Beispielrechnungen im Design, jede Rechnungsart, mit
   Skonto, über mehrere Seiten, je als PDF/A-1b und als E-Rechnung. Ein Beispiel
   ohne eigene Sprache setzt es in jeder Sprache des Designs, eines in einer
   Währung, die das Design nicht nennt, gar nicht. Dazu kommt je Sprache eine
   Zeichenprobe aller Währungen des Designs. Bei drei Sprachen dauert das einige
   Minuten. Rechnungssteller ist eine erfundene Firma. Je Blatt steht eine Zeile
   auf stdout, die Befunde stehen gesammelt auf stderr. Bricht LuaLaTeX schon am
   ersten Blatt einer Sprache ab, endet die Prüfung dort mit dieser einen Meldung.

LuaLaTeX läuft dabei ohne Shell-Escape: Eine Vorlage kann kein Programm aufrufen.

## Nach einem Update

Ändert eine neue Fassung, was ein Design voraussetzen darf, bleibt der Vertrag bei 0,
solange eigene Designs experimentell sind. `erzeuge` lehnt ein altes Design dann an
der Stelle ab, die es nicht mehr kennt: einen Schlüssel der `design.yaml` mit der
Datei, einen Platzhalter der Vorlage mit Datei und Zeile. Nachgezogen wird von Hand:
die Stelle anpassen, mit `design pruefen` prüfen. Steigt die Version eines Tages
doch, listet `erzeuge` dazu, was sich seither geändert hat, und `vertrag` wird
angehoben.
