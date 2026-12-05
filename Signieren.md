Nennen die Stammdaten einen Schlüssel, trägt jede Rechnung eine elektronische Signatur,
mit und ohne `--zugferd`. Ein Empfänger, der sie prüft, sieht, ob die Rechnung seit dem
Signieren unverändert ist, und mit einem Zertifikat, dem er vertraut, von wem sie
stammt. Eine abgefangene Rechnung mit ausgetauschter IBAN fällt so auf (ADR-0051).

Code: [`toolchain/signing/`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/tree/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/toolchain/signing)
mit
[`SigningKey`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/toolchain/signing/SigningKey.kt)
und
[`PdfSigner`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/toolchain/signing/PdfSigner.kt),
der Ablauf in
[`GenerateCommand`](https://github.com/Fluch-IT-Consulting/rechnungsgenerator/blob/main/src/main/kotlin/de/fluchitconsulting/rechnungsgenerator/generate/GenerateCommand.kt).

> **Noch Unterbau.** Mit einem selbst ausgestellten Zertifikat, wie es unten entsteht,
> geht keine Rechnung an Kunden. Ein Reader zeigt dann „Identität unbekannt“, und das
> sagt einem Kunden ohne Vorwissen nichts. Ein Zertifikat aus Adobes Vertrauensliste
> (AATL) oder ein qualifiziertes Siegel kommt später; signiert wird dann genauso.

## Den Schlüssel anlegen

Der Schlüssel ist eine PKCS#12-Datei mit genau einem Schlüssel samt Zertifikat, RSA
oder EC. `keytool` aus dem JDK legt eine an, am besten gleich neben den Stammdaten:

```
cd ~/Rechnungen/.rechnungsgenerator
keytool -genkeypair -alias rechnung -keyalg RSA -keysize 3072 -sigalg SHA256withRSA \
  -dname "CN=Musterfirma GmbH, O=Musterfirma GmbH, C=DE" -validity 1095 \
  -storetype PKCS12 -keystore signatur.p12
```

Unter `-dname` steht die eigene Firma; das ist der Name, den ein Reader als
Unterzeichner zeigt. `keytool` fragt nach einem Passwort, das für Datei und Schlüssel
gilt. Das Zertifikat gilt drei Jahre; danach bricht `erzeuge` ab, und ein neuer
Schlüssel muss her.

## In den Stammdaten

```yaml
signatur: signatur.p12
```

Ein relativer Pfad gilt ab dem Ordner der Stammdaten, wie beim [Logo](Einrichten#logo):

```
Rechnungen/
  .rechnungsgenerator/
    stammdaten.yaml
    signatur.p12
```

Ohne den Eintrag wird nicht signiert, und alles bleibt wie zuvor. Einen Schalter gibt
es nicht: Ob signiert wird, entscheidet der Eintrag einmal für jede Rechnung.

## Das Passwort

Das Passwort steht in der Umgebungsvariablen `RECHNUNGSGENERATOR_SIGNATUR_PASSWORT`,
nie in den Stammdaten. Eine Abfrage am Terminal gibt es nicht, damit `erzeuge` auch
ohne Terminal läuft, etwa aus Claude Code.

**Im Terminal** genügt es, die Variable vor dem Aufruf zu setzen:

```
export RECHNUNGSGENERATOR_SIGNATUR_PASSWORT='…'
rechnungsgenerator erzeuge 2026/R26-009.yaml
```

**Für den Skill in Claude Code** steht sie wie `RECHNUNGEN_DIR` unter `env` in
`~/.claude/settings.json` (siehe [Mit Claude Code](Mit-Claude-Code#wo-die-rechnungen-liegen)):

```json
{
  "env": {
    "RECHNUNGEN_DIR": "/Users/erika/Rechnungen",
    "RECHNUNGSGENERATOR_SIGNATUR_PASSWORT": "…"
  }
}
```

Dort steht das Passwort im Klartext; die Datei sollte nur der eigene Benutzer lesen
können (`chmod 600 ~/.claude/settings.json`). Wer Claude Code im Terminal startet, kann
die Variable stattdessen in der Shell setzen, etwa aus dem Schlüsselbund von macOS:

```
security add-generic-password -a "$USER" -s rechnungsgenerator-signatur -w
export RECHNUNGSGENERATOR_SIGNATUR_PASSWORT="$(security find-generic-password -a "$USER" -s rechnungsgenerator-signatur -w)"
```

Die erste Zeile legt das Passwort einmal ab und fragt danach; die zweite gehört in
`~/.zshrc`. Fehlt die Variable, sagt der Skill, welche es ist. Nach dem Passwort fragt
er nie.

`abschlaege`, `design pruefen` und `xml` signieren nicht und brauchen kein Passwort,
auch mit `signatur` in den Stammdaten.

## Was erzeuge tut

1. Gleich nach den Stammdaten öffnet es den Schlüssel. Was daran scheitert, bricht vor
   dem Satz ab: Die Datei oder die Variable fehlt, das Passwort passt nicht, die Datei
   enthält keinen oder mehr als einen Schlüssel, das Zertifikat ist abgelaufen oder
   noch nicht gültig, oder der Schlüssel ist weder RSA noch EC.
2. Gesetzt und geprüft wird wie immer: PDF/A und Pflichtangaben.
3. Erst dann hängt es die Signatur an, unsichtbar und als Update hinter dem fertigen
   PDF.
4. Das signierte PDF prüft es noch einmal auf PDF/A, mit demselben Prüfer wie vorher.
   Ein ungültiges kommt nicht ans Ziel.

Die Ausgabe nennt danach das Zertifikat, ein selbst ausgestelltes mit einem Hinweis:

```
2026/R26-009.pdf
PDF/A-1b: gültig
Signiert mit dem Zertifikat CN=Musterfirma GmbH, O=Musterfirma GmbH, C=DE, gültig bis 04.12.2029.
Hinweis: Das Zertifikat ist selbst ausgestellt. Ein Reader zeigt, dass die Rechnung unverändert ist, kann aber nicht bestätigen, von wem sie stammt.
```

Ein Abbruch nennt Stammdaten und Datei, etwa ohne die Variable:

```
Die Stammdaten /Users/erika/Rechnungen/.rechnungsgenerator/stammdaten.yaml nennen unter signatur die Datei /Users/erika/Rechnungen/.rechnungsgenerator/signatur.p12. Ihr Passwort steht in der Umgebungsvariablen RECHNUNGSGENERATOR_SIGNATUR_PASSWORT, und die ist nicht gesetzt.
```

## Was ein Empfänger sieht

Auf der Seite selbst steht nichts, die Signatur ist unsichtbar. Was sie sagt, zeigt nur
ein Programm, das sie prüft. Gemessen am 5.12.2026 mit einem Zertifikat aus `keytool`:

- **Adobe Acrobat Reader** zeigt den Stand im Unterschriftenfenster. Bei einer
  unveränderten Rechnung: „Signature validity is unknown“, das Dokument sei seit dem
  Signieren nicht geändert, die Identität des Unterzeichners unbekannt, weil das
  Zertifikat nicht unter den vertrauenswürdigen steht. Ist nach dem Signieren auch nur
  ein Byte geändert: „Signature is invalid: Document has been altered or corrupted
  since it was signed“.
- **Die macOS-Vorschau** zeigt nichts zur Signatur, weder bei einer gültigen noch bei
  einer veränderten Rechnung.
- **Im Terminal** prüft `pdfsig` aus poppler:

  ```
  pdfsig 2026/R26-009.pdf
  ```

  Es meldet „Signature is Valid“ und für ein selbst ausgestelltes Zertifikat
  „Certificate issuer is unknown“.

Die Signatur schützt also nur einen Empfänger, der sie prüft und weiß, dass er eine
erwarten darf. Wie ein Kunde das erfährt, ist noch offen.

## Was die Signatur ist und was nicht

- **Die Form** ist das PAdES-Basisprofil B-B: `ETSI.CAdES.detached`, SHA-256, ohne
  Zeitstempel. Den Zeitpunkt nimmt der Generator von der Uhr des Rechners; ein Reader
  sagt das auch so.
- **Das PDF davor bleibt Byte für Byte dasselbe.** Die Signatur hängt ein Update an
  das fertige PDF an, und dieselbe Rechnungsdatei ergibt weiter dasselbe PDF davor.
  Nur das Update ändert sich von Lauf zu Lauf. Die Datei wird dadurch rund 20 KB
  größer.
- **Keine Pflichtangabe.** Die Signatur steht nicht auf dem Blatt und ändert das XML
  einer E-Rechnung nicht.
- **Noch nicht:** ein Zertifikat aus der AATL, ein qualifiziertes Siegel, ein Token
  oder ein Fernsignaturdienst, ein Zeitstempel, eine sichtbare Signatur.
