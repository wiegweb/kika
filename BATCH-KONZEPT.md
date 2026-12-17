# KI-KA: Batch-Verarbeitung im Korrekturstapel – Konzept zur Prüfung

Stand: 17.12.2026 · Grundlage: KI-KA 10.7.1 (`index.html`, Stand main `7a62eab`)
**Am Code von KI-KA ist noch nichts geändert.** Dieses Dokument ist für die Lehrkraft und zur Gegenprüfung durch eine zweite KI gedacht. Zeilennummern beziehen sich auf `index.html` 10.7.1.

---

## 0. Kurzfassung

- **Ziel:** 10–15 Arbeiten aus dem Korrekturstapel über die Batch-Schnittstelle des Anbieters korrigieren lassen. Dort gilt der halbe Listenpreis, dafür dauert es länger. Die Ergebnisse sollen genauso im Stapel landen wie heute, ohne Dateien hin- und herzuschieben.
- **Empfehlung:** Kein Dateipaket von Hand, sondern ein **Sammelmodus** im bestehenden Stapel.
  - KI-KA läuft den gewohnten Ablauf.
  - Jede KI-Anfrage, für die noch keine Antwort vorliegt, wird nicht live gestellt, sondern für den Batch vorgemerkt.
  - Die Antworten landen später im vorhandenen Zwischenspeicher je Arbeit. Dann läuft der Ablauf erneut bis zur nächsten offenen Stelle.
- **Warum das sicher ist:**
  - Eine Antwort wird nur für genau die Anfrage verwendet, auf die sie antwortet.
  - Kennung ist der vorhandene Schlüssel: SHA-256 über Schritt, Modell, Aufwand, Auftragstext und Bilder.
  - Eine Verwechslung zwischen Arbeiten, Seiten oder Schritten ist damit ausgeschlossen.
  - Es gilt dieselbe Antwortprüfung (`validate`) wie im Normalbetrieb.
- **Vorab-Simulation** mit simulierter KI, ohne echte Aufrufe, siehe Abschnitt 6:
  - Das Ergebnis ist identisch mit dem normalen Lauf.
  - Keine Anfrage wurde doppelt gestellt, keine Antwort blieb ungenutzt.
  - Die Anfragen waren bei wiederholtem Lauf über dasselbe PDF auch nach Neuladen bytegleich (geprüft in Chromium).
  - Eine geänderte Einrichtung mitten im Batch wird erkannt, bevor erneut gesendet würde.
- **Haken 1 – Runden:**
  - Die Schritte bauen aufeinander auf. Ein Durchgang braucht **etwa 6 Runden**: Abschrift → Gegenlesen/Nachlesen → Gegenlesen nach dem Nachlesen → Sprache → Zweitkorrektur → Inhalt.
  - Jede Runde dauert laut Anthropic meist unter 1 Stunde, höchstens 24 Stunden.
  - Die Runden laufen für alle Arbeiten gleichzeitig. 15 Arbeiten brauchen also nicht mehr Runden als eine.
- **Haken 2 – kein Server:** Es geht nur weiter, wenn KI-KA geöffnet ist. Praktisch heißt das: abends am Mac starten, KI-KA offen lassen, Ruhezustand aus. Am iPad nur bei eingeschaltetem Bildschirm.
- **Haken 3 – Ersparnis:**
  - Der Batch-Preis ist halbiert.
  - Ein Teil der heutigen Ersparnis durch den Zwischenspeicher des Anbieters (Prompt-Caching) greift im Batch aber nur eingeschränkt.
  - Wie viel pro Arbeit wirklich gespart wird, zeigt erst ein Vergleich mit echten Arbeiten.
- **Kostenschutz:**
  - Im Batch-Modus nie eine stille Live-Anfrage.
  - Jede Anfrage höchstens einmal unterwegs.
  - Unbrauchbare Antworten höchstens zweimal.
  - Halt bei geänderter Einrichtung, App-Version oder Bildwiedergabe.
  - Obergrenzen je Arbeit.
  - Nach einem Absturz kein automatisches Neusenden ohne Abgleich mit dem Konto beim Anbieter.
- **Vor dem Bau:**
  - Ein Mini-Test mit echtem Schlüssel: 1 Anfrage, unter 1 Cent, nur mit ausdrücklicher Freigabe.
  - Er klärt, ob die Batch-Endpunkte direkt aus dem Browser erreichbar sind (Safari/iPad und Mac). Die Doku sagt dazu nichts.

---

## 1. Ziel und Anforderungen

**Ziel:** Ein Klassensatz (10–15 Arbeiten als PDF im Korrekturstapel) wird über die Batch-Schnittstelle korrigiert. Am Ende liegen die Arbeiten wie heute als „bereit“ im Stapel und werden wie gewohnt geprüft und exportiert.

**Muss:**
1. Ergebnisse dürfen nur der Arbeit und dem Schritt zugeordnet werden, zu dem sie gehören.
2. Keine Anfrage darf doppelt bezahlt werden, auch nicht nach Doppelklick, Neuladen, Absturz oder Netzabbruch.
3. Keine Anfrage darf gesendet werden, deren Antwort später nicht verwendet wird (Eingaben verändert, Schleife).
4. Im Batch-Modus nie heimlich auf Live-Anfragen zum vollen Preis ausweichen.
5. Bewertung und Feedback bleiben unverändert: gleiche Prompts, Modelle, Aufwandsstufen und Prüfungen wie live.
6. Anthropic und OpenAI gleichwertig.
7. Läuft auf GitHub Pages, Safari/iPad und Mac. Kein Server, kein Lookbehind in regulären Ausdrücken.
8. Alte Stapel-Einträge und Sicherungen bleiben gültig.
9. Gegenlesen bleibt Teil des Ablaufs.
10. Jederzeit abbrechbar. Fertiges bleibt erhalten.

**Darf nicht:**
- Eine nachgewiesen gleiche Korrekturqualität oder eine konkrete Ersparnis behaupten, solange kein Vergleich mit echten Arbeiten vorliegt.
- Während der Entwicklung kostenpflichtige echte Aufrufe stellen. Ausnahme ist der Mini-Test aus Abschnitt 10, nur mit Freigabe.

---

## 2. Ausgangslage im Code (geprüft)

| Fundstelle | Was dort passiert | Bedeutung für Batch |
|---|---|---|
| `json()` Z. 3579 | Schlüssel = SHA-256 über `['10.0', vendor, {…}, route(o), o.step, prompt, Bild-Hashes]`. Treffer kommen aus `memo` (Sitzung) oder `KT.checkpoint.data` (Stapel, dauerhaft je Arbeit in IndexedDB) und werden mit `validate()` geprüft. Ein Fehlschlag fragt neu. | **Andockpunkt.** Der Schlüssel enthält alles, was die Antwort bestimmt. Er taugt als Batch-Kennung (64 Hex-Zeichen = zulässige `custom_id`). |
| `request()` Z. 3599 | Live-Aufruf mit Zeitlimit und einem Wiederholversuch (abgeschnitten → größerer Ausgaberahmen; Netz → nach Sichtbarkeit) | Wird im Batch-Modus nie erreicht |
| `complete()` Z. 3304 | Baut den Anfragekörper direkt in der Funktion: Bilder base64, `cache_control`, `max_tokens`, `effort`, `stream` | Muss als `buildBody()` herausgelöst werden, damit Batch und live **denselben** Körper bauen |
| `runTasks()` Z. 6887 | Im Stapel (`KT.stapelQuiet`) verhindert ein Fehler, dass wartende Aufgaben noch starten | Ohne Änderung erfasst der Sammelmodus je Runde nur die gerade laufenden Aufgaben (2 gleichzeitig): Seite 3 käme erst eine Runde später. Kleine Änderung nötig, getestet (9.1) |
| `stapelRun()` Z. 11919 | Arbeitet die Arbeiten nacheinander ab: PDF → Abschrift → `autoApplyHints` → Korrektur. Die Lehrkraft prüft dazwischen nicht. Zwischenstand je Arbeit liegt in `r.partial`. | Batch braucht keine Prüfung durch die Lehrkraft zwischen den Runden |
| Abfangstellen im Stapelablauf: `rereadLines`, Nachlesen, `gegenlesen`, `runZweit`, `runTasks`-Aufrufer | Alle reichen `code: 'cancelled'` weiter oder beenden still. Im Stapel reichen Gegenlesen und Zweitkorrektur jeden Fehler weiter. | Eine Zurückstellung als `{ code: 'cancelled', deferred: true }` wird **nirgends** in einen Ersatzweg umgelenkt. Das ist in der Simulation bestätigt. |
| `S.erfahrung = erfahrungText()` Z. 8924 | Hinweise aus dem Abgleich (Punktabweichungen). Ändert sich, sobald die Lehrkraft Arbeiten abhakt. | Muss für die Dauer des Batches eingefroren werden, sonst ändert sich der Inhalt-Prompt zwischen den Runden |
| Abschrift-Prompt (Lesehilfe) | Enthält Begriffe aus Erwartungshorizont und Material | Wird die Einrichtung mitten im Batch geändert, sind alle Abschriften ungültig. In der Simulation nachgewiesen. |
| `eurOf` Z. 6672 | Kostenschätzung nach Listenpreis | Kennt keinen Batch-Rabatt (Faktor 0,5 ergänzen) |
| Prompts allgemein | Kein Datum, keine Zufallswerte (geprüft) | Voraussetzung für gleiche Schlüssel über Runden hinweg |
| `pageImages()` Z. 3762 | Ganze Seite auf 1700 px, Streifen bis 2400 px, JPEG. 1 Bild je Seite (Standard) bis 5 (Intensiv, schwer lesbar). | Große Pakete in Runde 1 → in Teilpakete aufteilen (iPad-Speicher) |
| `ST_TAGE = 14` Z. 11776 | Stapel-Einträge verfallen nach 14 Tagen | Unkritisch (ein Batch dauert höchstens wenige Tage) |
| `stapelLoad()` | Setzt den Status „läuft“ beim Laden auf „wartet“ | Neuer Status `batch` muss erhalten bleiben |

---

## 3. Fakten zu den Batch-Schnittstellen

**Anthropic Message Batches** (Doku gelesen: platform.claude.com/docs/en/build-with-claude/batch-processing):

- **Endpunkte:**
  - `POST /v1/messages/batches` mit `{ requests: [{ custom_id, params }] }`
  - `GET /v1/messages/batches/{id}` (`processing_status`: `in_progress` → `ended`, `request_counts`, `results_url`)
  - `GET …/{id}/results` (JSONL)
  - `POST …/{id}/cancel`
  - `DELETE …/{id}` (erst nach Ende; ein laufender Batch muss vorher abgebrochen werden)
  - `GET /v1/messages/batches?limit=20` (Liste)
