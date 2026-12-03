Dieses Wiki erklärt, wie man mit dem Rechnungsgenerator Rechnungen schreibt: aus
einer YAML-Datei je Rechnung und den Stammdaten des Rechnungsstellers entsteht eine
deutsche Rechnung als PDF/A-1b, auf Wunsch als E-Rechnung nach ZUGFeRD. Die Begriffe
sind die aus dem Glossar in
[`CONTEXT.md`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/CONTEXT.md);
Begründungen für Entscheidungen stehen in den
[ADRs](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/docs/adr).
Installation und den ersten Aufruf beschreibt das
[README](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/README.md).

Alle Beispiele sind erfunden. Sie stammen aus
[`src/test/resources`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/test/resources),
wo jede Datei unter Test steht; die Seiten zeigen Ausschnitte und verlinken die
vollständige Datei.

## Anwendung

- [Einrichten](Einrichten): die Wurzel `.rechnungsgenerator`, Stammdaten, Design,
  Logo und Akzentfarbe
- [Die Rechnungsdatei](Die-Rechnungsdatei): jedes Feld, die Positionen, Rabatt,
  Zahlungsziel, Skonto und die Rechnungsnummer
- [Rechnungsarten](Rechnungsarten): Rechnung, Teilrechnung, Abschlags- und
  Schlussrechnung, Storno
- [Steuern](Steuern): Steuerkategorien, mehrere Steuersätze, Reverse Charge, Ausfuhr
  und die Bestätigungsabfrage
- [Sprachen und Währungen](Sprachen-und-Währungen): englische Rechnungen,
  Fremdwährung und die Umrechnung der Umsatzsteuer
- [E-Rechnung](E-Rechnung): `--zugferd` und das Kommando `xml`
- [Designs](Designs): helsinki und prag
- [Eigene Designs](Eigene-Designs): anlegen, als ZIP weitergeben, prüfen; noch
  experimentell
- [Meldungen](Meldungen): was abbricht, was nur ein Hinweis ist, und die Kennungen der
  Prüfungen
- [Mit Claude Code](Mit-Claude-Code): der Skill `rechnung`

## Entwicklung

- [Architektur](Architektur): Pakete, Satz, Prüfung, Tests und Release
