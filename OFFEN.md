# KI-KA – offene Punkte und Ideen

Stand: 17.12.2026 (Version 10.8.3)

## Geplant

1. **Abgleich-Liste aufräumen**
   - Einträge an die Arbeit binden statt an „Sitzung + Nummer“, damit beim erneuten Öffnen keine doppelten Einträge entstehen.
   - Liste der erfassten Arbeiten anzeigen.

2. **Abgleich KI ↔ du mit Anleitung und Foto-Upload**
   - Untertitel: Hier werden Rückschlüsse auf deinen Korrekturstil, deine Anmerkungen und deine Punktevergabe für das persönliche Korrekturprofil gezogen.
   - Anleitung: 2–3 Arbeiten zuerst von Hand korrigieren, ohne das KI-Ergebnis zu kennen, dann Fotos hochladen.
   - KI-KA vergleicht sie mit der KI-Korrektur und schlägt Ergänzungen für das Profil vor.

## Später durchdenken

3. **Abschrift auslagern, um Kosten zu sparen (und ggf. Datenschutz zu vereinfachen)**
   - Idee: Die Texterkennung übernimmt ein anderes Programm, KI-KA arbeitet nur mit dem Text weiter.
   - Möglicher erster Schritt: Option „Abschrift selbst einfügen“ je Seite, ohne KI-Aufruf, z. B. aus Apple Live Text. Die Lage der Zeilen im Foto bestimmt KI-KA weiter lokal.
   - Kandidaten:
     - Apple Live Text: lokal, kostenlos; Qualität bei Schülerhandschrift unklar, verbessert evtl. Fehler still.
     - Transkribus: zeilengetreu und buchstabengetreu, in der Cloud, kostet Guthaben; Durchgestrichenes wohl nicht automatisch.
     - eScriptorium/Kraken: lokal, frei; Einrichtung und Training aufwendig, am iPad kaum praktikabel.
     - günstigeres KI-Modell für die Abschrift innerhalb von KI-KA.
   - Datenschutz: Lokal bleiben Fotos, Handschrift und Namensfelder auf dem Gerät. Der Schülertext geht für Sprache und Inhalt weiter an die KI.
   - Offene Fragen: Reicht die Qualität für Zeilentreue, Durchgestrichenes und buchstabengetreue Fehler? Wie hoch ist der Kostenanteil der Abschrift wirklich?
   - Vorgehen: Vergleich an 2–3 echten Arbeiten.

4. **Batch-Verarbeitung (−50 % Listenpreis) – probiert am 17.12.2026, vorerst zurückgestellt**
   - Probiert: Konzept mit getestetem Kern (`BATCH-KONZEPT.md`), Kostenvergleich aus echten Daten (rund 0,35 € weniger je Arbeit) und Mini-Test aus Safari.
   - Ergebnis: Anthropic sperrt die Batch-Schnittstelle für Aufrufe aus dem Browser, also für KI-KA. Für Programme außerhalb des Browsers ist sie offen. OpenAI lässt den Browser zu, braucht aber einen Modellwechsel und hat lange Wartezeiten (1 Mini-Anfrage > 1 Stunde, ein Klassensatz etwa 6 Runden nacheinander).
   - Mögliche Wege mit Claude: Hilfsprogramm auf dem Mac, Auftragsdateien von Hand (6 Runden je Klassensatz), eigener Server, Apple Kurzbefehle als Brücke. Alle mit spürbarem Mehraufwand.
   - Wieder aufgreifen, wenn Anthropic den Browser-Zugriff erlaubt oder die Ersparnis deutlich größer wird. Der getestete Kern ist dann sofort verwendbar.

## Praxistest mit echten Arbeiten

5. Erst damit lassen sich Korrekturqualität und Kosten belegen. Neu zu prüfen:
   - Lesehilfe aus Aufgabe und Material
   - strengere Regeln für Lesart-Vorschläge
   - Maßstab für „z. B.“, „etwa“, „u. a.“
   - „V“ nur für fehlende Wörter, fehlende Aspekte als „hier vielleicht auch: …“
   - Genderhinweise nur bei offenen Gruppen