- **Grenzen:** 100 000 Anfragen oder 256 MB je Batch. Meist unter 1 Stunde, höchstens 24 Stunden, danach `expired`.
- **`custom_id`:** `^[a-zA-Z0-9_-]{1,64}$`, eindeutig. **Die Ergebnisse kommen in beliebiger Reihenfolge.**
- **Ergebnistypen:** `succeeded`, `errored`, `canceled`, `expired`. Wörtlich: „You aren't billed for these requests“ bei errored, canceled und expired.
- **Preis:** „All usage is charged at 50 percent of the standard API prices.“
- **Im Batch nicht erlaubt:** `stream`, `speed`, `fallbacks`, `max_tokens: 0`.
- **Prompt-Caching:** Cache-Treffer nur „best effort“, typisch 30–98 %. Bei gemeinsamem Kontext empfiehlt Anthropic den 1-Stunden-Cache.
- **Speicherung:** Ergebnisse bleiben 29 Tage. Nicht ZDR-fähig: „29-day retention; async storage required“.
- **Kein Metadatenfeld** für den ganzen Batch. Nach einem Absturz lässt sich der eigene Batch nur über Zeitpunkt und Anzahl wiederfinden.

**OpenAI Batch API** (Doku-Seite ist von dieser Umgebung aus gesperrt; Stand aus Suchergebnissen und bekanntem Stand, **vor dem Bau gegen die Doku prüfen**):

- **Ablauf:**
  1. JSONL-Datei mit `purpose=batch` hochladen (`POST /v1/files`).
  2. Batch anlegen: `POST /v1/batches` mit `{ input_file_id, endpoint: '/v1/chat/completions', completion_window: '24h', metadata }`.
  3. Status abfragen: `GET /v1/batches/{id}` liefert `status`, `output_file_id`, `error_file_id`.
  4. Ergebnisse laden: `GET /v1/files/{id}/content`.
- **Grenzen:** bis 50 000 Anfragen und 200 MB je Datei.
- **Reihenfolge:** Die Zeilenfolge ist nicht garantiert, zugeordnet wird über `custom_id`.
- **Speicherung:** Ausgabe- und Fehlerdateien verfallen standardmäßig nach 30 Tagen.
- **`metadata`:** Ein Zufallswert darin macht den eigenen Batch nach einem Absturz eindeutig auffindbar.
- **Unklar:** wie Teilergebnisse bei `expired` abgerechnet werden. Annahme: abgeschlossene Anfragen werden berechnet, abgelaufene nicht.

**OpenAI Flex** (`service_tier: "flex"`, synchron zum Batch-Preis):

- Laut Doku Beta, bei Engpässen `429 Resource Unavailable`; dann fällt keine Gebühr an.
- „nicht für einige neuere Modelle verfügbar“ und **wird nicht für künftige Modelle ergänzt**.
- → Taugt nicht als Grundlage.

**Browser-Zugriff (CORS):**

- Anthropic erlaubt Aufrufe aus dem Browser mit dem Kopf `anthropic-dangerous-direct-browser-access: true`. KI-KA nutzt das heute schon.
- **Ob das auch für die Batch-Endpunkte und den Ergebnis-Download gilt, ist nicht dokumentiert.** Für OpenAI `/v1/files` (Hochladen per multipart) ebenso.
- → Mini-Test vor dem Bau (Abschnitt 10, Phase 0).

---

## 4. Lösungswege im Vergleich

Kriterien: Risiko falscher Zuordnung, Risiko unnötiger Kosten, Aufwand für die Lehrkraft, Bauaufwand, Datenschutz.

| Weg | Beschreibung | Falsche Zuordnung | Unnötige Kosten | Bedienung | Bau | Urteil |
|---|---|---|---|---|---|---|
| **A** Dateipaket von Hand | KI-KA exportiert JSONL → Lehrkraft lädt es in der Konsole des Anbieters hoch → Ergebnisdatei zurück in KI-KA | mittel: falsche Datei, falscher Stand | hoch: doppelt hochgeladen, alte Datei; je Runde (≈6) ein Gang | sehr umständlich (6 Runden) | mittel | **verworfen** |
| **B** Eigene Batch-Logik je Schritt | Für jeden Schritt eigener Code, der Anfragen aller Arbeiten baut und Ergebnisse einsortiert | **hoch**: doppelte Logik (Nachlesen-Bedingungen, genaueres Lesen, Abschnitte, `autoApplyHints`, Kontextzeilen) kann vom Live-Ablauf abweichen | mittel | gut | **groß** | verworfen |
| **C** Sammelmodus auf dem Zwischenspeicher | Gewohnter Ablauf; fehlende Antworten werden vorgemerkt, gesammelt gesendet und in den Zwischenspeicher eingespielt | **sehr gering**: Antwort nur für bytegleiche Anfrage, gleiche Prüfung, gleicher Code | gering, mit Sicherungen (5.4) | gut: ein Knopf, Status im Stapel | mittel | **empfohlen** |
| **D** OpenAI Flex | Normale Anfragen zum Batch-Preis, langsamer | keins | gering | sehr gut | klein | nur OpenAI, Beta, nicht für neue Modelle → **nicht als Grundlage** |
| **E** Server/Worker | Ein Dienst führt die Runden ohne offene App weiter | gering | gering | sehr gut | groß + Betrieb | API-Schlüssel und Schülertexte bei einem weiteren Dienst → **verworfen** (vorerst) |
| **F** Nur Runde 1 im Batch | Abschriften per Batch, Rest live | wie C | wie C | gut | in C enthalten | als Knopf „Rest normal fertigstellen“ in C |
| **G** Schritte zusammenlegen | Weniger Runden durch größere Prompts | – | – | – | – | **verworfen**: ändert Bewertung/Feedback |

**Entscheidung: C.** Der entscheidende Vorteil ist, dass der Batch **denselben Code** durchläuft wie der Normalbetrieb. Der Batch ändert nur, *wann* eine Antwort kommt, nicht *welche Anfrage* gestellt oder *wie* die Antwort verwendet wird. Weg F ergibt sich in C kostenlos: Die bereits eingespielten Antworten bleiben im Zwischenspeicher, der Rest läuft auf Wunsch live.

---

## 5. Entwurf

### 5.1 Prinzip

```
Runde k:
  für jede Arbeit im Status „wartet“/„batch“:
      gewohnter Stapelablauf (PDF → Abschrift → … → Inhalt)
      jede KI-Anfrage:  Antwort im Zwischenspeicher?  → verwenden (wie heute)
                        sonst                          → vormerken, Ablauf dieser Arbeit still anhalten
  Sicherungen prüfen (Drift, Grenzen)
  vorgemerkte Anfragen aller Arbeiten (doppelte zusammengefasst) als Batch senden
warten … Ergebnisse laden → prüfen (validate) → in den Zwischenspeicher der Arbeit(en) schreiben
Runde k+1 … bis alle Arbeiten „bereit“ sind
```

### 5.2 Zustände

```
Auftrag (je Gerät höchstens einer):  sammelt → sendet → läuft → lädt → spielt ein → sammelt (nächste Runde) … → fertig
                                      ↘ pausiert (Einrichtung/Version/Anbieter geändert, Drift, Grenze, unklarer Sendestatus)
Teilpaket (sub):  sendet (Absicht gespeichert) → läuft (Kennung gespeichert) → importiert
                  sendet → unklar (Netz/5xx: beim Anbieter nachsehen) → läuft | abgelehnt
Arbeit im Stapel: wartet → batch (Runde n) → … → fertig („bereit“) | fehler
```

### 5.3 Warum keine falschen Ergebnisse entstehen (Invarianten)

1. **Inhaltsadressiert:** Die Antwort wird unter genau dem Schlüssel abgelegt, unter dem `json()` sie beim nächsten Durchlauf sucht. Der Schlüssel umfasst Schritt, Modell, Aufwand, den vollständigen Auftragstext (mit Abschrift, Einrichtung, Profil) und die Bild-Hashes. Eine Antwort kann nie für eine andere Seite, Arbeit, Einrichtung oder einen anderen Schritt verwendet werden.
2. **`custom_id` = Schlüssel:** Die Ergebnisse kommen in beliebiger Reihenfolge, das ist unerheblich. Unbekannte Kennungen werden verworfen.
3. **Gleiche Prüfung:** Vor dem Einspielen `parseJson` + `validate(step, expect)`, wie live. Beim späteren Treffer prüft `json()` noch einmal.
4. **Gleicher Code:** Nachlesen, genaueres Lesen, Gegenlesen, `autoApplyHints`, Abschnitte, Platzierung, Punkte – alles läuft durch den unveränderten Live-Code.
5. **Abgeschnittene oder abgelehnte Antworten werden nie eingespielt.** Es gelten dieselben Regeln wie live: einmal neu fragen, mit größerem Ausgaberahmen.

### 5.4 Warum keine doppelten oder unnötigen Kosten entstehen (Sicherungen)

