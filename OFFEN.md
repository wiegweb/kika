# KI-KA – offene Punkte und Ideen

Stand: 17.12.2026 (Version 10.8.2)

## Geplant

1. **Abgleich-Liste aufräumen**
   - Einträge an die Arbeit binden statt an „Sitzung + Nummer“, damit beim erneuten Öffnen keine doppelten Einträge entstehen.
   - Liste der erfassten Arbeiten anzeigen.

2. **Abgleich KI ↔ du mit Anleitung und Foto-Upload**
   - Untertitel: Hier werden Rückschlüsse auf deinen Korrekturstil, deine Anmerkungen und deine Punktevergabe für das persönliche Korrekturprofil gezogen.
   - Anleitung: 2–3 Arbeiten zuerst von Hand korrigieren, ohne das KI-Ergebnis zu kennen, dann Fotos hochladen.
   - KI-KA vergleicht sie mit der KI-Korrektur und schlägt Ergänzungen für das Profil vor.

3. **Batch-Verarbeitung im Korrekturstapel (−50 % Listenpreis, langsamer)**
   - **Stand 17.12.2026: Mit Claude nicht machbar.** Anthropic sperrt die Batch-Schnittstelle für Aufrufe aus dem Browser (Mini-Test und Nachprüfung, siehe `BATCH-KONZEPT.md`). Ginge nur über einen eigenen Server – passt nicht zu KI-KA. Mit OpenAI wäre es technisch möglich (noch nicht vollständig geprüft).
   - Konzept mit Begründung, Sicherungen, getestetem Kern und Prüfauftrag: `BATCH-KONZEPT.md` (Version 2, nach Zweitprüfung). Am Code von KI-KA ist noch nichts geändert.
   - Vor dem Bau, in dieser Reihenfolge: (1) Kostenvergleich aus den eigenen Nutzungsdaten (nur Rechnung, entscheidet, ob es sich lohnt): **seit 10.8 in „Bisherige Kosten“ → „Rechenbeispiel: als Batch“, jetzt mit echten Arbeiten ansehen**, (2) Mini-Test (unter 1 Cent, nur mit Freigabe), ob die Batch-Endpunkte im Browser erreichbar sind. Die Testseite `batchtest.html` ist gebaut und offline geprüft; sie wird nur für den Test veröffentlicht und danach wieder entfernt.
   - Etwa 6 Runden je Durchgang, KI-KA muss dafür geöffnet bleiben. Die tatsächliche Ersparnis erst nach Vergleich mit echten Arbeiten.

## Später durchdenken

4. **Abschrift auslagern, um Kosten zu sparen (und ggf. Datenschutz zu vereinfachen)**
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

## Praxistest mit echten Arbeiten

5. Erst damit lassen sich Korrekturqualität und Kosten belegen. Neu zu prüfen:
   - Lesehilfe aus Aufgabe und Material
   - strengere Regeln für Lesart-Vorschläge
   - Maßstab für „z. B.“, „etwa“, „u. a.“
   - „V“ nur für fehlende Wörter, fehlende Aspekte als „hier vielleicht auch: …“
   - Genderhinweise nur bei offenen Gruppen
