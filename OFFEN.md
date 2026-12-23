# KI-KA – offene Punkte und Ideen

Stand: 23.12.2026 (Version 10.10.2)

## Geplant

1. **Abgleich-Liste aufräumen**
   - Einträge an die Arbeit binden statt an „Sitzung + Nummer“, damit beim erneuten Öffnen keine doppelten Einträge entstehen.
   - Liste der erfassten Arbeiten anzeigen.

2. **Abgleich KI ↔ du mit Anleitung und Foto-Upload**
   - Untertitel: Hier werden Rückschlüsse auf deinen Korrekturstil, deine Anmerkungen und deine Punktevergabe für das persönliche Korrekturprofil gezogen.
   - Anleitung: 2–3 Arbeiten zuerst von Hand korrigieren, ohne das KI-Ergebnis zu kennen, dann Fotos hochladen.
   - KI-KA vergleicht sie mit der KI-Korrektur und schlägt Ergänzungen für das Profil vor.

## Modellwechsel 10.9.0 (Sonnet 5.6 und Opus 5.6) – noch zu prüfen

- 10.9.0 unterscheidet sich von 10.8.4 nur durch die Modelle, 10.9.1 bis 10.9.5 ändern dazu nur die Anzeige (Korrekturtiefe, Namenshinweis, Fußzeile). 10.9.5 ist seit dem 22.12.2026 die Hauptseite. 10.9.6/10.9.7 ergänzen den Hinweis vor der ersten Nutzung mit Quellenlinks (seit dem 22.12.2026 auf der Hauptseite). Der alte Stand mit Sonnet 5.5 und Opus 5.5 liegt unverändert in `version-10.8.4.html`.
- 3–5 schon korrigierte Arbeiten in beiden Versionen vergleichen: übersehene und falsch markierte Fehler, Punkte, Lesefehler.
- Besteht 10.9.5 den Vergleich, ersetzt es den Stand 9.0 in `stabil.html`.

## Schneller durch den Stapel 10.10.0 (auch in `deeb/`, 10.9.7-deeb.7) – noch zu prüfen

- **Prüfen, während der Stapel läuft:** Was „bereit“ ist, lässt sich sofort öffnen, prüfen und exportieren, die übrigen Arbeiten laufen weiter. Auch eine einzelne Arbeit und neue PDFs gehen dabei. Änderungen an der Einrichtung gelten für den Stapel erst beim nächsten Start; „Einrichten“ weist darauf hin.
- **„Rest der Seite passt“:** hakt die übrigen Zeichen der Seite auf einmal ab. Zweifelsfälle und ungefähr platzierte Zeichen bleiben einzeln zu prüfen. „… Haken zurücknehmen“ macht es rückgängig.
- **„Danach gleich korrigieren, wenn keine Stelle unsicher ist“** („Fotos / Scans“, anfangs aus): ohne Zwischenhalt vom Foto zur Korrektur. Ist eine Stelle unsicher oder das Gegenlesen ausgefallen, bleibt KI-KA wie bisher bei der Abschrift und sagt, warum.
- In der Probe mit beidem: 11 statt 20 Klicks von den Fotos bis zum Export.
- **Nummern:** Einzelne Arbeiten und Stapel zählen gemeinsam. Bisher konnte es zwei Arbeiten mit derselben Nummer geben.
- Getestet in Chromium und WebKit (Technik von Safari, unter Linux) mit simulierter KI. Auf dem iPad ausprobieren: Stapel mit echten Scans starten und währenddessen eine fertige Arbeit prüfen und exportieren. Hakt die Seite dabei?
- Technik: Der Stapel läuft in einem unsichtbaren Rahmen mit derselben Seite (`?lauf=…`). Geht das nicht (Claude-Artefakt, inzwischen neue Fassung), läuft er wie bisher auf der Seite selbst; sie ist dann bis zum Ende gesperrt und sagt das. KI-Aufträge, Zeichen, Punkte und Word-Export sind gegenüber 10.9.10 unverändert.
- 10.10.1 (`deeb/`: 10.9.7-deeb.8): nur Texte bei „Was soll untersucht werden?“ und der Hinweis am Stapel, dass der Nachtlauf zum halben Preis (Batch) noch nicht umgesetzt ist.
- 10.10.2 (`deeb/`: 10.9.7-deeb.9): Der Gesamtsatz heißt überall „Feedbacksatz“, auch in den späteren Schritten.

## Erwartungshorizont, Zeichen und Nachfragen 10.9.10 (auch in `deeb/`, 10.9.7-deeb.6) – noch zu prüfen