| Nr. | Sicherung | Schützt vor |
|---|---|---|
| S1 | Im Sammelmodus ruft `json()` **nie** `request()` auf. Live geht es nur auf ausdrücklichen Knopfdruck weiter („Rest normal fertigstellen“). | stilles Ausweichen auf vollen Preis |
| S2 | Bereits gesendete Schlüssel (`inFlight`) werden nicht erneut gesendet. Gleiche Anfrage in zwei Arbeiten wird einmal gesendet. | Doppelzahlung |
| S3 | Vor dem Senden wird die Absicht **synchron** in `localStorage` gespeichert (Zufallswert, Zeit, Anzahl, Schlüssel). Nach Absturz oder Netzfehler wird beim Anbieter nachgesehen. Übernommen wird nur ein eindeutiger Treffer. Sonst entscheidet die Lehrkraft, nie automatisch neu senden. | Doppelzahlung nach Absturz |
| S4 | Je Gerät nur ein Auftrag (Web Locks plus Zustand). Ein zweiter Tab zeigt nur an. Start-Knopf über die vorhandene Sperre `exclusive`. | Doppelklick, zwei Tabs |
| S5 | **Einfrieren:** Beim Start werden Signatur der Einrichtung (`vorlageNow()` ohne Datum), App-Version, Anbieter, Modell und Endpunkt gespeichert, außerdem `erfahrungText()`. Vor jeder Runde wird verglichen. Bei Abweichung: Pause und Frage. `S.erfahrung` nimmt im Batch den eingefrorenen Text. | geänderte Prompts → alles neu |
| S6 | **Drift-Sicherung:** Jede bereits beantwortete Anfrage einer Arbeit muss beim nächsten Durchlauf wieder abgefragt werden (der Ablauf ist deterministisch). Fehlt eine, hat sich etwas an den Eingaben geändert. Dann wird für diese Arbeit nichts Neues gesendet. | andere Bildwiedergabe nach Neuladen (Safari ungeprüft), App-Update, übersehene Änderung |
| S7 | Höchstens 2 Versuche je Schlüssel bei unbrauchbarer Antwort. Abgelaufene oder abgebrochene Anfragen zählen nicht, sie sind kostenlos. | Kostenschleife bei hartnäckig kaputter Antwort |
| S8 | Obergrenzen je Arbeit: 10 Runden, 40 Anfragen je Runde, 80 insgesamt. | unvorhergesehene Schleifen |
| S9 | Bei echtem Fehler in einer Arbeit (PDF unlesbar, Ablehnung) werden ihre vorgemerkten Anfragen dieser Runde verworfen. | Kosten für Arbeiten, die ohnehin scheitern |
| S10 | Vor dem ersten Senden zeigt KI-KA einen Dialog mit Anzahl der Arbeiten und Seiten, geschätzten Runden und einer Kostenspanne (Schätzung, kein Versprechen). Später gesendete Runden bleiben innerhalb von S5–S8. | Überraschung |
| S11 | Vor dem ersten Senden ein lokaler Selbsttest: Seite 1 zweimal aufbereiten, Bild-Hashes vergleichen. Ungleich → Batch auf diesem Gerät nicht anbieten. | nicht-deterministische Bildwiedergabe |
| S12 | Im Batch ohne `cache_control`. Das kostet keinen Schreibaufschlag ohne sicheren Treffer und ändert den Schlüssel nicht. Optimierung später nach Messung (11). | Schreibaufschlag ohne Nutzen |

### 5.5 Bedienung (Vorschlag)

- **Im Korrekturstapel:**
  - Neben „Stapel starten“ der Knopf **„Günstig über Batch starten“**.
  - Nur sichtbar bei eigenem Schlüssel für Anthropic oder OpenAI. Nicht im Claude-Artefakt, nicht bei freiem Endpunkt.
- **Start-Dialog:**
  - Arbeiten und Seiten, „etwa 6 Runden, meist einige Stunden, im ungünstigsten Fall länger“, Kostenspanne.
  - Hinweise:
    - KI-KA geöffnet lassen.
    - Einrichtung währenddessen nicht ändern.
    - Nicht auf einem zweiten Gerät starten.
    - Daten liegen bis zum Einspielen beim Anbieter (Anthropic bis 29 Tage, OpenAI bis 30 Tage) und werden danach gelöscht.
- **Während des Laufs:**
  - Statuszeile „Batch · Runde 3 · 28 Anfragen beim Anbieter · zuletzt nachgesehen 21:14“.
  - Knöpfe:
    - „Jetzt nachsehen“
    - „Batch abbrechen“: bereits fertige Antworten werden berechnet und behalten.
    - „Rest normal fertigstellen (voller Preis)“
  - Arbeiten zeigen „im Batch (Runde 3)“.
- **Nachsehen:** alle 90 Sekunden, solange KI-KA sichtbar ist, und sofort beim Öffnen oder Zurückkehren.
- **Weitermachen:** Runden laufen automatisch weiter, solange keine Sicherung anschlägt.
- **Andere Arbeiten:** Bereits fertige Arbeiten kann die Lehrkraft währenddessen normal öffnen und prüfen. Der eingefrorene Abgleich (S5) verhindert, dass das den Batch stört.

---

## 6. Vorab-Prüfung (Simulation, ohne echte Aufrufe)

Aufbau: Playwright und Chromium, KI-KA 10.7.1 über einen lokalen Webserver. Die KI ist auf Netzebene simuliert, die PDF ist echt (3 Seiten, mit Chromium erzeugt).

Ablauf:
- Stapel mit Gegenlesen und Zweitkorrektur, Vollkorrektur mit allen Bausteinen.
- Seite 1 löst „Zeilen nachlesen“ aus, Seite 3 einen Gegenlese-Hinweis.
- Der Sammelmodus wird durch einen Ersatz von `KT.AI.json` nachgebildet: unbekannt → `throw { code: 'cancelled', deferred: true }`. Zwischen den Runden wird beantwortet (Anhang C).

| Prüfung | Ergebnis |
|---|---|
| Normaler Stapel: Aufrufe | 10 (Abschrift 3, Gegenlesen 3, Nachlesen 1, Sprache 1, Zweitkorrektur 1, Inhalt 1) |
| Zweiter Lauf, gleiche Seite | 0 neue Aufrufe: alles aus dem Sitzungsspeicher, Schlüssel gleich |
| Dritter Lauf nach **Neuladen** | **Anfragen bytegleich** (Text und Bild-Hashes), Ergebnis gleich |
| Sammelmodus, ursprüngliches `runTasks` | Fertig nach 7 Runden. 10 Anfragen, **0 doppelt, 0 ungenutzt, Ergebnis identisch** |
| Sammelmodus, geändertes `runTasks` (9.1) | Fertig nach **6 Runden** (Abschrift aller Seiten in Runde 1). 10 Anfragen, 0 doppelt, 0 ungenutzt, Ergebnis identisch |
| Zwei Arbeiten gleichzeitig | **6 Runden** (nicht 12). Beide Ergebnisse identisch mit dem normalen Lauf. Inhaltlich gleiche Anfragen (Testtexte teils gleich) wurden einmal gestellt und beiden zugeordnet. |
| Einrichtung nach Runde 2 geändert (Aufgabentext) | Abschriften aller Seiten wären neu fällig (Lesehilfe im Prompt). Die **Drift-Sicherung meldet das vor dem erneuten Senden** (Arbeit 1: 6, Arbeit 2: 4 bisherige Antworten nicht mehr abgefragt). Ohne Sicherung: 24 statt 14 Anfragen. |
| Rundenfolge | 1 Abschrift · 2 Gegenlesen + Nachlesen · 3 Gegenlesen (nach Nachlesen) · 4 Sprache · 5 Zweitkorrektur · 6 Inhalt |
| Hilfsfunktionen (Anhang A) | 8 Tests bestanden (Anhang B) |

**Grenzen der Simulation:**
- Nur Chromium. Safari/WebKit ist hier nicht installiert, dafür gibt es S6 und S11.
- Simulierte Antworten.
- Echte Fotos sind größer als die Test-PDF (größte Testanfrage 96 KB; echte Seiten eher 0,3–1 MB je Bild, geschätzt).
- Die Batch-Endpunkte selbst sind nicht getestet (Phase 0 und 2).

---

## 7. Kritische Gegenprüfung aus verschiedenen Rollen

| Rolle | Befund / Einwand | Maßnahme im Entwurf |
|---|---|---|
| **Lehrkraft** | Sechs Runden heißt: nicht „abends abgeben, morgens fertig“, wenn die App zu ist. | Ehrlich im Dialog: „KI-KA offen lassen (Mac, kein Ruhezustand)“. Status je Runde. Knopf „Rest normal fertigstellen“, falls es eilt. |
| Lehrkraft | „Was passiert, wenn ich zwischendurch etwas einstelle?“ | S5: Pause mit klarer Frage. Abgleich ist eingefroren, fertige Arbeiten bearbeiten geht. |
| Lehrkraft | Will kein Datei-Hin-und-her | Keine Dateien: KI-KA sendet, holt ab und löscht selbst |
| **Kostenprüfer** | Absturz zwischen Senden und Speichern der Kennung → doppelt gesendet? | S3: Absicht zuerst gespeichert. Abgleich über die Liste beim Anbieter. Nur eindeutiger Treffer, sonst fragen. |
| Kostenprüfer | Abgeschnittene oder kaputte Antworten werden **berechnet** | S7: höchstens 2 Versuche, der zweite mit größerem Ausgaberahmen (wie live) |
| Kostenprüfer | Zwischenspeicher-Ersparnis (heute: Bilder Abschrift→Gegenlesen, Regeltexte über Abschnitte/Arbeiten) fällt im Batch weitgehend weg | Ehrlich benennen. Ersparnis vermutlich unter 50 %. Messen (Phase 4). Später 1-h-Cache auf dem Regeltext testen (11). |
| Kostenprüfer | Runde 2 enthält Gegenlesen auf der ersten Lesung, obwohl Nachlesen folgt? | Nein: Gegenlesen wartet auf das Nachlesen derselben Seite. In der Simulation: 0 ungenutzte Antworten. |
| **Datenschutz** | Batch-Daten liegen bis 29 Tage (Anthropic) bzw. 30 Tage (OpenAI) beim Anbieter, nicht ZDR-fähig | Nach dem Einspielen löschen (`DELETE` Batch bzw. Dateien). Kurzer Hinweis im Start-Dialog. Inhaltlich dieselben Daten wie live. |
| **iPad/Safari** | Runde 1 kann viele Bilder umfassen (15 Arbeiten × 4 Seiten × bis 5 Bilder) → zu große Anfrage, Speicher | Teilpakete höchstens 20 MB. Sofort senden, sobald ein Paket voll ist. Anfragezeilen nicht dauerhaft speichern (lassen sich jederzeit neu erzeugen). |
| iPad/Safari | Hintergrund-Tab schläft, Timer stehen | Nachsehen beim Zurückkehren (`visibilitychange`). Bildschirmsperre wie beim Stapel heute (`awake`). |
| iPad/Safari | Safari löscht Website-Daten nach 7 Tagen ohne Besuch (ITP) | Hinweis: innerhalb weniger Tage öffnen. Die Antworten bleiben ohnehin nur 29 Tage beim Anbieter. |
| iPad/Safari | Bildwiedergabe nach Neuladen evtl. nicht bytegleich (ungeprüft) | S11 (Selbsttest) und S6 (Drift) stoppen vor dem Senden |
| **Fehlerfall-Analyst** | App-Update (GitHub Pages) mitten im Batch → andere Prompts | S5 vergleicht die App-Version. Praktisch: während eines Batches nicht nach `main` übernehmen. |
| Fehlerfall-Analyst | Ergebnis-Download bricht ab oder Absturz beim Einspielen | Einspielen ist wiederholbar (gleicher Schlüssel → gleicher Wert). Kosteneinträge entdoppelt über `bid`. Teilpaket wird erst danach als „importiert“ markiert. |
| Fehlerfall-Analyst | Anbieter oder Schlüssel gewechselt | S5 (Anbieter/Modell/Endpunkt). Abfragen scheitern mit 401 → Meldung; nach Rückwechsel weiter. |
| **Qualität/Pädagogik** | Liefert Batch schlechtere Korrekturen? | Gleiche Modelle, Prompts, Aufwandsstufen und Prüfungen. Kein systematischer Unterschied zu erwarten, aber **nicht belegt**. Vergleich mit 2–3 echten Arbeiten (Phase 4). Schwankungen gibt es auch live zwischen zwei Läufen. |
| Qualität | Gegenlesen muss bleiben | Bleibt: gleicher Ablauf, eigene Runde |
| **Wartung** | Zusätzliche Komplexität | Ein Andockpunkt in `json()`, eine Änderung in `runTasks`, ein Status im Stapel. Batch-Logik in eigenem Teil. Refaktor `buildBody` vorher mit Regressionstests absichern. |
| Wartung | Später neue Schritte im Stapel | Funktionieren automatisch, solange sie über `KT.AI.json` gehen. Fallen sie aus dem Schema, greift S6/S8. |
| **Sicherheit** | API-Schlüssel im Browser | Unverändert gegenüber heute (eigener Schlüssel, direkt zum Anbieter) |
| Sicherheit | Untergeschobene Ergebniszeilen? | Ergebnisse kommen per HTTPS vom Anbieter. Nur eigene Kennungen werden verwendet, jede Antwort wird geprüft. |

