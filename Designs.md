Ein Design ist das Satzbild der Rechnung. Es gibt zwei, `helsinki` und `prag`. Die
Stammdaten wählen eines für alle Rechnungen ihrer Wurzel, und eine Rechnungsdatei kann
[davon abweichen](#ein-anderes-design-für-einen-kunden). Daneben kann eine Wurzel
[eigene Designs](Eigene-Designs) haben, noch experimentell.

```yaml
design: prag
```

Ohne Eintrag gilt `helsinki`. Beide Designs setzen dieselben Pflichtangaben, jede
[Rechnungsart](Rechnungsarten) und jede [Sprache](Sprachen-und-Währungen); sie
unterscheiden sich darin, wo etwas steht und wie es aussieht, nicht darin, was dasteht.

Code: je Design ein Ordner in
[`designs/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/resources/designs)
mit `design.yaml` (Sprachen und die Wörter, an denen die Pflichtangaben-Prüfung
Lücken erkennt), `vorlage.tex` und je Sprache einer Sprachdatei,
gefüllt vom Renderer in
[`pdf/render/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/pdf/render);
welches gilt, entscheidet `OwnDesigns.chosen` in
[`core/model/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/core/model).
Die Entscheidungen stehen in ADR-0050 (Designs), ADR-0046 (Logo), ADR-0039
(Folgeseiten), ADR-0040 (Protokoll des Satzes), ADR-0022 (Grundlage) und ADR-0024
(Akzentfarbe).

## Nebeneinander

Dieselbe Rechnung,
[`rechnung.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/rechnung.yaml),
mit dem Beispiellogo aus [Einrichten](Einrichten#logo). Für helsinki stehen seine
vier Farben in den Tönen der Akzentfarbe `8D313A`: `4A1A20`, `C9606B`, `8D313A` und
`6B2229` statt der Blautöne. Die Farben eines Logos wählt die Logodatei, nicht das
Design.

<table>
<tr>
<th>helsinki</th>
<th>prag</th>
</tr>
<tr>
<td><img src="images/design-helsinki.png" alt="Rechnung R26-042 im Design helsinki mit Logo" width="400"></td>
<td><img src="images/design-prag.png" alt="Rechnung R26-042 im Design prag mit Logo" width="400"></td>
</tr>
</table>

| | helsinki | prag |
|---|---|---|
| Schrift | TeX Gyre Heros, 11 pt | Fira Sans, 10 pt |
| Kopf | Absender oben rechts, Rechnungsnummer und Datum in einem farbigen Balken | „Rechnung“ als Titel oben rechts, darunter Nummer, Datum und Zeitraum als Liste |
| Positionen | ohne Gitter und ohne Nummer, die Einheit hinter der Menge | als Tabelle mit Linien, Positionsnummer und eigener Spalte für die Einheit |
| Zahlungsziel | als Datum im Kopf: „Zahlbar ohne Abzug bis …“ | als Satz unter den Summen: „… 14 Tage nach Rechnungsdatum fällig“ |
| Gruß | Gruß und Name unter dem Schlusssatz | nur der Schlusssatz |
| Bankverbindung | als eigener Block und in der Fußzeile | in der dreispaltigen Fußzeile |
| Akzentfarbe | der Titelbalken, wählbar | keine |
| Logo | oben links, nur auf der ersten Seite | ebenso |

Wie ein eigenes Design aussehen kann, zeigt
[havana](Eigene-Designs#zum-ausprobieren-havana): eine Kopie von helsinki,
schwarz-weiß in einer Schreibmaschinenschrift. Es ist nicht eingebaut, sondern liegt
als ZIP zum Herunterladen bei den eigenen Designs. Hier dieselbe Rechnung darin, mit
den Stammdaten aus den Tests und deshalb ohne Logo:

<p align="center"><img src="images/design-havana.png" alt="Rechnung R26-042 im eigenen Design havana" width="400"></p>

## Ein anderes Design für einen Kunden

Soll ein Kunde dauerhaft anders aussehen als die übrigen, nennt seine Rechnungsdatei
das Design, oben neben `sprache` und `waehrung`:

```yaml
design: helsinki
```

Ohne den Schlüssel gilt das Design der Stammdaten. Die Wahl steht in der Datei und
bleibt mit ihr liegen; einen Schalter an `erzeuge` gibt es nicht. Ein eigenes Design
wählt die Rechnungsdatei genauso. Akzentfarbe und Logo bleiben in den Stammdaten und
gelten für jedes Design.

Ein unbekannter Name bricht ab und nennt die Datei, in der er steht: die
Rechnungsdatei oder die Stammdaten. Ein unbrauchbares Design in den Stammdaten stört
eine Rechnung nicht, die ein anderes wählt, und `abschlaege` liest gar keines.

## Akzentfarbe und Logo

helsinki färbt den Titelbalken, ohne Eintrag in `8D313A`. Eine andere Farbe steht als
sechs Hexadezimalziffern in den Stammdaten, ohne `#`:

```yaml
akzentfarbe: 31AE34
```

Ein Logo setzen beide Designs, in derselben Grundhöhe von 12 mm. Ein Faktor, der für
das eine Design gewählt ist, passt so auch im anderen. Wie eine Logodatei aussieht,
steht unter [Einrichten](Einrichten#logo).

## Mehrere Seiten

Passen die Positionen nicht auf eine Seite, bricht die Tabelle um. Was dann gilt, gilt
für beide Designs (ADR-0039):

- **Folgeseiten** tragen einen kurzen Kopf mit Rechnungsnummer, Datum und
  „Seite 2 von 3“, keinen vollen Briefkopf.
- **Der Fuß** mit Anschrift, Registergericht, USt-IdNr. und Bankverbindung steht auf
  jeder Seite. Eine Seite 2, die jemand allein in der Hand hält, gehört so erkennbar
  zu einer Rechnung und einem Rechnungssteller.
- **Der Spaltenkopf** der Positionen wiederholt sich auf jeder Seite, und am
  Seitenende steht „Fortsetzung auf der nächsten Seite“, kein Übertrag.
- **Der Summenblock** hängt an den letzten Positionen und steht nie allein auf einer
  Seite.

Ein Beispiel mit 40 Positionen:
[`viele-positionen.yaml`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/test/resources/viele-positionen.yaml).

## Wenn der Satz etwas meldet

Steht etwas über den Rand seiner Zeile oder Spalte, etwa ein sehr langes Wort in der
Bezeichnung, folgt dem Ergebnis ein Hinweis mit der Fundstelle aus dem Protokoll von
LuaLaTeX. Ebenso, wenn LuaLaTeX nach drei Läufen noch einen weiteren verlangt. Das PDF
ist dann gültig und vollständig, und der Exitcode bleibt 0, aber vor dem Versand gehört
es angesehen.

Fehlt dagegen Inhalt, weil eine Seite mehr trägt, als das Blatt fasst, oder weil die
Schrift des Designs ein Zeichen nicht hat, bricht der Satz mit Exitcode 1 ab (ADR-0040).

## Ein neues Design

Ein Design ist eine Vorlage, die derselbe Renderer füllt: Der Renderer liefert Werte
und Makroaufrufe, das Satzbild steht in der Vorlage. Was ein neues Design braucht,
steht unter [Architektur](Architektur#ein-neues-design).
