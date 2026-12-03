Neben `helsinki` und `prag` kann eine Wurzel eigene Designs haben. Ein eigenes Design
entsteht als Kopie eines vorhandenen und gehört danach ganz dir: Es wächst nicht mit
seinem Vorbild mit.

> **Experimentell.** Eigene Designs stehen auf Vertrag 0. Jede neue Fassung des
> Programms darf sie brechen, ohne dass die Nummer steigt. Dann lehnt `erzeuge` das
> Design ab und nennt, was es nicht mehr kennt, etwa einen alten Schlüssel.

Code: die Kommandos in
[`design/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/design),
das Laden in
[`OwnDesigns`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/OwnDesigns.kt),
[`DesignZip`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model/DesignZip.kt)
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
das Kommando nicht. Neben einem [ZIP](#als-zip-weitergeben) gleichen Namens legt es
keinen an.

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

## Als ZIP weitergeben

Ein eigenes Design lässt sich als eine Datei weitergeben, als ZIP. Wer es bekommt,
legt es unter `.rechnungsgenerator/designs/mein-design.zip` ab und wählt es wie einen
Ordner mit `design: mein-design`. Auspacken muss er es nicht: `erzeuge` liest es bei
jeder Rechnung direkt aus dem ZIP und prüft es wie einen Ordner.

Packen geht im Finder mit „Komprimieren“ auf dem Ordner des Designs, oder mit

```bash
cd .rechnungsgenerator/designs && zip -r ~/mein-design.zip mein-design
```

Das ZIP gehört nicht neben seinen Ordner: Liegen Ordner und ZIP gleichen Namens in
`designs/`, lehnt `erzeuge` das Design ab, bis eines von beiden weg ist. Der Finder
legt das ZIP genau dorthin; schieb es heraus, bevor du die nächste Rechnung erzeugst.

Im ZIP liegen die Dateien des Designs in der Wurzel oder in genau einem Ordner, der
heißt wie das ZIP; so packen Finder und `zip -r`. `__MACOSX/` und versteckte Einträge
bleiben draußen. Eine Meldung nennt eine Datei im ZIP so:

```
…/.rechnungsgenerator/designs/mein-design.zip: vorlage.tex, Zeile 12: …
```

Abgelehnt wird ein ZIP mit einem Eintrag, der hinauszeigt (`..` oder ein absoluter
Pfad), mit einem symbolischen Link, mit einem verschlüsselten Eintrag oder mit mehr
als 50 MB ausgepackt.

Ändern lässt sich ein Design im ZIP nicht an Ort und Stelle.
`design neu mein-design-2 --von mein-design` macht daraus einen Ordner, ohne
`__MACOSX/` und den Ordner auf oberster Ebene.

### Zum Ausprobieren: havana

[`havana.zip`](https://raw.githubusercontent.com/wiki/Fluch-IT-Consulting/rechnungsgenerator/dateien/havana.zip)
ist ein eigenes Design, entstanden als Kopie von helsinki: schlicht, schwarz-weiß,
in der Schreibmaschinenschrift TeX Gyre Cursor, die TeX Live mitbringt. Es spricht
Deutsch, britisches und amerikanisches Englisch und setzt jede Währung. So sieht
[`rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung.yaml)
darin aus, mit den Stammdaten aus den Tests:

<p align="center"><img src="images/design-havana.png" alt="Rechnung R26-042 im Design havana" width="400"></p>

Leg es unter `.rechnungsgenerator/designs/havana.zip` ab und wähle es mit
`design: havana`, in den Stammdaten für alle Rechnungen oder in einer einzelnen
Rechnungsdatei. `design liste` zeigt es dann neben helsinki und prag, und
`design neu mein-design --von havana` macht daraus einen Ordner zum Weiterbauen.

Geprüft ist es mit `design pruefen` unter 0.14.0. Eine spätere Fassung kann es
ablehnen, siehe oben: Eigene Designs sind experimentell.

## Zeigen

```bash
rechnungsgenerator design liste
```

zeigt die eingebauten Designs und die eigenen, je mit Sprachen und Währungen. Hinter
einem Design im ZIP steht seine Datei, etwa `(mein-design.zip)`. Kann ein eigenes
nicht geladen werden, sagt seine Zeile warum, etwa ein Fehler im Manifest oder Ordner
und ZIP gleichen Namens.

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