- **Lange Erwartungshorizonte:** Scans, Fotos und Material-PDFs werden vollständig gelesen (bisher höchstens 4 Seiten bzw. 5 Fotos). Mit eigenem Schlüssel gehen bis zu 20 Bildseiten auf einmal; sind es mehr, sagt KI-KA das. Mehr Tokens kosten nur diese langen Vorlagen.
- **Word-Erwartungshorizont:** Verschachtelte Tabellen, Formularfelder und automatische Nummern kommen mit.
- **Inhaltszeichen:** Ein ✓ steht nur noch, wenn die KI es eindeutig meint; „inkorrekt“ oder „unklar“ wurden bisher auch zu ✓. Was KI-KA nicht erkennt, kommt als Zweifel zum Prüfen.
- **Nachfrage vor dem Ersetzen:** bei „Datei laden“ und beim erneuten Einlesen des Erwartungshorizonts, wenn hier etwas Eigenes steht. Liegt auf dem Gerät der neuere Stand einer Arbeit, bleibt er.
- **Word-Hinweis zur KI-Nutzung** ohne die Zusage, Namen seien „zu keinem Zeitpunkt“ übermittelt worden; KI-KA kann das nicht prüfen.
- Kleineres: Ein unlesbares Foto hält die folgenden nicht mehr auf. „Erneut versuchen“ bleibt stehen, statt jede Sekunde neu gezeichnet zu werden. Tabellenrahmen im Word-Export in der Reihenfolge, die Word verlangt.
- Die KI-Aufträge zur Korrektur und die Punkte sind gegenüber 10.9.9 unverändert.

## Sichern, Stapel und Nachtlauf 10.9.9 (auch in `deeb/`, 10.9.7-deeb.5) – noch zu prüfen

- **Laufend sichern:** Die offene Arbeit wird nach jeder Änderung auf dem Gerät gesichert (iPad und Mac: „gesichert 14:32“ in der Kopfzeile) und ist nach dem Neuladen an derselben Stelle wieder da. War Safari zu, liegt sie im Korrekturstapel; „Einrichten“ bietet „Zuletzt offen … Weiter“ an. Bricht ein Lauf durch das Neuladen ab, werden bezahlte Antworten wiederverwendet.
- **Nächste Arbeit:** Ohne fertige Word-Datei bleibt die Arbeit im Stapel, gelöscht wird nur nach eigener Bestätigung.
- **Frist:** 14 Tage nach der letzten Änderung statt nach dem Hochladen. Korrigierte Arbeiten werden dann gelöscht, bei allen anderen fragt KI-KA vorher.
- **Nachtlauf:** Bei Überlastung, Nutzungslimit oder ohne Netz wartet KI-KA bis zu 6 Stunden und fragt in wachsenden Abständen neu. Bei falschem Schlüssel, leerem Guthaben oder Ausgabenlimit hält der Lauf an, die übrigen Arbeiten bleiben auf „wartet“.
- Getestet in Chromium und WebKit (Technik von Safari, unter Linux) mit simulierter KI. Auf dem iPad mit einer echten Arbeit ausprobieren: neu laden, Safari schließen, Gerät während des Stapels kurz sperren.
- Dabei aufgefallen: In WebKit speichert 10.9.8 eine Arbeit nicht mehr, wenn sie nach einem Neuladen aus dem Stapel geöffnet und geändert wird. Die Änderungen gehen ohne Meldung verloren. Ab 10.9.9 ist das behoben.
- Nicht zu beheben: Safari kann Webseiten leeren, die sieben Tage nicht benutzt wurden.
- Technik: eigener Speicher `kika-offen` (in `deeb/`: `kika-offen-deeb`). Der Stapel bleibt so, dass ältere Fassungen ihn lesen können. KI-Aufträge, Zeichen, Punkte und Word-Export sind gegenüber 10.9.8 unverändert.

## Prüfleiste 10.9.8 – noch zu prüfen

- Randzeichen beim Durchgehen abhaken (Entfernen, Ändern, Passt), übernommen aus `deeb/` mit demselben Code. Behoben ist damit auch die Reihenfolge beim Blättern (Kommas und Einfügungen standen in ihrer Zeile immer zuerst).
- KI-Aufträge, Zeichen, Punkte und Word-Export sind gegenüber 10.9.7 unverändert. Der Stand davor liegt in `version-10.9.7.html`. Arbeiten lassen sich in beiden Fassungen öffnen.
- Auf dem iPad mit einer echten Arbeit ausprobieren.

## Erdkunde und Biologie (`deeb/`, Version 10.9.7-deeb.9) – noch zu prüfen