---

## 8. Fehlerfälle

| Fall | Folge | Behandlung | Kosten |
|---|---|---|---|
| Doppelklick auf Start | – | Sperre `exclusive` + Web Lock | keine |
| Absturz oder Neuladen während des Sendens | Unklar, ob angelegt | Absicht liegt vor → Liste beim Anbieter: genau 1 Treffer übernehmen, sonst fragen | keine doppelten |
| Senden mit klarer Ablehnung (400/401/403/413/429) | Nicht angelegt | Meldung; Schlüssel wieder frei; nächster Versuch erst auf Knopfdruck | keine |
| Netzfehler, Zeitüberschreitung, 5xx beim Senden | Unklar | Wie Absturz (nachsehen nach 1 Minute, Frage nach 15 Minuten) | keine doppelten |
| OpenAI: Hochladen ok, Anlegen abgelehnt | Datei liegt beim Anbieter | Datei löschen | keine |
| `succeeded`, regulär beendet, gültig | – | Prüfen → einspielen | berechnet (½) |
| `succeeded`, abgeschnitten (`max_tokens`/`length`) | Unbrauchbar | Nächste Runde mit größerem Rahmen; höchstens 2 Versuche | berechnet |
| `succeeded`, kein gültiges JSON oder unvollständig | Unbrauchbar | Nächste Runde erneut; höchstens 2 Versuche, dann Arbeit „Fehler“ | berechnet |
| Ablehnung (`refusal`/`content_filter`) | – | Arbeit „Fehler“ (wie live), keine Wiederholung | berechnet |
| `errored` `invalid_request_error` (z. B. Bild zu groß) | – | Arbeit „Fehler“, keine Wiederholung | **nicht** berechnet |
| `errored` sonst (überlastet, Serverfehler) | – | Nächste Runde erneut (zählt als Versuch) | nicht berechnet |
| `expired`/`canceled` | – | Nächste Runde erneut (kein Versuch; Rundengrenze) | nicht berechnet |
| Einrichtung, Version, Anbieter oder Modell geändert | Prompts anders | Pause vor dem Sammeln, Frage | keine |
| Bildwiedergabe nach Neuladen anders | Schlüssel anders | Drift-Sicherung: Arbeit angehalten, nichts gesendet | keine zusätzlichen |
| Ergebnis-Download bricht ab | – | Später erneut; Einspielen wiederholbar | keine |
| Absturz während des Einspielens | Teilweise eingespielt | Wiederholen; Kosteneinträge über `bid` entdoppelt | keine |
| Fremde oder unbekannte `custom_id` | – | Ignorieren | – |
| Gleiche Anfrage in zwei Arbeiten | – | Einmal senden, beiden zuordnen | einmal |
| Arbeit wird während des Batches aus dem Stapel entfernt | Antworten ohne Ziel | Entfernen während Batch nur mit Hinweis; Antworten verwerfen | bereits gesendete berechnet |
| „Stapel leeren“ während Batch | – | Erst Batch abbrechen (Frage) | fertige berechnet |
| Zwei Tabs oder Fenster | – | Web Lock: zweites zeigt nur an | keine |
| App wochenlang nicht geöffnet | Antworten beim Anbieter verfallen (29/30 Tage) | Runde neu nötig → Hinweis im Dialog | ggf. neu |
| Eine Anfrage größer als ein Teilpaket | – | Fehler vor dem Senden (nicht weglassen) | keine |
| Speicher (IndexedDB) voll | Zwischenstand nicht gespeichert | Wie heute: Arbeit „Fehler … Zwischenspeicher unvollständig“, Batch pausiert | keine weiteren |

---

## 9. Code-Bausteine

Kennzeichnung: **[getestet]** = in der Simulation bzw. mit Unit-Tests geprüft · **[Entwurf]** = Vorschlag, noch nicht lauffähig geprüft.

### 9.1 `runTasks`: im Sammelmodus weitere Aufgaben starten [getestet]

```diff
         } catch (e) {
           if (done) return;
-          x.s = 'err'; x.err = e; console.warn('Aufgabe fehlgeschlagen', x.t.label, e);
+          x.s = 'err'; x.err = e; if (!(e && e.deferred)) console.warn('Aufgabe fehlgeschlagen', x.t.label, e);
-          if (KT.stapelQuiet) {
+          if (KT.stapelQuiet && !(e && e.deferred)) {
             // Laufende Anfragen abschließen, keine neue Gruppe starten.
             st.filter(t => t.s === 'wait').forEach(t => { t.s = 'err'; });
           }
+          if (KT.batch && KT.batch.collecting && !(e && e.deferred)) KT.batch.fail(KT.S.workId, e); // echter Fehler dieser Arbeit
         }
-        if (KT.stapelQuiet && st.some(t => t.s === 'err') && !st.some(t => t.s === 'run')) {
+        if (KT.stapelQuiet && st.some(t => t.s === 'err') && !st.some(t => t.s === 'run' || t.s === 'wait')) {
           done = true; clearInterval(tm); box.hidden = true;
-          reject(st.find(t => t.err).err); return;
+          reject((st.find(t => t.err && !t.err.deferred) || st.find(t => t.err)).err); return; // echter Fehler vor Zurückstellung
         }
```
Ohne Sammelmodus verhält sich das wie bisher: Wartende werden auf `err` gesetzt, dadurch ist die Bedingung `t.s === 'wait'` leer.
Getestet (Abschnitt 6) sind die beiden geänderten Bedingungen. Die Zeilen mit `KT.batch.fail` und die unterdrückte Log-Ausgabe sind Ergänzungen für den Entwurf.

### 9.2 `json()`: zurückstellen statt live fragen [Entwurf; Wirkung in der Simulation nachgebildet]

```diff
   async function json(prompt, o = {}) {
     const cp = KT.checkpoint;
-    if (!crypto.subtle) return request(prompt, o);
+    if (!crypto.subtle) { if (KT.batch && KT.batch.collecting) throw { code: 'batch_unavailable' }; return request(prompt, o); }
     const images = …;
     const key = …;                       // unverändert
     if (!o.fresh) {
       const hit = memo.get(key) || (cp && cp.data[key]);
       if (hit) {
-        try { const r = validate(structuredClone(hit), o.step, o.expect); reused.push(…); return r; }
+        try { const r = validate(structuredClone(hit), o.step, o.expect); reused.push(…); if (KT.batch) KT.batch.hit(key); return r; }
         catch (e) { memo.delete(key); }
       }
     }
+    // Sammelmodus: nie live fragen (S1) – Anfrage vormerken, Ablauf dieser Arbeit still anhalten
+    if (KT.batch && KT.batch.collecting) await KT.batch.defer(key, prompt, o); // wirft immer
     const result = await request(prompt, o);
```

### 9.3 Anfragekörper herauslösen (verhaltensneutraler Umbau) [Entwurf]

Damit Batch und live **denselben** Körper bauen, werden zwei Teile herausgelöst. Die Abnahme erfolgt über alle bestehenden Regressions-Simulationen: Die Anfrage-Protokolle müssen identisch bleiben.

```js
  // aus request(): Optionen aus dem Auftrag ableiten (Modell/Aufwand über route(), Bilder, Ausgaberahmen, Cache)
  function optsFor(o) {
    const plan = route(o), opts = { modelTier: o.tier || 'complex', step: o.step };
    if (plan.managed) opts.routeModel = plan.model;
    if (plan.effort) opts.effort = plan.effort;
    if (o.images && o.images.length) opts.images = o.images;
    if (bigSteps.has(o.step)) opts.bigOut = true;
    if (o.cache === false) opts.cache = false;
    if (o.cacheImages && AI.mode === 'schluessel') opts.cacheImages = true;
    return { opts, plan };
  }
  // aus complete(): Körper bauen (unverändert; stream bleibt drin, der Batch entfernt ihn)
  async function buildBody(c, prompt, o = {}, maxTok = o.bigOut ? 64000 : 32000) {
    const anth = c.art !== 'openai';
    const content = [];
    for (const b of o.images || []) { /* … wie bisher … */ }
    if (anth && o.cacheImages && content.length) content[content.length - 1].cache_control = { type: 'ephemeral' };
    /* … Aufteilung am Marker wie bisher … */
    const body = { model: o.routeModel || c.model, stream: true, messages: [{ role: 'user', content }] };
    if (!anth && o.routeModel && o.effort) body.reasoning_effort = o.effort;
    if (!anth && !o.noUsage) body.stream_options = { include_usage: true };
    if (anth) body.max_tokens = o.maxTokens || maxTok;
    if (anth && o.effort && !o.noEffort) body.output_config = { effort: o.effort };
    return { anth, body, content };
  }
  // complete() beginnt dann mit:  const { anth, body, content } = await buildBody(c, prompt, o, maxTok);
  // request() nutzt:              const { opts, plan } = optsFor(o); opts.signal = ctl.signal; const eff = plan.effort;
  // init():                       AI.conn = c;   (Verbindung für den Batch merken)
```

### 9.4 Sammler `KT.batch` (im ai-Teil) [Entwurf]

```js
  const BATCH = KT.batch = {
    collecting: false, job: null, round: null,
    begin(job) { this.job = job; this.round = { reqs: new Map(), hits: new Map(), deferred: new Set(), failed: new Map() }; this.collecting = true; },
    end() { this.collecting = false; const r = this.round; this.round = null; return r; },
    hit(key) {
      if (!this.collecting) return;
      const w = KT.S.workId, H = this.round.hits;
      if (!H.has(w)) H.set(w, new Set());
      H.get(w).add(key);
    },
    fail(w, e) { if (this.round) this.round.failed.set(w, e); },
    dropWork(w, R = this.round) { for (const [k, q] of R.reqs) { q.works.delete(w); if (!q.works.size) R.reqs.delete(k); } },
    async defer(key, prompt, o) {
      const job = this.job, R = this.round, w = KT.S.workId;
      if (o.fresh) throw { code: 'batch_fresh', message: '„Neu“ ist im Batch nicht möglich' };
      const a = job.attempts[key] || { n: 0, why: '' };
      if (a.n >= LIMITS.attempts) throw { code: 'batch_unusable', message: `Antwort (${o.step}) im Batch ${a.n}× unbrauchbar (${a.why})` }; // S7
      R.deferred.add(w);
      if (job.inFlight[key]) {                                                         // S2: schon unterwegs – nicht erneut senden,
        const m = job.meta[key];                                                       //     aber die Antwort auch dieser Arbeit zuordnen
        if (m && !m.works.includes(w)) m.works.push(w);
        throw { code: 'cancelled', deferred: true };
      }
      let q = R.reqs.get(key);
      if (!q) {
        const { opts } = optsFor(o);
        if (a.why === 'abgeschnitten') opts.bigOut = true;                     // wie live: größerer Ausgaberahmen
        const { body } = await buildBody(AI.conn, prompt, opts);
        q = { key, step: o.step, works: new Set(), line: batchLine(AI.vendor, key, body) };  // batchLine: Anhang A
        if (o.expect) job.expect[o.step] = structuredClone(o.expect);         // hängt nur an der (eingefrorenen) Einrichtung
        R.reqs.set(key, q);
      }
      q.works.add(w);
      throw { code: 'cancelled', deferred: true };   // alle Abfangstellen im Stapel reichen 'cancelled' still weiter
    }
  };
```

### 9.5 Stapel-Integration [Entwurf]

```js
  // in stapelRun(opt = {}): Status 'batch' mit abarbeiten; Zurückstellung ≠ Fehler
  const todo = (x) => x.status === 'wartet' || x.status === 'fehler' || (opt.batch && x.status === 'batch');
  …
  } catch (e) {
    const B = KT.batch, R = B && B.round;
    if (opt.batch && R && R.deferred.has(r.id) && !R.failed.has(r.id)) { r.status = 'batch'; r.err = ''; }
    else { r.status = 'fehler'; r.err = String((e && e.message) || e).slice(0, 140); if (opt.batch && R) B.dropWork(r.id); } // S9
  }
  // stapelLoad(): 'batch' bleibt 'batch' (nicht auf 'wartet' setzen)
  // runCorrection0():  S.erfahrung = KT.batch && KT.batch.collecting ? KT.batch.job.erfahrung : erfahrungText();   // S5

  // eine Runde
  async function batchRound() {
    const job = BJ.load();
    const why = BJ.changed(job);                       // S5: Einrichtung/Version/Anbieter/Modell/Endpunkt
    if (why) return BJ.pause(job, why);
    let R;
    KT.batch.begin(job);
    try { await stapelRun({ batch: true }); } finally { R = KT.batch.end(); }
    for (const r of STAPEL.list.filter((x) => x.status === 'batch')) {
      const ans = job.answered[r.id] || [], hit = [...(R.hits.get(r.id) || [])];
      const drift = driftOf(ans, hit);                 // S6
      const mine = [...R.reqs.values()].filter((q) => q.works.has(r.id)).length;
      const st = job.stats[r.id] = job.stats[r.id] || { rounds: 0, total: 0 };
      st.rounds++; st.thisRound = mine; st.total += mine;
      const stop = drift.length ? 'Eingaben haben sich verändert' : overLimit(st);   // S8
      if (stop) { r.status = 'fehler'; r.err = 'Batch angehalten: ' + stop; KT.batch.dropWork(r.id, R); await stPut(r); }
    }
    BJ.save(job);
    if (!R.reqs.size) return BJ.finishIfDone(job);
    await BJ.submit(job, [...R.reqs.values()]);       // 9.6
  }
```

### 9.6 Auftrag speichern, senden, wiederfinden [Entwurf]

```js
  // Auftrag in localStorage (klein: Kennungen, Zähler; keine Inhalte). localStorage schreibt synchron → S3.
  const BJ_KEY = 'kt-batch-v1';
  // { v:1, vendor, model, base, appVersion, sig, erfahrung, t0, status, round,
  //   subs:[{ nonce, t, n, keys, state, id, files }], inFlight:{key:nonce}, attempts:{key:{n,why}},
  //   meta:{key:{step, works}}, expect:{step:…}, answered:{workId:[keys]}, stats:{workId:{rounds,total}} }

  async function submit(job, reqs) {
    const lines = reqs.map((q) => q.line);
    for (const part of chunkLines(lines, 20e6, 1000)) {           // Anhang A; iPad-Speicher
      const sub = { nonce: rnd(), t: Date.now(), n: part.length, keys: part.map((L) => L.custom_id), state: 'sendet' };
      for (const q of reqs) if (sub.keys.includes(q.key)) job.meta[q.key] = { step: q.step, works: [...q.works] };
      for (const k of sub.keys) job.inFlight[k] = sub.nonce;
      job.subs.push(sub); BJ.save(job);                            // Absicht VOR dem Senden (S3)
      try {
        sub.id = await API[job.vendor].create(AI.conn, part, sub.nonce, sub, job);
        sub.state = 'läuft';
      } catch (e) {
        const klar = e && e.status >= 400 && e.status < 500;       // eindeutig abgelehnt → nichts angelegt
        sub.state = klar ? 'abgelehnt' : 'unklar';
        if (klar) for (const k of sub.keys) delete job.inFlight[k];
        BJ.save(job);
        throw e;                                                   // kein automatisches Neusenden
      }
      BJ.save(job);
    }
  }
  // nach Neuladen/Netzfehler: Teilpakete im Zustand 'sendet'/'unklar' beim Anbieter suchen (findOwnBatch, Anhang A)
  async function reconcile(job) {
    const open = job.subs.filter((s) => s.state === 'sendet' || s.state === 'unklar');
    if (!open.length) return;
    const list = await API[job.vendor].list(AI.conn);
    for (const sub of open) {
      const { found, ambiguous } = findOwnBatch(job.vendor, list, sub);
      if (found) { sub.id = found.id; sub.state = 'läuft'; }
      else if (ambiguous || Date.now() - sub.t > 15 * 60e3) sub.state = 'frage';   // Lehrkraft entscheidet: „erneut senden?“
    }
    BJ.save(job);
  }

  // Schnittstellen (call/headersOf wie bisher; OpenAI-Upload ohne content-type, damit der Browser die Grenze setzt)
  const API = {
    anthropic: {
      create: async (c, lines) => (await (await call(c, '/messages/batches', { method: 'POST', body: JSON.stringify({ requests: lines }) })).json()).id,
      status: async (c, id) => { const j = await (await call(c, '/messages/batches/' + id, { method: 'GET' })).json(); return { ended: j.processing_status === 'ended', counts: j.request_counts }; },
      results: async (c, sub) => (await call(c, '/messages/batches/' + sub.id + '/results', { method: 'GET' })).text(),
      list: async (c) => ((await (await call(c, '/messages/batches?limit=20', { method: 'GET' })).json()).data) || [],
      cancel: (c, sub) => call(c, '/messages/batches/' + sub.id + '/cancel', { method: 'POST' }),
      cleanup: (c, sub) => call(c, '/messages/batches/' + sub.id, { method: 'DELETE' })
    },
    openai: {
      async create(c, lines, nonce, sub, job) {
        const fd = new FormData();
        fd.append('purpose', 'batch');
        fd.append('file', new Blob([toJsonl(lines)], { type: 'application/jsonl' }), 'kika.jsonl');
        const f = await (await call(c, '/files', { method: 'POST', headers: { authorization: 'Bearer ' + c.key }, body: fd })).json();
        sub.files = { in: f.id }; BJ.save(job);                    // zum Aufräumen merken
        try {
          return (await (await call(c, '/batches', { method: 'POST', body: JSON.stringify({ input_file_id: f.id, endpoint: '/v1/chat/completions', completion_window: '24h', metadata: { kika: nonce } }) })).json()).id;
        } catch (e) { if (e && e.status >= 400 && e.status < 500) call(c, '/files/' + f.id, { method: 'DELETE' }).catch(() => {}); throw e; }
      },
      status: async (c, id) => { const j = await (await call(c, '/batches/' + id, { method: 'GET' })).json(); return { ended: ['completed', 'expired', 'cancelled', 'failed'].includes(j.status), failed: j.status === 'failed', out: j.output_file_id, err: j.error_file_id, counts: j.request_counts }; },
      async results(c, sub, st) { let t = ''; for (const f of [st.out, st.err]) if (f) t += (await (await call(c, '/files/' + f + '/content', { method: 'GET' })).text()) + '\n'; sub.files.out = st.out; sub.files.err = st.err; return t; },
      list: async (c) => ((await (await call(c, '/batches?limit=20', { method: 'GET' })).json()).data) || [],
      cancel: (c, sub) => call(c, '/batches/' + sub.id + '/cancel', { method: 'POST' }),
      async cleanup(c, sub) { for (const f of Object.values(sub.files || {})) if (f) await call(c, '/files/' + f, { method: 'DELETE' }).catch(() => {}); }
    }
  };
```
Hinweis: `httpErr()` liefert heute `{ code, status, message }`. `status` ist für die Unterscheidung „klar abgelehnt“ und „unklar“ schon vorhanden.

### 9.7 Ergebnisse einspielen (wiederholbar) [Entwurf]