- Eigene Seite für **D**eutsch, **E**nglisch, **E**rdkunde, **B**iologie; Grundlage ist 10.9.7 mit der Prüfleiste, die seit 10.9.8 auch auf der Hauptseite steht. Aufträge an die KI, Zeichen und Zählung für Deutsch und Englisch sind auf beiden Seiten gleich.
- `deeb/` nutzt Schrift, pdf.js und wasm der Hauptseite mit. Einstellungen, Stapel und Kostenübersicht sind getrennt gespeichert (`kt-deeb-…`, `kika-stapel-deeb`, `kika-offen-deeb`), nur der API-Schlüssel und der bestätigte Hinweis sind gemeinsam. Beim ersten Start gelten Korrekturzeichen, Profil, Positivkorrektur und Word-Vorgaben der Hauptseite.
- Dateien aus „Gerät wechseln“ der Hauptseite lassen sich in `deeb/` laden, umgekehrt nicht.
- Erdkunde: Zeichen wie Deutsch. Biologie zusätzlich Sa, D, Fa, Bg, Th; Fa = falscher, FS = fehlender Fachausdruck.
- Die Korrekturprofile beider Fächer sind Entwürfe aus den Vorgaben: an 2–3 eigenen, von Hand korrigierten Arbeiten je Fach prüfen und anpassen.
- Skizzen und Diagramme der Schüler*innen werden nicht abgeschrieben und nicht bewertet; solche Kriterien soll die KI offen lassen.
- Änderungen an der Hauptseite müssen in `deeb/index.html` nachgezogen werden.

## Später durchdenken

3. **Abschrift auslagern, um Kosten zu sparen (und ggf. Datenschutz zu vereinfachen)**
   - Idee: Die Texterkennung übernimmt ein anderes Programm, KI-KA arbeitet nur mit dem Text weiter.
   - Anforderungen: zeilengetreu, Fehler buchstabengetreu erhalten (nichts still verbessern), Durchstreichungen erkannt, vom iPad oder Mac aus nutzbar, günstiger als die heutige Abschrift mit dem normalen Claude-Modell.
   - Möglicher erster Schritt: Option „Abschrift selbst einfügen“ je Seite, ohne KI-Aufruf, z. B. aus Apple Live Text. Die Lage der Zeilen im Foto bestimmt KI-KA weiter lokal.
   - Kandidaten:
     - Apple Live Text: lokal, kostenlos; Qualität bei Schülerhandschrift unklar, verbessert evtl. Fehler still.
     - Transkribus (Anbieter in Österreich): zeilengetreu, in der Cloud, kostet Guthaben (kostenloses Kontingent zum Ausprobieren); Buchstabentreue ungeprüft; Durchgestrichenes nicht automatisch, nur mit selbst trainiertem Modell.
     - Microsoft Azure (Read) und Google Document AI: Cloud-Dienste, liefern Zeilen mit Position, auch Handschrift (Microsoft nennt Deutsch ausdrücklich); Durchgestrichenes wird nicht erkannt, bei Microsoft sogar als gültiger Text mitgelesen.
     - eScriptorium/Kraken: lokal, frei; Einrichtung und Training aufwendig, am iPad kaum praktikabel.
     - günstigeres KI-Modell für die Abschrift innerhalb von KI-KA (Haiku): dieselbe Anweisung wie heute, also auch Durchgestrichenes und unsichere Stellen; Format unverändert; wenig Umbau.
   - Recherche am 17.12.2026: Zeilengetreue Handschrifterkennung gibt es. Durchstreichungen erkennt keins der gängigen Programme von selbst; in der Forschung gilt das noch als schwierig. Solche Programme setzen oft das wahrscheinlichste Wort ein, ob dabei Rechtschreibfehler geglättet werden, ist ungeprüft. Ob ein Cloud-Dienst direkt aus dem Browser nutzbar ist (wie beim Batch), ist ebenfalls ungeprüft. Dazu käme jeweils ein weiteres Konto bei einem weiteren Anbieter.
   - Zur Ersparnis: Wegfallen würde nur der Schritt „Abschrift“. Gegenlesen, „Zeilen nachlesen“ und „Wörter im Foto finden“ schicken weiter Fotos. Das Gegenlesen wird sogar etwas teurer, weil es die Fotos nicht mehr aus dem Zwischenspeicher der Abschrift lesen kann. Den Anteil der Abschrift zeigt KI-KA unter „bisherige Kosten“ → „Tokens dieser Arbeit je Schritt“.
   - Datenschutz: Lokal bleiben Fotos, Handschrift und Namensfelder auf dem Gerät. Der Schülertext geht für Sprache und Inhalt weiter an die KI.
   - Offene Fragen: Reicht die Qualität für Zeilentreue, Durchgestrichenes und buchstabengetreue Fehler? Wie hoch ist der Kostenanteil der Abschrift wirklich?
   - Vorgehen: Vergleich an 2–3 echten Arbeiten. Das Gegenlesen mit Fotos bleibt in jedem Fall als Sicherheitsnetz.
   - Stand: Eine zweite Meinung von jemandem, der sich auskennt und unkonventionelle Wege kennt, ist angefragt.

4. **Batch-Verarbeitung (−50 % Listenpreis) – probiert am 17.12.2026, vorerst zurückgestellt (am 23.12.2026 bestätigt)**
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