```js
  async function importSub(job, sub, st) {
    const text = await API[job.vendor].results(AI.conn, sub, st);   // ganz laden, dann verarbeiten
    const { out } = parseResults(job.vendor, text);                  // Anhang A
    const mine = new Set(sub.keys);
    for (const res of out) {
      if (!mine.has(res.id)) continue;                               // fremde Kennung
      const meta = job.meta[res.id];
      if (res.billed) logUsageOnce(job, sub, meta, res);              // useNote({… batch:true, bid: sub.id+':'+res.id}) nur, wenn bid neu
      let val = null, why = res.why;
      if (res.ok) { try { val = validate(parseJson(res.text), meta.step, job.expect[meta.step]); } catch (e) { why = e.why || 'unbrauchbar'; } }
      if (val) {
        for (const w of meta.works) await putPartial(w, res.id, val); // r.partial[key] = val; stPut(r)
        for (const w of meta.works) { const a = job.answered[w] = job.answered[w] || []; if (!a.includes(res.id)) a.push(res.id); }
        delete job.attempts[res.id];
      } else if (res.fatal) await failWorks(meta.works, why);           // Status 'fehler', Text wie live (errText)
      else if (!res.free) job.attempts[res.id] = { n: ((job.attempts[res.id] || {}).n || 0) + 1, why };
    }
    for (const k of sub.keys) delete job.inFlight[k];                // auch Schlüssel ohne Ergebniszeile wieder frei
    sub.state = 'importiert'; BJ.save(job);                          // erst NACH dem Speichern aller Ergebnisse
    API[job.vendor].cleanup(AI.conn, sub).catch(() => {});           // Daten beim Anbieter löschen
  }
  // Nachsehen: alle 90 s bei sichtbarer Seite + beim Öffnen/Zurückkehren. Sind alle Teilpakete eingespielt → batchRound().
```

### 9.8 Kostenanzeige [Entwurf]

```diff
-  const eurOf = (e) => { const [pi, po, pr] = …; return (USD_EUR * (…)) / 1e6; };
+  const eurOf = (e) => { const [pi, po, pr] = …; return (e.batch ? 0.5 : 1) * (USD_EUR * (…)) / 1e6; };
```
In der Aufschlüsselung eine eigene Zeile bzw. Markierung „Batch“. Das ist die gemessene Grundlage für den Vergleich in Phase 4.

### 9.9 Selbsttest vor dem ersten Senden (S11) [Entwurf]

```js
  async function selfTest(r) {                         // erste Arbeit, Seite 1, zweimal aufbereiten
    const h = [];
    for (let i = 0; i < 2; i++) {
      clearExam();
      await addPageFiles([new File([r.file], r.name, { type: 'application/pdf' })]);
      const pc = await pageCanvas(S.pages[0]);
      const imgs = await KT.AI.pageImages(pc, KT.AI.maxImages());
      KT.AI.free(pc);
      h.push(await Promise.all(imgs.map(async (b) => KT.AI.digestBytes(await b.arrayBuffer()))));
    }
    clearExam();
    return JSON.stringify(h[0]) === JSON.stringify(h[1]);
  }
```

---

## 10. Umsetzungsplan und Tests

| Phase | Inhalt | Kosten | Abnahme |
|---|---|---|---|
| **0 Machbarkeit** | Kleine Testseite (nicht in KI-KA; vom selben Ursprung wie KI-KA, also GitHub Pages, und danach wieder entfernt): 1 Mini-Anfrage („Antworte nur {"ok":true}“, kleinstes Modell) als Batch anlegen, Status abfragen, Ergebnis laden, löschen. Je Anbieter, auf Mac-Safari und iPad. | < 1 Cent je Anbieter, **nur mit Freigabe**; die Lehrkraft führt sie mit eigenem Schlüssel aus | Alle Endpunkte im Browser erreichbar (CORS); Felder wie in Abschnitt 3 |
| 1 Umbau | `optsFor`/`buildBody` herauslösen, `AI.conn` | keine | Alle Regressions-Simulationen (ALL, OAI, FIX, MAP, UI, VB, ERR, STR, NEU) **ohne Abweichung** |
| 2 Kern | `runTasks`-Änderung, `KT.batch`, Stapel-Status, Auftrag, Senden, Abgleich, Einspielen, Sicherungen | keine | Neue Simulation „BATCH“ mit nachgebildeten Batch-Endpunkten (siehe unten) |
| 3 Bedienung | Knopf, Start-Dialog, Statuszeile, Abbrechen, „Rest normal fertigstellen“, Kostenzeile | keine | Bildschirmfotos iPad-Breite und Mac |
| **4 Praxistest** | 2–3 echte Arbeiten: einmal normal, einmal per Batch | echte Kosten, **nur mit Freigabe** | Kosten je Arbeit vergleichen; Ergebnisse sichten (nicht als Qualitätsnachweis) |
| 5 Optional | 1-h-Cache auf dem Regeltext im Batch messen | gering, mit Freigabe | Cache-Treffer in den Nutzungsdaten |

**Simulation „BATCH“ (Phase 2), Fälle:**
- Normaler Ablauf über 6 Runden: Ergebnis identisch mit dem Live-Lauf.
- 3 Arbeiten mit unterschiedlicher Seitenzahl.
- Doppelklick auf Start.
- Neuladen direkt nach dem Senden (Antwort auf `POST` verworfen) → Abgleich über die Liste → kein zweites Senden.
- Mehrdeutige Liste → Frage.
- Klar abgelehnt (400) und unklar (Netz, 5xx).
- Ergebniszeilen: abgeschnitten, kaputtes JSON, `refusal`, `invalid_request_error`, `overloaded`, `expired`, `canceled`, fremde `custom_id`, gemischte Reihenfolge.
- Gesamter Batch `expired` mit Teilergebnissen.
- Einrichtung, App-Version, Anbieter oder Modell zwischen Runden geändert → Pause.
- Drift (Bildwiedergabe künstlich verändert) → Arbeit angehalten, nichts gesendet.
- Grenzen S8 überschritten.
- Absturz mitten im Einspielen → Wiederholung ohne doppelte Kosteneinträge.
- Zwei Tabs.
- Batch abbrechen.
- „Rest normal fertigstellen“.
- OpenAI-Weg vollständig: Hochladen, Anlegen, Ausgabe- und Fehlerdatei, Aufräumen.
- Kostenanzeige mit Faktor 0,5.
- Alte Stapel-Einträge und Sicherungen laden unverändert.

---

## 11. Offene Punkte und Unsicherheiten

1. **CORS der Batch-Endpunkte** (Anthropic und OpenAI) ist nicht dokumentiert. Ohne Phase 0 nicht bauen.
2. **OpenAI-Details** konnten nicht direkt in der Doku gelesen werden: Felder, Abrechnung bei `expired`, Löschen der Dateien.
3. **Bytegleiche Bildwiedergabe in Safari** ist ungeprüft (nur Chromium). Abgesichert durch S11 und S6, aber wenn sie nicht hält, ist Batch auf dem iPad nicht nutzbar.
4. **Tatsächliche Ersparnis:** Der Batch-Preis ist halbiert. Die heutige Zwischenspeicher-Ersparnis (Bilder Abschrift→Gegenlesen, Regeltexte über Abschnitte und Arbeiten) fällt aber weitgehend weg. Die Netto-Ersparnis ist erst nach Phase 4 bekannt.
5. **Dauer:** etwa 6 Runden mit meist unter 1 Stunde, aber ohne Zusage. Für „heute noch fertig“ ungeeignet.
6. **Anthropic-Abgleich nach Absturz** läuft über Zeitfenster und Anzahl, weil es kein Metadatenfeld gibt. Bei Mehrdeutigkeit wird gefragt.
7. Ob `cache_control` im Batch (1-h-Cache auf dem Regeltext) sich lohnt, wird später gemessen (Phase 5).
8. **Speicher auf dem iPad bei sehr großen Klassensätzen im Modus „Intensiv“:** Teilpakete von 20 MB sind eine Schätzung, im Praxistest beobachten.

---

## 12. Prüfauftrag für eine zweite KI

Bitte kritisch prüfen und Befunde mit Fundstelle begründen:

1. **Zurückstellung:** Gibt es im Stapelablauf (`stapelRun` → `runTranscription` → `rereadLines`/`gegenlesen` → `runCorrection0` → `runZweit`/`finishLight`) eine Abfangstelle, die `{ code: 'cancelled', deferred: true }` **nicht** still weiterreicht? Eine solche Stelle würde Folgeanfragen auf Ersatzdaten auslösen.
2. **Schlüssel vollständig?** Beeinflusst etwas die Antwort, das *nicht* im Schlüssel steht und sich zwischen Runden ändern kann? Bekannt und gewollt: `max_tokens`, `cache_control`, `bigSteps`.
3. **Idempotenz beim Senden (9.6):** Gibt es eine Lücke, in der doppelt gesendet werden kann? Ist die Unterscheidung „klar abgelehnt (4xx)“ und „unklar“ richtig?
4. **Einspielen (9.7):** Ist die Reihenfolge Speichern → „importiert“ → Aufräumen absturzsicher? Ist die Entdoppelung der Kosteneinträge ausreichend?
5. **Sicherungen S5–S8:** Reichen sie gegen Kostenschleifen? Gibt es einen legitimen Ablauf, den die Drift-Sicherung fälschlich stoppt (z. B. Teilerfolge beim Nachlesen, genaueres Lesen einer Seite)?
6. **Fakten Abschnitt 3** gegen die aktuelle Doku von Anthropic und OpenAI prüfen, besonders OpenAI-Abrechnung bei `expired`/`cancelled`, Dateiablauf und `metadata`.
7. **Safari/iPad:** `localStorage` synchron? Web Locks verfügbar? Speichergrenzen, Verhalten im Hintergrund, `FormData` mit Blob-Upload?
8. **Alternativen:** Ist C wirklich sicherer als B? Übersehene Wege (z. B. Batch nur für einzelne Schritte)?
9. **Fehlerfälle (8):** Fehlt etwas?
10. **Hilfsfunktionen (Anhang A):** Logikfehler, Randfälle (leere Antworten, `stop_reason` `pause_turn`, gemischte Text- und Denkblöcke)?

---

## Anhang A: Hilfsfunktionen `bausteine.js` [getestet]

```js
/* Reine Hilfsfunktionen für den Batch-Betrieb (ohne Netz, ohne DOM). In KI-KA kämen sie in den ai-Teil.
   Browser-tauglich (auch Safari/iPad): kein Lookbehind, keine Node-Module. */
'use strict';

// Kennung einer Anfrage im Batch = Cache-Schlüssel aus json() (SHA-256, 64 Hex-Zeichen).
// Anthropic verlangt ^[a-zA-Z0-9_-]{1,64}$ – der Schlüssel passt genau. Alles andere wird abgelehnt statt umgebaut.
const CID = /^[a-f0-9]{64}$/;
function customIdOf(key) {
  if (!CID.test(String(key))) throw new Error('Ungültiger Schlüssel für custom_id');
  return String(key);
}

// Aus dem fertigen Live-Anfragekörper eine Batch-Zeile machen. Nur Streaming-Felder fallen weg;
// Modell, Aufwand, max_tokens, Inhalt bleiben bytegleich. Zwischenspeicher-Marken (cache_control) werden
// entfernt (bringen im Batch über Runden hinweg nichts, kosten aber Schreibaufschlag) – der Schlüssel ändert sich dadurch nicht.
function stripCache(content) {
  return content.map((b) => { if (!b || !b.cache_control) return b; const c = Object.assign({}, b); delete c.cache_control; return c; });
}
function batchLine(vendor, key, body) {
  const p = JSON.parse(JSON.stringify(body));
  delete p.stream; delete p.stream_options;
  if (p.messages) p.messages = p.messages.map((m) => (Array.isArray(m.content) ? Object.assign({}, m, { content: stripCache(m.content) }) : m));
  if (vendor === 'anthropic') return { custom_id: customIdOf(key), params: p };
  if (vendor === 'openai') return { custom_id: customIdOf(key), method: 'POST', url: '/v1/chat/completions', body: p };
  throw new Error('Batch nur für Anthropic oder OpenAI');
}

// In Pakete teilen: höchstens maxBytes (Standard 20 MB, Grenze der Anbieter: 256 MB / 200 MB) und maxN Anfragen.
// Eine einzelne Zeile über maxBytes ist ein Fehler (nicht stillschweigend weglassen).
function chunkLines(lines, maxBytes = 20e6, maxN = 1000) {
  const out = []; let cur = [], size = 0;
  for (const L of lines) {
    const n = JSON.stringify(L).length + 1; // Base64/ASCII: Zeichen ≈ Bytes
    if (n > maxBytes) throw new Error('Eine Anfrage ist größer als ein Paket: ' + L.custom_id.slice(0, 8));
    if (cur.length && (size + n > maxBytes || cur.length >= maxN)) { out.push(cur); cur = []; size = 0; }
    cur.push(L); size += n;
  }
  if (cur.length) out.push(cur);
  return out;
}
const toJsonl = (lines) => lines.map((L) => JSON.stringify(L)).join('\n') + '\n';

// Ergebniszeilen beider Anbieter auf eine Form bringen:
// { id, ok, text, stop, usage:{in,out,cw,cr}|null, billed, retry, fatal, why }
//  ok    – Text liegt vor und wurde regulär beendet (end_turn/stop)
//  billed – Anbieter berechnet die Anfrage (auch bei abgeschnittener/unbrauchbarer Antwort)
//  retry – darf in der nächsten Runde erneut angefragt werden (zählt als Versuch, außer nicht berechnet)
//  fatal – nicht wiederholen (Anfrage selbst fehlerhaft oder abgelehnt)
function normAnthropic(line) {
  const r = line && line.result, id = line && line.custom_id;
  if (!r) return { id, ok: false, billed: false, retry: false, fatal: true, why: 'unlesbar' };
  if (r.type === 'succeeded') {
    const m = r.message || {}, u = m.usage || {};
    const text = (m.content || []).filter((b) => b && b.type === 'text').map((b) => b.text || '').join('');
    const usage = { in: u.input_tokens || 0, out: u.output_tokens || 0, cw: u.cache_creation_input_tokens || 0, cr: u.cache_read_input_tokens || 0 };
    const stop = m.stop_reason || '';
    if (stop === 'refusal') return { id, ok: false, text, stop, usage, billed: true, retry: false, fatal: true, why: 'abgelehnt' };
    if (stop === 'max_tokens') return { id, ok: false, text, stop, usage, billed: true, retry: true, fatal: false, why: 'abgeschnitten' };
    if (!text.trim()) return { id, ok: false, text, stop, usage, billed: true, retry: true, fatal: false, why: 'leer' };
    return { id, ok: stop === 'end_turn' || stop === 'stop_sequence', text, stop, usage, billed: true, retry: true, fatal: false, why: stop === 'end_turn' || stop === 'stop_sequence' ? '' : 'abgebrochen' };
  }
  if (r.type === 'errored') {
    const t = (r.error && r.error.error && r.error.error.type) || (r.error && r.error.type) || '';
    return { id, ok: false, billed: false, retry: t !== 'invalid_request_error', fatal: t === 'invalid_request_error', why: 'Fehler ' + t };
  }
  // canceled / expired: nicht berechnet, kein Versuch verbraucht
  return { id, ok: false, billed: false, retry: true, fatal: false, free: true, why: r.type };
}
function normOpenAI(line) {
  const id = line && line.custom_id;
  if (line && line.error) {
    const code = String(line.error.code || '');
    // abgelaufen/abgebrochen: nicht berechnet, kein Versuch verbraucht (wie bei Anthropic expired/canceled)
    return { id, ok: false, billed: false, retry: true, fatal: false, free: /expired|cancel/.test(code), why: 'Fehler ' + code };
  }
  const res = line && line.response, b = res && res.body;
  if (!res || res.status_code !== 200 || !b) {
    const st = res && res.status_code;
    return { id, ok: false, billed: false, retry: st !== 400, fatal: st === 400, why: 'HTTP ' + (st || '?') };
  }
  const ch = (b.choices || [])[0] || {}, u = b.usage || {};
  const text = (ch.message && typeof ch.message.content === 'string') ? ch.message.content : '';
  const cached = (u.prompt_tokens_details && u.prompt_tokens_details.cached_tokens) || 0;
  const usage = { in: (u.prompt_tokens || 0) - cached, out: u.completion_tokens || 0, cw: 0, cr: cached };
  const stop = ch.finish_reason || '';
  if (stop === 'content_filter') return { id, ok: false, text, stop, usage, billed: true, retry: false, fatal: true, why: 'abgelehnt' };
  if (stop === 'length') return { id, ok: false, text, stop, usage, billed: true, retry: true, fatal: false, why: 'abgeschnitten' };
  if (!text.trim()) return { id, ok: false, text, stop, usage, billed: true, retry: true, fatal: false, why: 'leer' };
  return { id, ok: stop === 'stop', text, stop, usage, billed: true, retry: true, fatal: false, why: stop === 'stop' ? '' : 'abgebrochen' };
}
function parseResults(vendor, jsonl) {
  const out = [], bad = [];
  for (const raw of String(jsonl).split('\n')) {
    const s = raw.trim(); if (!s) continue;
    let j; try { j = JSON.parse(s); } catch (e) { bad.push(s.slice(0, 80)); continue; }
    out.push(vendor === 'anthropic' ? normAnthropic(j) : normOpenAI(j));
  }
  return { out, bad };
}

// Nach einem Absturz zwischen „Senden“ und „Kennung gespeichert“: den eigenen Batch beim Anbieter wiederfinden.
// OpenAI: eindeutig über metadata.kika (Zufallswert). Anthropic: keine Metadaten – Zeitfenster + Anzahl;
// nur bei genau einem Treffer übernehmen, sonst die Lehrkraft fragen (nie automatisch neu senden).
function findOwnBatch(vendor, list, intent) {
  const t0 = intent.t / 1000;
  const hits = (list || []).filter((b) => {
    if (vendor === 'openai') return b && b.metadata && b.metadata.kika === intent.nonce;
    const c = b && Date.parse(b.created_at) / 1000, rc = (b && b.request_counts) || {};
    const n = (rc.processing || 0) + (rc.succeeded || 0) + (rc.errored || 0) + (rc.canceled || 0) + (rc.expired || 0);
    return c >= t0 - 120 && c <= t0 + 900 && n === intent.n;
  });
  return hits.length === 1 ? { found: hits[0] } : { found: null, ambiguous: hits.length > 1 };
}

// Drift-Sicherung: Jede schon beantwortete Anfrage einer Arbeit muss beim nächsten Durchlauf wieder abgefragt werden
// (der Ablauf ist deterministisch). Fehlt eine, haben sich Eingaben geändert (Einrichtung, App-Version, Bildwiedergabe) –
// dann für diese Arbeit nichts Neues senden.
function driftOf(answeredKeys, hitKeys) {
  const hit = new Set(hitKeys);
  return answeredKeys.filter((k) => !hit.has(k));
}

// Sicherungen gegen Kostenschleifen: Obergrenzen je Arbeit
const LIMITS = { rounds: 10, perRound: 40, total: 80, attempts: 2 };
function overLimit(stat) {
  if (stat.rounds > LIMITS.rounds) return 'zu viele Runden';
  if (stat.thisRound > LIMITS.perRound) return 'zu viele Anfragen in einer Runde';
  if (stat.total > LIMITS.total) return 'zu viele Anfragen insgesamt';
  return '';
}

if (typeof module !== 'undefined') module.exports = { customIdOf, batchLine, chunkLines, toJsonl, normAnthropic, normOpenAI, parseResults, findOwnBatch, driftOf, overLimit, LIMITS };
```

## Anhang B: Tests zu Anhang A (8 Tests, alle bestanden)

```js
const assert = require('assert');
const B = require('./bausteine.js');
const K = 'a'.repeat(64), K2 = 'b'.repeat(64);
let n = 0; const t = (name, f) => { f(); n++; console.log('ok', name); };

t('custom_id: gültig/ungültig', () => {
  assert.strictEqual(B.customIdOf(K), K);
  assert.ok(/^[a-zA-Z0-9_-]{1,64}$/.test(B.customIdOf(K)));
  assert.throws(() => B.customIdOf('x'.repeat(64)));
  assert.throws(() => B.customIdOf(K + 'a'));
});
t('batchLine Anthropic: ohne stream/cache_control, sonst gleich', () => {
  const body = { model: 'claude-sonnet-5-5', stream: true, max_tokens: 32000, output_config: { effort: 'medium' }, messages: [{ role: 'user', content: [{ type: 'image', source: { type: 'base64', media_type: 'image/jpeg', data: 'QUJD' }, cache_control: { type: 'ephemeral' } }, { type: 'text', text: 'Hallo' }] }] };
  const L = B.batchLine('anthropic', K, body);
  assert.strictEqual(L.custom_id, K);
  assert.ok(!('stream' in L.params));
  assert.ok(!L.params.messages[0].content[0].cache_control);
  assert.deepStrictEqual(L.params.messages[0].content[0].source, body.messages[0].content[0].source);
  assert.strictEqual(L.params.max_tokens, 32000); assert.deepStrictEqual(L.params.output_config, { effort: 'medium' });
  assert.ok(body.stream && body.messages[0].content[0].cache_control, 'Original unverändert');
});
t('batchLine OpenAI: Format /v1/chat/completions', () => {
  const L = B.batchLine('openai', K, { model: 'gpt-6.2-sol', stream: true, stream_options: { include_usage: true }, reasoning_effort: 'medium', messages: [{ role: 'user', content: [{ type: 'text', text: 'x' }] }] });
  assert.deepStrictEqual(Object.keys(L), ['custom_id', 'method', 'url', 'body']);
  assert.strictEqual(L.url, '/v1/chat/completions');
  assert.ok(!('stream' in L.body) && !('stream_options' in L.body));
  assert.throws(() => B.batchLine('custom', K, {}));
});
t('chunkLines: Größe und Anzahl', () => {
  const mk = (i, sz) => ({ custom_id: String(i).padStart(64, '0'), params: { d: 'x'.repeat(sz) } });
  const lines = Array.from({ length: 10 }, (_, i) => mk(i, 300));
  const c = B.chunkLines(lines, 1000, 1000);
  assert.ok(c.length > 1 && c.every((x) => B.toJsonl(x).length <= 1000 + x.length));
  assert.strictEqual(c.flat().length, 10);
  assert.deepStrictEqual(c.flat().map((x) => x.custom_id), lines.map((x) => x.custom_id), 'Reihenfolge erhalten');
  assert.strictEqual(B.chunkLines(lines, 1e9, 3).length, 4);
  assert.throws(() => B.chunkLines([mk(1, 5000)], 1000));
});
t('Anthropic-Ergebnisse: alle Fälle', () => {
  const ok = { custom_id: K, result: { type: 'succeeded', message: { content: [{ type: 'thinking', thinking: '' }, { type: 'text', text: '{"a":' }, { type: 'text', text: '1}' }], stop_reason: 'end_turn', usage: { input_tokens: 10, output_tokens: 5, cache_read_input_tokens: 2 } } } };
  const { out, bad } = B.parseResults('anthropic', [ok, { custom_id: K2, result: { type: 'succeeded', message: { content: [{ type: 'text', text: '{"a"' }], stop_reason: 'max_tokens', usage: {} } } },
    { custom_id: K2, result: { type: 'errored', error: { type: 'error', error: { type: 'invalid_request_error', message: 'x' } } } },
    { custom_id: K2, result: { type: 'errored', error: { type: 'error', error: { type: 'overloaded_error' } } } },
    { custom_id: K2, result: { type: 'expired' } }, { custom_id: K2, result: { type: 'canceled' } },
    { custom_id: K2, result: { type: 'succeeded', message: { content: [{ type: 'text', text: 'nein' }], stop_reason: 'refusal', usage: {} } } }].map(JSON.stringify).join('\n') + '\n{kaputt\n');
  assert.strictEqual(bad.length, 1);
  assert.deepStrictEqual([out[0].ok, out[0].text, out[0].usage.in, out[0].usage.cr, out[0].billed], [true, '{"a":1}', 10, 2, true]);
  assert.deepStrictEqual([out[1].ok, out[1].why, out[1].retry, out[1].billed], [false, 'abgeschnitten', true, true]);
  assert.deepStrictEqual([out[2].fatal, out[2].retry, out[2].billed], [true, false, false]);
  assert.deepStrictEqual([out[3].fatal, out[3].retry, out[3].billed], [false, true, false]);
  assert.deepStrictEqual([out[4].free, out[4].billed, out[5].free], [true, false, true]);
  assert.deepStrictEqual([out[6].fatal, out[6].billed, out[6].why], [true, true, 'abgelehnt']);
});
t('OpenAI-Ergebnisse: alle Fälle', () => {
  const ok = { id: 'r1', custom_id: K, response: { status_code: 200, body: { choices: [{ message: { content: '{"a":1}' }, finish_reason: 'stop' }], usage: { prompt_tokens: 100, completion_tokens: 9, prompt_tokens_details: { cached_tokens: 40 } } } }, error: null };
  const { out } = B.parseResults('openai', [ok,
    { custom_id: K2, response: { status_code: 200, body: { choices: [{ message: { content: '{"a' }, finish_reason: 'length' }], usage: {} } } },
    { custom_id: K2, response: { status_code: 400, body: { error: {} } } },
    { custom_id: K2, response: null, error: { code: 'batch_expired', message: 'x' } }].map(JSON.stringify).join('\n'));
  assert.deepStrictEqual([out[0].ok, out[0].usage.in, out[0].usage.cr], [true, 60, 40]);
  assert.deepStrictEqual([out[1].why, out[1].retry, out[1].billed], ['abgeschnitten', true, true]);
  assert.deepStrictEqual([out[2].fatal, out[2].billed], [true, false]);
  assert.deepStrictEqual([out[3].retry, out[3].billed], [true, false]);
  assert.strictEqual(out[3].free, true);
  assert.ok(!B.normOpenAI({ custom_id: K2, error: { code: 'server_error' } }).free);
});
t('Eigenen Batch wiederfinden', () => {
  const t0 = Date.parse('2026-12-17T20:00:00Z');
  const mk = (sec, n) => ({ id: 'b' + sec, created_at: new Date(t0 + sec * 1000).toISOString(), request_counts: { processing: n, succeeded: 0, errored: 0, canceled: 0, expired: 0 } });
  assert.strictEqual(B.findOwnBatch('anthropic', [mk(-3600, 12), mk(5, 12)], { t: t0, n: 12 }).found.id, 'b5');
  assert.strictEqual(B.findOwnBatch('anthropic', [mk(5, 11)], { t: t0, n: 12 }).found, null);
  assert.ok(B.findOwnBatch('anthropic', [mk(5, 12), mk(30, 12)], { t: t0, n: 12 }).ambiguous);
  assert.strictEqual(B.findOwnBatch('openai', [{ id: 'x', metadata: { kika: 'n1' } }, { id: 'y', metadata: { kika: 'n2' } }], { t: t0, n: 3, nonce: 'n2' }).found.id, 'y');
});
t('Drift und Grenzen', () => {
  assert.deepStrictEqual(B.driftOf([K, K2], [K]), [K2]);
  assert.deepStrictEqual(B.driftOf([K], [K, K2]), []);
  assert.strictEqual(B.overLimit({ rounds: 3, thisRound: 12, total: 30 }), '');
  assert.ok(B.overLimit({ rounds: 11, thisRound: 1, total: 1 }));
  assert.ok(B.overLimit({ rounds: 1, thisRound: 41, total: 41 }));
});
console.log(n, 'Tests bestanden');
```

## Anhang C: Kern der Simulation (Sammelmodus nachgebildet)

Das ist der Ersatz für `KT.AI.json` im Testbrowser. Zwischen den Runden werden die vorgemerkten Anfragen über den normalen Weg beantwortet, also mit simulierter KI. Danach läuft der Stapel erneut.

```js
// Auszug aus probe2.js (läuft in Node mit Playwright; pC = Browserseite mit KI-KA, simulierte KI auf Netzebene)
    const c4 = [];
    const pC = await newPage(b, c4);
    await pC.evaluate(({ a, b }) => {
      const St = KT._stapel;
      for (const [id, pdf] of [['batch1', a], ['batch2', b]]) St.STAPEL.list.push({ id, name: id + '.pdf', order: Date.now(), t: Date.now(), status: 'wartet', examNo: 5, file: new Blob([new Uint8Array(pdf)], { type: 'application/pdf' }), snap: null, err: '' });
      const orig = KT.AI.json;
      const hex = (buf) => Array.from(new Uint8Array(buf), (x) => x.toString(16).padStart(2, '0')).join('');
      const dig = async (data) => hex(await crypto.subtle.digest('SHA-256', data));
      const B = window.__B = { on: true, store: new Map(), owner: new Map(), pending: new Map(), hitRun: new Set(), sent: new Map(), orig };
      KT.AI.json = async (prompt, o = {}) => {
        if (!B.on) return orig(prompt, o);
        const imgs = await Promise.all((o.images || []).map(async (x) => dig(await x.arrayBuffer())));
        const k = await dig(new TextEncoder().encode(JSON.stringify([o.step, KT.AI.route(o), prompt, imgs])));
        if (B.store.has(k)) { B.hitRun.add(KT.S.workId + ':' + k); return structuredClone(B.store.get(k)); }
        if (!B.pending.has(k)) B.pending.set(k, { prompt, o: Object.assign({}, o), step: o.step, work: KT.S.workId });
        throw { code: 'cancelled', deferred: true };
      };
    }, { a: [...pdf], b: [...pdf2] });
    const rounds = [];
    let fin = null;
    for (let round = 1; round <= 12; round++) {
      if (process.env.DRIFT && round === 3) await pC.evaluate(() => { KT.S.ewh.aufgaben[0].text = 'Fasse den Text knapp zusammen und nenne die Hauptgedanken.'; });
      const res = await pC.evaluate(async () => { const B = window.__B; B.hitRun.clear(); await KT._stapel.stapelRun(); const L = KT._stapel.STAPEL.list; const norm = (s) => s && { texts: s.pages.map((x) => x.text), marks: (s.marks || []).map((m) => [m.kind, m.art, m.stil, (m.segs || []).map((g) => [g.li, g.s, g.e]), m.korrektur || '', !!m.zweifel, !!m.deleted]), points: s.points, reasons: s.reasons, gs: s.gesamtsatz, fb: s.feedback, hints: s.pages.map((x) => x.tr && x.tr.hints) };
        // Drift-Sicherung: beantwortete Anfragen einer Arbeit, die dieser Lauf nicht mehr abgefragt hat
        const drift = {}; for (const [k, w] of B.owner) if (!B.hitRun.has(w + ':' + k)) { const r = L.find((x) => x.id === w); if (r && r.status !== 'fertig') drift[w] = (drift[w] || 0) + 1; }
        return { st: L.map((r) => [r.id, r.status]), fin: Object.fromEntries(L.filter((r) => r.status === 'fertig').map((r) => [r.id, norm(r.snap)])), drift }; });
      if (res.st.every(([, s]) => s === 'fertig')) { fin = res.fin; break; }
      const info = await pC.evaluate(async (round) => {
        const B = window.__B, steps = {}, dup = [];
        for (const [k, it] of B.pending) {
          if (B.sent.has(k)) dup.push(it.step);
          B.sent.set(k, (B.sent.get(k) || 0) + 1);
          steps[it.step] = (steps[it.step] || 0) + 1;
          B.on = false;
          B.store.set(k, await B.orig(it.prompt, Object.assign({}, it.o, { signal: new AbortController().signal, onText: () => {} })));
          B.owner.set(k, it.work);
          B.on = true;
        }
        const n = B.pending.size; B.pending.clear();
        return { round, n, steps, dup };
      }, round);
      rounds.push(info);
      console.log('  Runde', round, JSON.stringify(info.steps), info.dup.length ? 'DOPPELT ' + info.dup : '', '· Status', JSON.stringify(res.st), Object.keys(res.drift).length ? '· DRIFT erkannt ' + JSON.stringify(res.drift) : '');
      if (!info.n) { console.log('  nichts gesammelt, aber nicht fertig → Abbruch'); break; }
    }
```
