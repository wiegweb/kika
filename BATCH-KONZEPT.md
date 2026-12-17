# KI-KA: Batch-Verarbeitung im Korrekturstapel – Konzept zur Prüfung

> **Beendet am 17.12.2026 (KI-KA 10.8.3).** Anthropic sperrt die Batch-Schnittstelle für Aufrufe aus dem Browser; mit Claude ist Batch in KI-KA deshalb nicht möglich. Mit OpenAI wäre es technisch möglich, aber nur mit Modellwechsel und langen Wartezeiten (eine einzelne Mini-Anfrage war nach über einer Stunde noch nicht fertig; ein Klassensatz braucht etwa 6 Runden nacheinander). Für rund 0,35 € Ersparnis je Arbeit lohnt das nicht. Die Testseite und das „Rechenbeispiel: als Batch“ sind wieder entfernt. Erhalten bleibt der verhaltensneutrale Umbau (`buildBody`/`optsFor`, 10.8.2). Das Dokument bleibt als Begründung stehen.

Stand: 17.12.2026 · **Version 2 (nach Zweitprüfung durch eine andere KI)** · Grundlage: KI-KA 10.7.1 (`index.html`, Stand main `7a62eab`)
**Am Code von KI-KA ist noch nichts geändert.** Dieses Dokument ist für die Lehrkraft und zur Gegenprüfung durch eine weitere KI gedacht. Zeilennummern beziehen sich auf `index.html` 10.7.1.
> **Ergebnis des Mini-Tests (17.12.2026, Mac/Safari, Seite auf GitHub Pages):**
> - **Anthropic lässt die Batch-Schnittstelle nicht aus dem Browser zu.** `POST /v1/messages/batches` scheiterte in Safari („Load failed“). Nachgeprüft ohne Schlüssel: Die Vorabanfrage des Browsers (`OPTIONS`) auf `/v1/messages/batches` (ebenso `/v1/files`) beantwortet Anthropic mit **HTTP 400 „Disallowed CORS origin“** und ohne `Access-Control-Allow-Origin`. `/v1/messages` und `/v1/models`, die KI-KA heute nutzt, erlauben den Browser (`Access-Control-Allow-Origin: *`). Weil die Vorabanfrage scheitert, sendet der Browser den eigentlichen Auftrag gar nicht: **Es wurde kein Batch angelegt, es sind keine Kosten entstanden.**
> - **Folge:** Batch mit Claude geht nur über einen eigenen Server zwischen Browser und Anthropic. Das widerspricht der Bauweise von KI-KA (läuft nur im Browser, Schülerarbeiten gehen direkt und nur an den Anbieter). Nicht empfohlen.
> - **OpenAI** lässt den Browser zu: Datei hochladen, Batch anlegen, Liste lesen (Kennung in `metadata` kommt zurück) und Status abfragen liefen in Safari. Ergebnis laden und Löschen blieben ungeprüft. Die eine Mini-Anfrage (gpt-6-luna) war nach 67 Minuten noch „in_progress“.

Die Version 1 wurde von einer anderen KI geprüft. Abschnitt 0a zeigt, welche Befunde stimmen, was daraus geworden ist und was ich anders sehe. Der in Version 1 nur skizzierte Batch-Kern liegt jetzt als **getesteter Code mit simuliertem Anbieter und eingebauten Fehlern** vor (Anhang A und B, 36 Tests).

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
  - Eine Verwechslung zwischen Arbeiten, Seiten oder Schritten ist damit ausgeschlossen, solange die Antwort unter diesem Schlüssel gespeichert wird.
  - Im Batch trägt jede Anfrage zusätzlich eine **externe Kennung** (je Auftrag und Teilpaket neu). Beim Einspielen werden Ergebnisse nur übernommen, wenn alle erwarteten Kennungen vollständig, einmal und ohne Fremde vorliegen.
  - Es gilt dieselbe Antwortprüfung (`validate`) wie im Normalbetrieb.
- **Vorab-Simulation** mit simulierter KI, ohne echte Aufrufe, siehe Abschnitt 6:
  - Das Ergebnis ist identisch mit dem normalen Lauf.
  - Keine Anfrage wurde doppelt gestellt, keine Antwort blieb ungenutzt (in der Simulation).
  - Die Anfragen waren bei wiederholtem Lauf über dasselbe PDF auch nach Neuladen bytegleich (geprüft in Chromium).
  - Eine geänderte Einrichtung mitten im Batch wird erkannt, bevor erneut gesendet würde. **Ausnahme (von der Zweitprüfung gefunden und von mir nachgestellt):** Wird „Gegenlesen“ oder „Zweitkorrektur“ abgeschaltet, bevor deren erste Antwort vorliegt, blieb das unbemerkt und das Ergebnis wich ab. Beides gehört jetzt zur eingefrorenen Einrichtung (S5).
  - Der Batch-Kern (Senden, Wiederfinden, Einspielen) ist mit einem simulierten Anbieter getestet, einschließlich verlorener Antworten, fehlender, beschädigter, doppelter und fremder Ergebniszeilen, Abstürzen mitten im Einspielen und gemischten Modellen. Gegenproben (absichtlich eingebaute Fehler) färben die Tests rot.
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
  - Eine möglicherweise schon gesendete Anfrage wird **nie automatisch erneut gesendet**. Bei Unklarheit hält der Auftrag an und fragt, mit Hinweis auf mögliche Mehrkosten. Eine vollständige Garantie gegen Doppelzahlung ist technisch nicht erreichbar (5.4).
  - Ein Teilpaket wird beim Anbieter erst gelöscht, wenn jede Anfrage einen Endzustand hat und alle Antworten dauerhaft gespeichert sind.
  - Unbrauchbare Antworten höchstens zweimal.
  - Halt bei geänderter Einrichtung, App-Version oder Bildwiedergabe.
  - Obergrenzen je Arbeit und eine einstellbare Kostenobergrenze für den ganzen Auftrag.
  - Dauerhaft fehlgeschlagene Arbeiten werden nicht automatisch erneut aufgenommen.
- **Vor dem Bau (neue Reihenfolge):**
  1. **Kostenvergleich aus den eigenen Nutzungsdaten** (kostenlos, nur Rechnung): Wie viel hätten die schon korrigierten Arbeiten als Batch ohne Zwischenspeicher gekostet? Danach lässt sich entscheiden, ob sich der Umbau lohnt und für welche Schritte.
  2. Mini-Test mit echtem Schlüssel: 1 Anfrage, unter 1 Cent, nur mit ausdrücklicher Freigabe. Er klärt, ob die Batch-Endpunkte direkt aus dem Browser erreichbar sind (Safari/iPad und Mac). Die Doku sagt dazu nichts.

---

## 0a. Zweitprüfung durch eine andere KI: Befunde und was daraus wurde

Die Zweitprüfung hat Version 1 mit dem Quellcode 10.7.1 abgeglichen. Ich habe **jeden Befund selbst nachgeprüft** (Code gelesen, Doku, nachgestellt) und nichts ungeprüft übernommen.

| Nr. | Befund der Zweitprüfung | Meine Bewertung | Maßnahme |
|---|---|---|---|
| 2.1 | Beim Einspielen werden beschädigte oder fehlende Ergebniszeilen ignoriert; das Paket gilt als erledigt und wird gelöscht. Bereits bezahlte Antworten gehen verloren und werden in der nächsten Runde noch einmal bezahlt. | **Bestätigt.** In meinem Entwurf (Abschnitt 9.7, Version 1) wurde `bad` nie ausgewertet, fehlende Kennungen wurden stillschweigend freigegeben. | `classifyResults` prüft Vollständigkeit gegen die gesendeten Kennungen und die Zähler des Anbieters. Bei Lücken: bis zu dreimal neu laden, dann **gesperrt**; nichts löschen, nichts freigeben, nichts neu senden. 8 Tests, Gegenprobe rot. |
| 2.2 | OpenAI: eine Eingabedatei darf nur Anfragen an **ein** Modell enthalten. Mein Paketbau gruppierte nur nach Größe. | **Bestätigt** (OpenAI-Doku laut Suchergebnis: „Each input file can only include requests to a single model“). Mit der Modellsteuerung (klein/normal/groß) wäre das real aufgetreten. | `planParts`/`planItems` gruppieren OpenAI-Anfragen erst nach Modell, dann nach Größe. Der Anbieter-Simulator lehnt gemischte Dateien ab. |
| 2.3 | Anthropic: Wiederfinden nach Absturz über Zeit und Anzahl kann ein falsches Paket treffen. Nur die letzten 20 Batches. | **Bestätigt.** | Bereits einem Teilpaket zugeordnete IDs sind ausgeschlossen; alle Seiten der Liste (`pagedList`); nur eindeutige Treffer, sonst Frage; **externe Kennung je Teilpaket** (Hash aus Auftrag, Paket, Schlüssel) und Prüfung der Kennungen beim Einspielen: Ein falsch zugeordnetes Paket wird dort als „fremde Kennung“ gesperrt. Grenze: Die Kennungen eines noch laufenden Anthropic-Batches sind nicht einsehbar, die Prüfung greift also erst am Ende. |
| 2.4 | „Keine Doppelzahlung“ ist als Garantie nicht erreichbar. | **Bestätigt.** Meine Zusage in Abschnitt 1 und 8 war zu stark. | Zusage umformuliert (siehe 1, 5.4, 8). Realistisches Ziel: **nie automatisch erneut senden**, bei Unklarheit anhalten und mit Kostenhinweis fragen. Auftrag und Absicht in IndexedDB (Speichern wird abgewartet), `localStorage` nur als zusätzliche Spur. |
| 2.5 | Arbeiten im Status `fehler` werden vom Stapel bei jeder Runde wieder aufgenommen (`stapelRun`, Z. 11931) → Kostenschleife. | **Bestätigt** (Z. 11931 nimmt `fehler` auf; mein 9.5 übernahm das). | Eigene Zustände (`wartet`, `batch`, `fertig`, `fehler` = dauerhaft, `stopp` = Sicherheitsstopp). Im Batch nimmt die Runde nur `wartet` und `batch` **und nur Arbeiten aus der beim Start festgeschriebenen Auftragsliste** auf. |
| 2.6 | Speicher auf dem iPad: Der Entwurf sammelt alle Anfragen im Speicher (`R.reqs`), obwohl Abschnitt 7 „sofort senden“ sagt. | **Teilweise bestätigt.** Der Widerspruch im Dokument stimmt. Die Rechnung der Zweitprüfung nimmt 5 Bilder je Seite an; das gilt nur für „Intensiv“ und schwer lesbare Seiten (Standard: 1 Bild je Seite). Eine Messung auf dem iPad fehlt weiterhin. | Anfragen werden **je Arbeit abgeschlossen und in IndexedDB abgelegt** (Zwischenablage, DB-Version 2), nicht alle im Arbeitsspeicher gehalten. Pakete werden daraus gelesen und gesendet. Messung im Praxistest. |
| 3.1 | Eigenen Fehlercode `batch_deferred` statt `cancelled` + Marke. | **Teilweise abgelehnt.** Mehrere Stellen (u. a. Meldung `say(…)` bei `code !== 'cancelled'`) würden einen neuen Code als echten Fehler anzeigen. `cancelled` plus Marke `deferred` ist dort sicher. | Bleibt bei `cancelled` + `deferred: true`. Zusätzlich zählt `R.deferred`/`R.failed` je Arbeit, wie von der Zweitprüfung angemahnt. |
| 3.2 | `vorlageNow()` enthält „Gegenlesen“ (`optCheck`, Z. 8486) und „Zweitkorrektur“ (`optZweit`, Z. 8920) nicht. | **Bestätigt**, und von mir **nachgestellt** (Simulation, 2 Arbeiten): Wird „Gegenlesen“ vor der ersten Gegenlese-Antwort abgeschaltet, meldet die Drift-Sicherung **nichts** und das Ergebnis weicht ab; nach der ersten Antwort erkennt sie es. | S5 erweitert: Gegenlesen, Zweitkorrektur, Nachteilsausgleich, alle Modellrouten, Hash jeder PDF, Prüfungsnummer. Die Erwartung (`expect`) wird **je Anfrage** gespeichert, nicht je Schritt. |
| 3.3 | Drift-Sicherung kann legitime Abläufe stoppen; zehn Runden könnten zu knapp sein. | **Offen.** Die Begründung ist unscharf. In meiner Simulation (mit Nachlesen) gab es keinen Fehlalarm. Der Pfad „schwer lesbare Seite, ganze Seite neu lesen“ ist nicht simuliert. | Zum Testplan (Phase 0c und 3). Ein Sicherheitsstopp ist nicht das Ende: Die Lehrkraft kann die Arbeit ausdrücklich freigeben (weitere Runden). |
| 4 | Anbieterangaben; OpenAI-Aufbewahrung `output_expires_after`; Löschfehler nicht verschlucken. | **Bestätigt.** OpenAI-Hilfe: bei `expired` oder Abbruch wird abgeschlossene Arbeit berechnet. Fehlgeschlagenes Löschen darf nicht verschwinden (mein `.catch(() => {})`). | Löschen wird in `job.cleanup` vermerkt, wiederholt und angezeigt. `output_expires_after`: genaue Form vor dem Bau gegen die Doku prüfen (Abschnitt 11). |
| 5 | Zehn Fehler in den Hilfsfunktionen. | **Alle bestätigt** (UTF-8-Bytes, `message.refusal`, unbekannter Ergebnistyp, `pause_turn`, doppelte Kennungen, Versuchsgrenze, nicht erlaubte Felder, bereits vergebene Batch-IDs, Import, 4xx pauschal). Außerdem 408/409 fälschlich als „abgelehnt“. | Alles behoben und mit Tests und Gegenproben abgesichert (Anhang A/B). |
| 6 | `wake(false)` in `stapelRun` (Z. 11969) beendet die Bildschirm-Sperre nach jeder Sammelrunde. | **Bestätigt.** | Die Sperre hält der **Auftrag**, nicht die einzelne Runde (9.5). Web Locks wirken nur im selben Browser: Zweitgerät lässt sich nicht verhindern, daher Hinweis und Prüfung beim Anbieter vor dem ersten Senden (S4). Mac ist das bevorzugte Gerät für große Batches. |
| 7 | Tatsächliche Ersparnis eher 20–45 %; Kostenvergleich aus den eigenen Daten vorziehen. | **Zustimmung zur Reihenfolge, nicht zur Zahl.** Die 20–45 % sind eine Arbeitshypothese ohne Messung, ich übernehme sie nicht. | **Phase 0a:** Kostenvergleich aus den Nutzungsdaten (`KT.AI.usage`: Schritt, Modell, Tokens, Zwischenspeicher) als Rechenfunktion in der App. |
| 8 | Korrekturtiefe und Verarbeitung getrennt; Kostenobergrenze; im schlimmsten Fall sechs Tage. | **Zustimmung.** 6 Runden × 24 h sind der ungünstigste Fall, das stand nur verkürzt im Dokument. | In 5.5 übernommen (Einstellung „Verarbeitung: Direkt/Sparmodus“, Kostenobergrenze mit Reserve für unbeantwortete Anfragen, Hinweis auf die Höchstdauer). |
| 9 | Datenschutz und API-Schlüssel. | **Teilweise.** Der Schlüssel im Browser ist die bestehende Bauweise von KI-KA, der Batch ändert daran nichts. Sinnvoll sind die Punkte zu Kennungen, Metadaten, Sicherungsdateien und Protokoll. | Externe Kennungen und Metadaten sind Zufallswerte bzw. Hashes ohne Klartext. Der Schlüssel gehört nie in Auftrag oder Sicherung (prüfen, ob die Sicherungsfunktion den neuen Speicher ausschließt). Datenschutzfreigabe der Schule bleibt außerhalb dieses Dokuments. |

**Zusätzlich beim Nachprüfen von mir gefunden (nicht in der Zweitprüfung):**

| Nr. | Befund | Maßnahme |
|---|---|---|
| E1 | **Prüf-Schleife beim Abruf:** `json()` prüft eine eingespielte Antwort beim Abruf erneut mit `o.expect`. Besteht sie dort nicht, würde dieselbe Anfrage erneut gestellt, ohne dass ein Versuch zählt → Kosten bis zur Rundengrenze. | `noteHitFailure` zählt das als Versuch; `expect` wird je Anfrage gespeichert, damit Import und Abruf dasselbe prüfen. |
| E2 | **Datenbankversion:** Ein neuer Speicher in IndexedDB braucht Version 2. Ein alter Tab mit Version 1 blockiert das Upgrade. | `onblocked` behandeln, Meldung „bitte andere KI-KA-Fenster schließen“. Alter Speicher `arbeiten` bleibt unverändert. |
| E3 | Jede Runde rendert die PDFs und Seitenbilder aller Arbeiten neu (Rechenzeit, besonders am iPad). | Im Praxistest messen; Mac bevorzugen. |
| E4 | Gesperrte Teilpakete (`gesperrt`, `frage`) dürfen den Auftrag nicht weiterlaufen lassen, sonst werden Anfragen doppelt gestellt. | Solange ein Teilpaket ungeklärt ist, wird nichts Neues gesendet (S14). |

---

## 1. Ziel und Anforderungen

**Ziel:** Ein Klassensatz (10–15 Arbeiten als PDF im Korrekturstapel) wird über die Batch-Schnittstelle korrigiert. Am Ende liegen die Arbeiten wie heute als „bereit“ im Stapel und werden wie gewohnt geprüft und exportiert.

**Muss:**
1. Ergebnisse dürfen nur der Arbeit und dem Schritt zugeordnet werden, zu dem sie gehören.
2. Keine Anfrage soll doppelt bezahlt werden. Doppelklick, Neuladen, Absturz und Netzabbruch führen nie zu automatischem Neusenden. Ist unklar, ob der Anbieter eine Anfrage angenommen hat, hält der Auftrag an und fragt mit Kostenhinweis. **Eine vollständige Garantie gibt es nicht** (siehe 5.4, Restrisiko).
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
- → Mini-Test vor dem Bau (Abschnitt 10, Phase 1).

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
| S1 | Im Sammelmodus ruft `json()` **nie** `request()` auf. Live geht es nur auf ausdrücklichen Knopfdruck weiter („Rest direkt fertigstellen“, 5.5). | stilles Ausweichen auf vollen Preis |
| S2 | Bereits gesendete Schlüssel (`inFlight`) werden nicht erneut gesendet. Gleiche Anfrage in zwei Arbeiten wird einmal gesendet und beiden zugeordnet. | Doppelzahlung |
| S3 | Vor dem Senden wird die Absicht **dauerhaft** gespeichert (IndexedDB, das Speichern wird abgewartet; Zusatzspur in `localStorage`): Zufallswert, Zeit, Anzahl, Kennungen. Nach Absturz oder Netzfehler wird beim Anbieter nachgesehen (`reconcile`). Übernommen wird nur ein **eindeutiger** Treffer, bereits anderen Paketen zugeordnete Batch-IDs sind ausgeschlossen. Sonst entscheidet die Lehrkraft. Nie automatisch neu senden. | Doppelzahlung nach Absturz |
| S4 | Je Browser nur ein Auftrag (Web Locks plus gespeicherter Zustand). Start-Knopf über die vorhandene Sperre `exclusive`. **Ein zweites Gerät lässt sich nicht verhindern**: Hinweis im Dialog; vor dem ersten Senden wird beim Anbieter nachgesehen, ob schon ein eigener Batch läuft (OpenAI über `metadata`, Anthropic über laufende Batches) und dann gefragt. | Doppelklick, zwei Tabs, zwei Geräte (teilweise) |
| S5 | **Einfrieren beim Start:** Einrichtung (`vorlageNow()` ohne Datum), **Gegenlesen und Zweitkorrektur** (`optCheck`, `optZweit`), Nachteilsausgleich, App-Version, Anbieter, Modell, Endpunkt, Modellroute je Schritt, **Hash jeder PDF**, Prüfungsnummer und `erfahrungText()`. Vor jeder Runde wird verglichen. Bei Abweichung: Pause und Frage. `S.erfahrung` nimmt im Batch den eingefrorenen Text. | geänderte Prompts → alles neu; stillschweigend ausgelassene Schritte |
| S6 | **Drift-Sicherung:** Jede bereits beantwortete Anfrage einer Arbeit muss beim nächsten Durchlauf wieder abgefragt werden (der Ablauf ist deterministisch). Fehlt eine, hat sich etwas an den Eingaben geändert. Dann wird für diese Arbeit nichts Neues gesendet (`stopp`). Die Lehrkraft kann ausdrücklich freigeben. | andere Bildwiedergabe nach Neuladen (Safari ungeprüft), App-Update, übersehene Änderung |
| S7 | Höchstens 2 Versuche je Schlüssel bei unbrauchbarer Antwort, **auch wenn sie erst beim Abruf ungültig wird** (E1). Ein Import zählt höchstens einmal je Teilpaket. Abgelaufene oder abgebrochene Anfragen zählen nicht, sie sind kostenlos. | Kostenschleife bei hartnäckig kaputter Antwort |
| S8 | Obergrenzen je Arbeit: 10 Runden, 40 Anfragen je Runde, 80 insgesamt. Überschreitung = Sicherheitsstopp, Weiterführung nur ausdrücklich. | unvorhergesehene Schleifen |
| S9 | Bei echtem Fehler in einer Arbeit (PDF unlesbar, Ablehnung) werden ihre vorgemerkten Anfragen dieser Runde verworfen. Dauerhaft fehlgeschlagene Arbeiten bleiben `fehler` und werden **nicht** automatisch erneut aufgenommen. | Kosten für Arbeiten, die ohnehin scheitern |
| S10 | Vor dem ersten Senden ein Dialog mit Anzahl der Arbeiten und Seiten, geschätzten Runden, Kostenspanne und Kostenobergrenze (Schätzung, kein Versprechen). | Überraschung |
| S11 | Vor dem ersten Senden ein lokaler Selbsttest: Seite 1 zweimal aufbereiten, Bild-Hashes vergleichen. Ungleich → Batch auf diesem Gerät nicht anbieten. | nicht-deterministische Bildwiedergabe |
| S12 | Im Batch ohne `cache_control`. Kein Schreibaufschlag ohne sicheren Treffer; der Schlüssel ändert sich dadurch nicht. Optimierung später nach Messung (11). | Schreibaufschlag ohne Nutzen |
| S13 | **Vollständiger Import** (`importSub`): Erst wird die ganze Ergebnisdatei geladen und gegen die gesendeten Kennungen **und** die Zähler des Anbieters geprüft. Fehlt etwas oder ist eine Zeile beschädigt: neu laden (höchstens dreimal), dann `gesperrt`. Doppelte oder fremde Kennung: sofort `gesperrt`. Erst wenn jede Antwort dauerhaft gespeichert ist, gilt das Teilpaket als `importiert`; **erst danach** wird beim Anbieter gelöscht. Fehlgeschlagenes Löschen bleibt vermerkt und wird wiederholt. | Verlust bezahlter Antworten, Löschen vor dem Speichern |
| S14 | **Feste Auftragsliste und Zustände:** Beim Start werden die Arbeiten des Auftrags festgeschrieben. Später hinzugefügte Arbeiten gelangen nicht hinein. Solange ein Teilpaket `sendet`, `unklar`, `frage` oder `gesperrt` ist, wird **nichts Neues gesendet**. | unbeabsichtigter Auftrag, Senden bei ungeklärtem Zustand |
| S15 | **Pakete nach Modell trennen** (OpenAI: ein Modell je Datei) und Größe in UTF-8-Bytes messen. Externe Kennung je Teilpaket (`extIdOf`). | abgelehnte Pakete, falsche Zuordnung |
| S16 | **Kostenobergrenze** für den Auftrag: Vor jedem Senden wird (bisher bestätigte Kosten + Schätzung der gesendeten, noch unbeantworteten Anfragen + dieses Pakets) gegen die Grenze geprüft. Die Schätzung nimmt Eingabe nach Zeichen und Bildern und die Ausgabe aus den eigenen Nutzungsdaten je Schritt (ohne Daten: Höchstwert). Bei voraussichtlicher Überschreitung: Pause und Frage. | Rechnung über dem Plan |
| S17 | Die Bildschirm-Sperre hält der **Auftrag** (nicht die einzelne Runde). | Sperre zwischen den Runden |

**Restrisiko, das bleibt:** Hat der Anbieter einen Auftrag angenommen, geht die Bestätigung verloren und ist der Auftrag nicht eindeutig auffindbar, kann KI-KA nicht wissen, ob Kosten entstehen. KI-KA sendet dann nicht von selbst erneut. Entscheidet die Lehrkraft „erneut senden“, kann das doppelt kosten; der Dialog sagt das. Auch Fälle, in denen der Anbieter berechnet, aber nichts liefert (Foren melden Einzelfälle bei OpenAI), kann KI-KA nicht verhindern, nur sichtbar machen: Die Kosten laut KI-KA lassen sich mit der Anbieter-Übersicht vergleichen.

### 5.5 Bedienung (Vorschlag)

- **Im Korrekturstapel:**
  - Zwei getrennte Einstellungen: **Korrekturtiefe** (Standard/Intensiv, wie bisher) und **Verarbeitung** (Direkt wie bisher / Sparmodus über Batch). Die Tiefe ändert nur Modell und Aufwand, nicht den Weg.
  - „Sparmodus“ nur sichtbar bei eigenem Schlüssel für Anthropic oder OpenAI. Nicht im Claude-Artefakt, nicht bei freiem Endpunkt.
- **Start-Dialog:**
  - Arbeiten und Seiten, „etwa 6 Runden, meist einige Stunden, **im ungünstigsten Fall bis zu 6 Tage**“, Kostenspanne (Direkt gegen Sparmodus, als Schätzung) und **Kostenobergrenze** (S16).
  - Auswahl: Gegenlesen, Zweitkorrektur (beides gehört zum eingefrorenen Auftrag).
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
    - „Rest direkt fertigstellen (voller Preis)“: gleicht **zuerst** alle gesendeten Anfragen ab und spielt vorhandene Ergebnisse ein, erst dann wird Fehlendes direkt gefragt. Sonst droht Doppelzahlung.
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
| **Schwer lesbare Seite** (Seite 2 beider Arbeiten wird ganz neu und genauer gelesen, 5 Bilder; Stand 10.8) | Weiter **6 Runden**: die genauere Lesung fällt in Runde 2, ihr Gegenlesen in Runde 3. 16 Anfragen statt 22 live, keine doppelte, **kein Drift-Fehlalarm**, beide Ergebnisse identisch mit dem Live-Lauf. |
| Gegenlesen **vor** der ersten Gegenlese-Antwort abgeschaltet (Runde 2) | **Keine Drift-Meldung**, Ergebnis weicht ab (Schritt still ausgelassen). Beleg für Befund 3.2; S5 behebt das. |
| Gegenlesen **nach** der ersten Gegenlese-Antwort abgeschaltet (Runde 3) | Drift-Sicherung meldet es für beide Arbeiten. |
| Rundenfolge | 1 Abschrift · 2 Gegenlesen + Nachlesen · 3 Gegenlesen (nach Nachlesen) · 4 Sprache · 5 Zweitkorrektur · 6 Inhalt |
| Batch-Kern (Anhang A) gegen simulierten Anbieter mit Fehlerinjektion | **36 Tests bestanden** (Anhang B). Beide Anbieter: normaler Ablauf, fehlende, beschädigte, doppelte, fremde Zeilen, falsche Zähler, Absturz mitten im Einspielen, gemischte Modelle, verlorene Sendeantwort mit zwei Paketen, nicht auffindbares Paket, mehrdeutige Treffer, Löschfehler, gleiche Anfrage in zwei Arbeiten |
| Gegenproben (Mutationstest) | 10 absichtlich eingebaute Fehler im Kern (Vollständigkeit ignoriert, Löschen vor Speichern, kein Ausschluss vergebener IDs, alle 4xx abgelehnt, keine Modellgruppierung, Zeichen statt Bytes, unbekannter Typ kostenlos, Versuche doppelt gezählt, `refusal` ignoriert, Reihenfolge Speichern/Löschen): **jeder färbt mindestens einen Test rot**. Eine anfangs nicht erkannte Gegenprobe (Löschreihenfolge) führte zu einem zusätzlichen Test. |

**Grenzen der Simulation:**
- Der Kern ist gegen einen **selbst gebauten** Anbieter getestet. Er bildet die Doku nach, nicht das echte Verhalten (Zeitpunkte, Reihenfolge, Fehlerseiten).
- Nur Chromium. Safari/WebKit ist hier nicht installiert, dafür gibt es S6 und S11.
- Simulierte Antworten.
- Echte Fotos sind größer als die Test-PDF (größte Testanfrage 96 KB; echte Seiten eher 0,3–1 MB je Bild, geschätzt).
- Die Batch-Endpunkte selbst sind nicht getestet (Phase 1).

---

## 7. Kritische Gegenprüfung aus verschiedenen Rollen

| Rolle | Befund / Einwand | Maßnahme im Entwurf |
|---|---|---|
| **Lehrkraft** | Sechs Runden heißt: nicht „abends abgeben, morgens fertig“, wenn die App zu ist. | Ehrlich im Dialog: „KI-KA offen lassen (Mac, kein Ruhezustand)“. Status je Runde. Knopf „Rest normal fertigstellen“, falls es eilt. |
| Lehrkraft | „Was passiert, wenn ich zwischendurch etwas einstelle?“ | S5: Pause mit klarer Frage. Abgleich ist eingefroren, fertige Arbeiten bearbeiten geht. |
| Lehrkraft | Will kein Datei-Hin-und-her | Keine Dateien: KI-KA sendet, holt ab und löscht selbst |
| **Kostenprüfer** | Absturz zwischen Senden und Speichern der Kennung → doppelt gesendet? | S3: Absicht zuerst gespeichert. Abgleich über die Liste beim Anbieter. Nur eindeutiger Treffer, sonst fragen. |
| Kostenprüfer | Abgeschnittene oder kaputte Antworten werden **berechnet** | S7: höchstens 2 Versuche, der zweite mit größerem Ausgaberahmen (wie live) |
| Kostenprüfer | Zwischenspeicher-Ersparnis (heute: Bilder Abschrift→Gegenlesen, Regeltexte über Abschnitte/Arbeiten) fällt im Batch weitgehend weg | Ehrlich benennen. Ersparnis vermutlich unter 50 %. Messen (Phase 0a und 5). Später 1-h-Cache auf dem Regeltext testen (11). |
| Kostenprüfer | Runde 2 enthält Gegenlesen auf der ersten Lesung, obwohl Nachlesen folgt? | Nein: Gegenlesen wartet auf das Nachlesen derselben Seite. In der Simulation: 0 ungenutzte Antworten. |
| **Datenschutz** | Batch-Daten liegen bis 29 Tage (Anthropic) bzw. 30 Tage (OpenAI) beim Anbieter, nicht ZDR-fähig | Nach dem Einspielen löschen (`DELETE` Batch bzw. Dateien). Kurzer Hinweis im Start-Dialog. Inhaltlich dieselben Daten wie live. |
| **iPad/Safari** | Runde 1 kann viele Bilder umfassen (15 Arbeiten × 4 Seiten × bis 5 Bilder) → zu große Anfrage, Speicher | Teilpakete höchstens 20 MB. Sofort senden, sobald ein Paket voll ist. Anfragezeilen nicht dauerhaft speichern (lassen sich jederzeit neu erzeugen). |
| iPad/Safari | Hintergrund-Tab schläft, Timer stehen | Nachsehen beim Zurückkehren (`visibilitychange`). Bildschirmsperre wie beim Stapel heute (`awake`). |
| iPad/Safari | Safari löscht Website-Daten nach 7 Tagen ohne Besuch (ITP) | Hinweis: innerhalb weniger Tage öffnen. Die Antworten bleiben ohnehin nur 29 Tage beim Anbieter. |
| iPad/Safari | Bildwiedergabe nach Neuladen evtl. nicht bytegleich (ungeprüft) | S11 (Selbsttest) und S6 (Drift) stoppen vor dem Senden |
| **Fehlerfall-Analyst** | App-Update (GitHub Pages) mitten im Batch → andere Prompts | S5 vergleicht die App-Version. Praktisch: während eines Batches nicht nach `main` übernehmen. |
| Fehlerfall-Analyst | Ergebnis-Download bricht ab oder Absturz beim Einspielen | Einspielen ist wiederholbar (gleicher Schlüssel → gleicher Wert). Kosteneinträge entdoppelt über `bid`. Teilpaket wird erst danach als „importiert“ markiert. |
| Fehlerfall-Analyst | Anbieter oder Schlüssel gewechselt | S5 (Anbieter/Modell/Endpunkt). Abfragen scheitern mit 401 → Meldung; nach Rückwechsel weiter. |
| **Qualität/Pädagogik** | Liefert Batch schlechtere Korrekturen? | Gleiche Modelle, Prompts, Aufwandsstufen und Prüfungen. Kein systematischer Unterschied zu erwarten, aber **nicht belegt**. Vergleich mit 2–3 echten Arbeiten (Phase 5). Schwankungen gibt es auch live zwischen zwei Läufen. |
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
| Absturz oder Neuladen während des Sendens | Unklar, ob angelegt | Absicht liegt vor → alle Seiten der Liste beim Anbieter: genau 1 freier Treffer wird übernommen, sonst fragen; beim Einspielen werden die Kennungen geprüft | kein automatisches Neusenden; Mehrkosten nur nach ausdrücklicher Bestätigung |
| Senden mit klarer Ablehnung (400/401/402/403/404/413/422/429) | Nicht angelegt | Meldung; Schlüssel wieder frei; nächster Versuch erst auf Knopfdruck | keine |
| Netzfehler, Zeitüberschreitung (408), Konflikt (409), 5xx beim Senden | Unklar | Wie Absturz (nachsehen, Frage nach 15 Minuten) | wie oben |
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
| Ergebnisdatei unvollständig (Zeilen fehlen oder beschädigt, Zähler passen nicht) | Bezahlte Antworten fehlen | Bis zu 3× neu laden, dann `gesperrt`; **nichts löschen, nichts neu senden**; Lehrkraft entscheidet | bereits berechnet |
| Doppelte oder fremde Kennung in den Ergebnissen | Falsche Zuordnung möglich | Sofort `gesperrt`, nichts übernehmen, nichts löschen | – |
| Unbekannter Ergebnistyp oder unerwarteter Abschluss | – | Nie als kostenlos oder wiederholbar annehmen: anhalten bzw. als Versuch zählen | möglicherweise berechnet |
| Löschen beim Anbieter schlägt fehl | Daten bleiben dort | In `job.cleanup` vermerkt, wiederholt, in der Statuszeile angezeigt | – |
| „Gegenlesen“ oder „Zweitkorrektur“ zwischen den Runden abgeschaltet | Schritt würde still entfallen | S5 stoppt vor dem Sammeln | keine |
| Arbeit mit dauerhaftem Fehler | – | Bleibt `fehler`; wird in späteren Runden nicht aufgenommen | keine weiteren |
| Eingespielte Antwort besteht die Prüfung beim Abruf nicht | Schleife möglich | Zählt als Versuch (S7), nach 2 Versuchen Arbeit `fehler` | höchstens 2× |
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
         catch (e) { memo.delete(key); if (KT.batch && KT.batch.collecting) KT.batch.hitFailed(key); } // E1: zählt als Versuch
       }
     }
+    // Sammelmodus: nie live fragen (S1) – Anfrage vormerken, Ablauf dieser Arbeit still anhalten
+    if (KT.batch && KT.batch.collecting) await KT.batch.defer(key, prompt, o); // wirft immer
     const result = await request(prompt, o);
```

### 9.3 Anfragekörper herauslösen (verhaltensneutraler Umbau) [umgesetzt in 10.8.2]

Damit Batch und live **denselben** Körper bauen, werden zwei Teile herausgelöst. Die Abnahme erfolgt über alle bestehenden Regressions-Simulationen: Die Anfrage-Protokolle müssen identisch bleiben.

**Stand 10.8.2:** `buildBody` und `optsFor` sind herausgelöst. Abnahme: In allen Regressions-Simulationen (Standard mit 7 Abläufen, OpenAI, Fixes, Wortzuordnung, Bedienung, Vorlage, Fehlerfälle, Strenge, Wiederverwendung) ist jeder gesendete Anfragekörper **bytegleich** zu 10.8.1 (SHA-256 je Körper verglichen). `AI.conn` kommt erst mit dem Batch selbst (Phase 3), damit der Schlüssel nicht ohne Bedarf an einer weiteren Stelle liegt.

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
    hitFailed(key) { noteHitFailure(this.job, key); },                                   // Anhang A
    dropWork(w, R = this.round) { for (const [k, q] of R.reqs) { q.works.delete(w); if (!q.works.size) R.reqs.delete(k); } },
    async defer(key, prompt, o) {
      const job = this.job, R = this.round, w = KT.S.workId;
      if (o.fresh) throw { code: 'batch_fresh', message: '„Neu“ ist im Batch nicht möglich' };
      const ok = canDefer(job, key);                                                   // Anhang A, S7
      if (!ok.ok) throw { code: 'batch_unusable', message: `Antwort (${o.step}) im Batch: ${ok.why}` };
      const a = job.attempts[key] || { n: 0, why: '' };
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
        q = { key, step: o.step, works: new Set(), body, expect: o.expect ? structuredClone(o.expect) : null }; // die Zeile entsteht erst beim Senden (submitSub)
        R.reqs.set(key, q);
      }
      q.works.add(w);
      throw { code: 'cancelled', deferred: true };   // alle Abfangstellen im Stapel reichen 'cancelled' still weiter
    }
  };
```

### 9.5 Stapel-Integration [Entwurf, Version 2]

```js
  // Der Auftrag schreibt beim Start die Arbeiten fest (S14). Zustände je Arbeit im Auftrag:
  //   wartet → batch → fertig     |  fehler = dauerhaft (wird NICHT automatisch erneut aufgenommen)
  //                               |  stopp  = Sicherheitsstopp (Drift/Grenze/Einrichtung), nur nach ausdrücklicher Freigabe
  KT.batch.todo = (x) => KT.batch.job.works.includes(x.id) && (x.status === 'wartet' || x.status === 'batch');

  // stapelRun(opt = {}): im Batch nur diese Arbeiten, Sperre nicht je Runde
  -      for (const r of STAPEL.list.filter((x) => x.status === 'wartet' || x.status === 'fehler')) {
  +      for (const r of STAPEL.list.filter(opt.batch ? KT.batch.todo : (x) => x.status === 'wartet' || x.status === 'fehler')) {
  -    await wake(true);
  +    if (!opt.batch) await wake(true);          // S17: im Batch hält der Auftrag die Sperre (batchStart/batchEnd)
  -      await wake(false);
  +      if (!opt.batch) await wake(false);

  // catch in der Schleife: Zurückstellung ist kein Fehler
  } catch (e) {
    const B = KT.batch, R = B && B.round;
    if (opt.batch && R && R.deferred.has(r.id) && !R.failed.has(r.id)) { r.status = 'batch'; r.err = ''; }
    else { r.status = 'fehler'; r.err = String((e && e.message) || e).slice(0, 140); if (opt.batch && R) B.dropWork(r.id); }   // S9
  }
  // stapelLoad(): 'batch' bleibt 'batch' (nicht auf 'wartet' setzen)
  // runCorrection0():  S.erfahrung = KT.batch && KT.batch.collecting ? KT.batch.job.erfahrung : erfahrungText();   // S5

  // eine Runde
  async function batchRound(job) {
    const api = API(AI.conn, job.vendor);
    if (await freezeChanged(job)) return pause(job, 'Einrichtung, Version oder Anbieter geändert');       // S5
    await reconcile(job, api, saveJob);                                                                    // Anhang A
    if (job.subs.some((s) => ['sendet', 'unklar', 'frage', 'gesperrt'].includes(s.state))) return pause(job, 'Ein Teilpaket ist ungeklärt');   // S14
    for (const s of job.subs.filter((x) => x.state === 'laeuft' || x.state === 'nachladen')) await importSub(job, s, api, io, saveJob);
    if (job.subs.some((s) => s.state === 'laeuft' || s.state === 'nachladen' || s.state === 'gesperrt')) return;   // noch nicht alles zurück

    let R;
    KT.batch.begin(job);
    try { await stapelRun({ batch: true }); } finally { R = KT.batch.end(); }
    for (const r of STAPEL.list.filter((x) => x.status === 'batch')) {
      const ans = job.answered[r.id] || [], hit = [...(R.hits.get(r.id) || [])];
      const drift = driftOf(ans, hit);                                                                    // S6
      const mine = [...R.reqs.values()].filter((q) => q.works.has(r.id)).length;
      const st = job.stats[r.id] = job.stats[r.id] || { rounds: 0, total: 0 };
      st.rounds++; st.thisRound = mine; st.total += mine;
      const stop = drift.length ? 'Eingaben haben sich verändert' : overLimit(st);                        // S8
      if (stop) { r.status = 'stopp'; r.err = 'Batch angehalten: ' + stop; KT.batch.dropWork(r.id, R); await stPut(r); }
    }
    await saveJob(job);
    await stageRequests(R);                                  // je Arbeit in IndexedDB ablegen, Arbeitsspeicher freigeben (2.6)
    const items = await readStaged(job);
    if (!items.length) return finishIfDone(job);
    if (overBudget(job, items)) return pause(job, 'Kostenobergrenze würde überschritten');                 // S16
    for (const part of planItems(job.vendor, items, 20e6, 1000)) await submitSub(job, part, api, saveJob); // Anhang A, S3, S15
  }
```

### 9.6 Auftrag speichern und Anbieter-Schnittstellen [Entwurf, Version 2]

Senden, Wiederfinden und Einspielen sind **getesteter Code in Anhang A** (`submitSub`, `reconcile`, `importSub`). Hier steht nur die Anbindung an KI-KA.

```js
  // Auftrag dauerhaft in IndexedDB: neuer Speicher 'batch' (DB-Version 2). Der alte Speicher 'arbeiten' bleibt unberührt.
  const ST_VER = 2;
  // stDb(): indexedDB.open(ST_DB, ST_VER); onupgradeneeded legt fehlende Speicher an ('arbeiten' und 'batch', 'batchzeilen');
  //         onblocked → Meldung „Bitte andere KI-KA-Fenster schließen“ (E2)
  const saveJob = async (job) => {
    await stOp2('batch', 'readwrite', (os) => os.put(JSON.parse(JSON.stringify(job))));   // wartet auf tx.oncomplete (wie stOp)
    try { localStorage.setItem('kt-batch-spur', JSON.stringify({ id: job.id, subs: job.subs.map((s) => [s.nonce, s.t, s.n, s.state, s.id]) })); } catch (e) { /* nur Zusatzspur */ }
  };

  // Schnittstellen. Rückgabe von status(): { ended, counts } – counts so, dass die Summe der Zahl der Anfragen entspricht.
  const API = (c, vendor) => vendor === 'anthropic' ? {
    create: async (lines) => (await (await call(c, '/messages/batches', { method: 'POST', body: JSON.stringify({ requests: lines }) })).json()).id,
    listAll: () => pagedList(async (after) => (await call(c, '/messages/batches?limit=100' + (after ? '&after_id=' + after : ''), { method: 'GET' })).json()),
    status: async (sub) => { const j = await (await call(c, '/messages/batches/' + sub.id, { method: 'GET' })).json(); return { ended: j.processing_status === 'ended', counts: j.request_counts }; },
    results: async (sub) => (await call(c, '/messages/batches/' + sub.id + '/results', { method: 'GET' })).text(),
    cancel: (sub) => call(c, '/messages/batches/' + sub.id + '/cancel', { method: 'POST' }),
    cleanup: (sub) => call(c, '/messages/batches/' + sub.id, { method: 'DELETE' })      // ein laufender Batch muss vorher abgebrochen sein
  } : {
    async create(lines, nonce, sub) {
      const fd = new FormData();
      fd.append('purpose', 'batch');
      fd.append('file', new Blob([toJsonl(lines)], { type: 'application/jsonl' }), 'kika.jsonl');
      const f = await (await call(c, '/files', { method: 'POST', headers: { authorization: 'Bearer ' + c.key }, body: fd })).json();   // ohne content-type: der Browser setzt die Grenze
      sub.files = { in: f.id };
      try {
        // Ablauf der Dateien kurz halten (output_expires_after): genaue Form vor dem Bau gegen die Doku prüfen (11)
        return (await (await call(c, '/batches', { method: 'POST', body: JSON.stringify({ input_file_id: f.id, endpoint: '/v1/chat/completions', completion_window: '24h', metadata: { kika: nonce } }) })).json()).id;
      } catch (e) { if (REJECTED_STATUS(e)) call(c, '/files/' + f.id, { method: 'DELETE' }).catch(() => {}); throw e; }
    },
    listAll: () => pagedList(async (after) => (await call(c, '/batches?limit=100' + (after ? '&after=' + after : ''), { method: 'GET' })).json()),
    status: async (sub) => { const j = await (await call(c, '/batches/' + sub.id, { method: 'GET' })).json();
      sub.files = Object.assign(sub.files || {}, { out: j.output_file_id, err: j.error_file_id });
      return { ended: ['completed', 'expired', 'cancelled', 'failed'].includes(j.status), counts: { total: (j.request_counts || {}).total } }; },
    async results(sub) { let t = ''; for (const f of [sub.files.out, sub.files.err]) if (f) t += (await (await call(c, '/files/' + f + '/content', { method: 'GET' })).text()) + '\n'; return t; },
    cancel: (sub) => call(c, '/batches/' + sub.id + '/cancel', { method: 'POST' }),
    async cleanup(sub) { for (const f of Object.values(sub.files || {})) if (f) await call(c, '/files/' + f, { method: 'DELETE' }); }   // Fehler werden NICHT verschluckt (S13)
  };
```
`httpErr()` liefert heute `{ code, status, message }`. `status` genügt für `sendState` (Anhang A).

### 9.7 Ergebnisse einspielen: Anbindung [Entwurf, Version 2]

Die Reihenfolge (laden → vollständig prüfen → Antworten dauerhaft speichern → „importiert“ → löschen) steckt getestet in `importSub` (Anhang A). KI-KA liefert nur diese Schnittstelle:

```js
  const io = {
    validate: (step, text, expect) => validate(parseJson(text), step, expect),             // wie live; wirft { code: 'invalid_json', why }
    put: async (workId, key, val) => {                                                     // dauerhaft und idempotent
      const r = STAPEL.list.find((x) => x.id === workId); if (!r) return;
      (r.partial = r.partial || {})[key] = val; await stPut(r);
    },
    usage: async (sub, ext, meta, res) => {                                                // je Anfrage genau eine Buchung (bid)
      const bid = sub.id + ':' + ext; if (KT.AI.usage.list().some((e) => e.bid === bid)) return;
      useNote({ t: Date.now(), step: meta.step, work: meta.works[0], in: res.usage.in, out: res.usage.out, cw: 0, cr: res.usage.cr, est: false, ok: true, batch: true, bid, model: sub.model, effort: 'auto', img: 0, ms: 0, mode: 'schluessel' });
    },
    failWork: async (workId, why) => { const r = STAPEL.list.find((x) => x.id === workId); if (r) { r.status = 'fehler'; r.err = String(why).slice(0, 140); await stPut(r); } }
  };
  // Nachsehen: alle 90 s bei sichtbarer Seite und beim Zurückkehren: reconcile → importSub je laufendem Teilpaket → retryCleanup → batchRound.
```

### 9.8 Kostenanzeige [Entwurf]

```diff
-  const eurOf = (e) => { const [pi, po, pr] = …; return (USD_EUR * (…)) / 1e6; };
+  const eurOf = (e) => { const [pi, po, pr] = …; return (e.batch ? 0.5 : 1) * (USD_EUR * (…)) / 1e6; };
```
In der Aufschlüsselung eine eigene Zeile bzw. Markierung „Batch“.

**Kostenvergleich aus den eigenen Daten (Phase 0a, ohne Batch, nur Rechnung):** Für jeden Eintrag in `KT.AI.usage` (Schritt, Modell, Eingabe, Ausgabe, Zwischenspeicher-Schreiben `cw`, -Lesen `cr`) wird der Preis **als Batch ohne Zwischenspeicher** gerechnet: `0,5 × (Eingabe + cw + cr) × Eingabepreis + 0,5 × Ausgabe × Ausgabepreis`. Gegenüber stehen die tatsächlichen Kosten (`eurOf`). Ausgegeben wird je Schritt, je Modell und gesamt die Differenz. Das ist **keine Prognose der Qualität**, nur eine Rechnung mit den bisherigen Verbrauchsdaten und für Schritte, die dort mit geschätzten statt gemessenen Zahlen stehen (`est`), als Schätzung markiert.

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

## 10. Umsetzungsplan und Tests (Version 2)

| Phase | Inhalt | Kosten | Abnahme |
|---|---|---|---|
| **0a Kostenvergleich** | **Umgesetzt in KI-KA 10.8** (Entwicklungszweig): „Bisherige Kosten“ → „Rechenbeispiel: als Batch“, je Schritt und je Arbeit, mit **zwei Grenzen** (bester Fall: Zwischenspeicher wie bisher, genau halber Preis; schlechtester Fall: kein Zwischenspeicher). Reine Anzeige, keine KI-Aufrufe. | keine | Rechenbeispiele stimmen von Hand; alle Regressions-Simulationen unverändert; **danach Entscheidung, ob und für welche Schritte sich Batch lohnt** |
| 0b Konzept | Dieses Dokument (Version 2) und getesteter Kern (Anhang A/B) | keine | erledigt: 36 Tests, Gegenproben rot |
| 0c Zusatz-Simulationen | „Schwer lesbare Seite“ im Sammelmodus: **erledigt** (Abschnitt 6, kein Fehlalarm). Offen: Verzögerungen und Reihenfolgen des Anbieters, Neuladen zwischen allen Schritten (in Phase 3 im Browser) | keine | keine Fehlalarme, keine doppelten Sendungen |
| **1 Machbarkeit** | Testseite `batchtest.html` liegt bereit (offline gegen simulierte Anbieter geprüft). Kleine Testseite (nicht in KI-KA; vom selben Ursprung wie KI-KA und danach wieder entfernt): 1 Mini-Anfrage als Batch anlegen, Status abfragen, Ergebnis laden, löschen. Je Anbieter, auf Mac-Safari und iPad. Auch: `FormData`-Upload (OpenAI), Antwortzeilen, Löschen, `output_expires_after`. | < 1 Cent je Anbieter, **nur mit Freigabe** | Alle Endpunkte im Browser erreichbar (CORS); Felder wie in Abschnitt 3 |
| 2 Umbau | `optsFor`/`buildBody` herauslösen: **erledigt (10.8.2)**, alle Anfragekörper bytegleich | keine | Alle Regressions-Simulationen **ohne Abweichung** |
| 3 Kern in der App | `runTasks`-Änderung, `KT.batch`, IndexedDB-Version 2 (Auftrag, Zwischenablage der Anfragen), Stapel-Integration (9.5), Sicherungen S1–S17 | keine | Neue Simulation „BATCH“ im Browser mit nachgebildeten Batch-Endpunkten (unten) |
| 4 Bedienung | Einstellung „Verarbeitung“, Start-Dialog mit Kostenobergrenze, Statuszeile, Abbrechen, „Rest direkt fertigstellen“, Fragen bei `frage`/`gesperrt`/`stopp` | keine | Bildschirmfotos iPad-Breite und Mac |
| **5 Praxistest** | 2–3 echte Arbeiten: einmal normal, einmal per Batch | echte Kosten, **nur mit Freigabe** | Kosten je Arbeit vergleichen; Ergebnisse sichten (nicht als Qualitätsnachweis) |
| 6 Optional | 1-h-Cache auf dem Regeltext im Batch messen | gering, mit Freigabe | Cache-Treffer in den Nutzungsdaten |

**Simulation „BATCH“ (Phase 3), Fälle:**
- Alle Fälle des Kerns (Anhang B) zusätzlich **im Browser** über den echten Stapelablauf.
- Normaler Ablauf über 6 Runden: Ergebnis identisch mit dem Live-Lauf; 3 Arbeiten mit unterschiedlicher Seitenzahl.
- Doppelklick auf Start. Zwei Tabs. Batch abbrechen. „Rest direkt fertigstellen“ mit vorherigem Abgleich.
- Neuladen zwischen jedem Schritt, auch direkt nach dem Senden und mitten im Einspielen.
- Einrichtung, Gegenlesen, Zweitkorrektur, App-Version, Anbieter oder Modell zwischen Runden geändert → Pause.
- Drift (Bildwiedergabe künstlich verändert) → Arbeit angehalten, nichts gesendet.
- Grenzen S8 und Kostenobergrenze S16.
- Arbeit mit dauerhaftem Fehler bleibt in späteren Runden unberührt.
- Auftragsliste: später hinzugefügte Arbeit gelangt nicht in den Auftrag.
- Datenbank-Upgrade von Version 1 mit gefülltem Stapel; alter Tab offen (blockiert).
- OpenAI-Weg vollständig mit Modelltrennung, Ausgabe- und Fehlerdatei, Aufräumen.
- Kostenanzeige mit Faktor 0,5, Buchung je Anfrage genau einmal.
- Alte Stapel-Einträge und Sicherungen laden unverändert; Sicherung enthält weder Schlüssel noch Auftrag.

---

## 11. Offene Punkte und Unsicherheiten

1. **CORS der Batch-Endpunkte:** geprüft (siehe Kasten oben). Anthropic: vom Browser aus gesperrt („Disallowed CORS origin“). OpenAI: Hochladen, Anlegen, Liste gehen; Ergebnis laden und Löschen noch ungeprüft.
2. **OpenAI-Details** konnten nicht direkt in der Doku gelesen werden (die Seiten sind von dieser Umgebung aus gesperrt). Aus Suchergebnissen bestätigt: ein Modell je Eingabedatei, abgeschlossene Arbeit wird bei `expired` oder Abbruch berechnet. **Noch zu prüfen:** genaue Form von `output_expires_after`, was `request_counts` bei `expired` enthält, ob `message.refusal` in Batch-Ausgaben so erscheint (der Kern behandelt es vorsorglich als Ablehnung), Verhalten der Fehlerdatei.
3. **Bytegleiche Bildwiedergabe in Safari** ist ungeprüft (nur Chromium). Abgesichert durch S11 und S6, aber wenn sie nicht hält, ist Batch auf dem iPad nicht nutzbar.
4. **Tatsächliche Ersparnis** ist offen. Der Batch-Preis ist halbiert, die heutige Zwischenspeicher-Ersparnis (Bilder Abschrift→Gegenlesen, Regeltexte über Abschnitte und Arbeiten) fällt aber weitgehend weg. Die Zahl der Zweitprüfung (20–45 %) ist eine Arbeitshypothese. Erst Phase 0a (Rechnung aus den eigenen Daten) und Phase 5 (echter Vergleich) geben Antworten.
5. **Dauer:** etwa 6 Runden mit meist unter 1 Stunde, im ungünstigsten Fall 6 Tage. Für „heute noch fertig“ ungeeignet.
6. **Anthropic-Abgleich nach Absturz:** Zeitfenster und Anzahl, weil es kein Metadatenfeld gibt; die Kennungen eines laufenden Batches sind nicht einsehbar, die Prüfung greift erst am Ende. Bei Mehrdeutigkeit wird gefragt.
7. Ob `cache_control` im Batch (1-h-Cache auf dem Regeltext) sich lohnt, wird später gemessen (Phase 6).
8. **Speicher auf dem iPad** bei sehr großen Klassensätzen im Modus „Intensiv“: Die Zwischenablage in IndexedDB mildert das, gemessen ist es nicht.
9. **Drift-Fehlalarme** beim Pfad „schwer lesbare Seite, ganze Seite neu lesen“: simuliert, kein Fehlalarm (Abschnitt 6). „Seite erneut lesen“ mit dem leistungsstärksten Modell ist dagegen ein Knopf für die Lehrkraft und gehört nicht zum Stapel: Er bleibt direkt (ab 10.8.1 auch im Kostenvergleich so gerechnet).
10. **Berechnet, aber nicht geliefert:** Foren melden bei OpenAI Einzelfälle. KI-KA kann das nicht verhindern, nur sichtbar machen (Kosten in KI-KA gegen Anbieter-Übersicht).
11. **IndexedDB-Upgrade** (Version 1 → 2) bei geöffnetem alten Tab; Verhalten von Safari bei `onblocked` ist ungeprüft.
12. **Sicherungsfunktion:** Zu prüfen, dass sie den neuen Speicher und `kt-batch-spur` nicht enthält (kein Schlüssel, keine Zeilen).

---

## 12. Prüfauftrag für eine weitere KI (Version 2)

Bitte kritisch prüfen und Befunde mit Fundstelle begründen. Nicht noch einmal nötig sind die in 0a behandelten Punkte; wohl aber, ob die Behebung trägt.

1. **Zustandsautomat im Kern (Anhang A: `submitSub`, `reconcile`, `importSub`):** Gibt es eine Abfolge von Zuständen, Abstürzen oder Fehlern, die zu doppeltem Senden, zu Löschen vor dem Speichern oder zu einem Teilpaket führt, das weder weitergeht noch angehalten wird?
2. **Idempotenz beim Einspielen:** Ein Absturz zwischen `api.cleanup` und dem folgenden `save`, oder mitten in `io.usage`/`io.put`: bleibt alles wiederholbar, ohne Doppelbuchung?
3. **Gesperrte Zustände (`frage`, `gesperrt`, `stopp`):** Welche Aktionen soll die Lehrkraft jeweils haben (erneut laden, erneut senden mit Kostenhinweis, abbrechen, Rest direkt fertigstellen)? Ist jede davon sicher?
4. **Drift-Sicherung (S6):** Gibt es einen legitimen Ablauf (insbesondere „schwer lesbare Seite“, Nachlesen, Teilerfolge), bei dem eine bereits beantwortete Anfrage nicht wieder abgefragt wird?
5. **Einfrieren (S5):** Fehlt eine Einstellung, die die Anfragen oder die Reihenfolge der Schritte zwischen Runden verändern kann?
6. **Externe Kennungen und Zuordnung:** Trägt das Konzept „extId je Teilpaket + Prüfung beim Einspielen“, wenn ein Anthropic-Batch falsch zugeordnet wurde, solange er noch läuft?
7. **IndexedDB:** Version-2-Upgrade, `onblocked`, Transaktionen über mehrere Speicher, Speichergrenzen auf dem iPad, Löschen durch Safari.
8. **Kostenobergrenze (S16):** Ist die Schätzung konservativ genug? Wie lässt sich die Ausgabe je Schritt aus `KT.AI.usage` belastbar ableiten?
9. **Anbieter-Fakten (Abschnitt 3, 11):** besonders OpenAI (`output_expires_after`, `request_counts` bei `expired`, Fehlerdatei, `message.refusal`).
10. **Alternativen:** Ist C weiterhin sicherer als B? Gibt es einen einfacheren Weg, der dieselben Sicherungen bietet (z. B. Batch nur für Abschrift und Inhalt)?

---

## Anhang A: Batch-Kern `bausteine.js` (Version 2) [getestet]

Ohne DOM und ohne Netz. Anbieter, Speicher und Validierung werden hineingereicht (`api`, `io`, `save`). Im Test sind das ein simulierter Anbieter und ein Speicher mit Fehlerinjektion.

```js
/* Batch-Kern für KI-KA (Version 2 nach Zweitprüfung). Ohne DOM, ohne Netz: Anbieter, Speicher und Validierung werden
   hineingereicht, damit alles mit simulierten Anbietern und eingebauten Fehlern getestet werden kann.
   Browser-tauglich (Safari/iPad): kein Lookbehind, keine Node-Module außer in den Tests. */
'use strict';

/* ---------- Kleine Helfer ---------- */
const utf8len = (s) => new TextEncoder().encode(String(s)).length;
const HEX64 = /^[a-f0-9]{64}$/;
// SHA-256 als Hex: im Browser crypto.subtle, in Node (Tests) das Modul crypto
const sha256 = (s) => {
  if (typeof crypto !== 'undefined' && crypto.subtle) return crypto.subtle.digest('SHA-256', new TextEncoder().encode(String(s))).then((b) => Array.from(new Uint8Array(b), (x) => x.toString(16).padStart(2, '0')).join(''));
  return Promise.resolve(require('crypto').createHash('sha256').update(String(s)).digest('hex'));
};
// Externe Kennung im Batch: je Auftrag, Teilpaket und Anfrage eindeutig; 64 Hex-Zeichen = zulässig bei beiden Anbietern.
// Der Cache-Schlüssel (key) bleibt intern; die Zuordnung ext → key steht im Teilpaket.
const extIdOf = (jobId, nonce, key) => { if (!HEX64.test(String(key))) throw new Error('Ungültiger Cache-Schlüssel'); return sha256(jobId + '|' + nonce + '|' + key); };

/* ---------- Anfragezeilen ---------- */
function stripCache(content) {
  return content.map((b) => { if (!b || !b.cache_control) return b; const c = Object.assign({}, b); delete c.cache_control; return c; });
}
// Nur diese Felder gehen in den Batch (Whitelist); stream & Co. fallen weg. cache_control entfällt (Schreibaufschlag ohne sicheren Treffer).
const BODY_ANTHROPIC = ['model', 'max_tokens', 'messages', 'output_config', 'system'];
const BODY_OPENAI = ['model', 'messages', 'reasoning_effort', 'max_completion_tokens', 'max_tokens'];
function batchLine(vendor, extId, body) {
  if (!HEX64.test(extId)) throw new Error('Ungültige custom_id');
  const keep = vendor === 'anthropic' ? BODY_ANTHROPIC : vendor === 'openai' ? BODY_OPENAI : null;
  if (!keep) throw new Error('Batch nur für Anthropic oder OpenAI');
  const p = {};
  for (const k of keep) if (body[k] !== undefined) p[k] = JSON.parse(JSON.stringify(body[k]));
  if (p.messages) p.messages = p.messages.map((m) => (Array.isArray(m.content) ? Object.assign({}, m, { content: stripCache(m.content) }) : m));
  return vendor === 'anthropic' ? { custom_id: extId, params: p } : { custom_id: extId, method: 'POST', url: '/v1/chat/completions', body: p };
}

/* ---------- Pakete bilden ---------- */
// OpenAI: eine Datei darf nur Anfragen an EIN Modell enthalten → erst nach Modell gruppieren, dann nach Größe teilen.
// Größe in UTF-8-Bytes (Umlaute zählen doppelt). Eine einzelne Zeile über der Grenze ist ein Fehler.
function planParts(vendor, lines, maxBytes = 20e6, maxN = 1000) {
  const groups = new Map();
  for (const L of lines) {
    const g = vendor === 'openai' ? (L.body && L.body.model) || '?' : '*';
    if (!groups.has(g)) groups.set(g, []);
    groups.get(g).push(L);
  }
  const out = [];
  for (const [model, arr] of groups) {
    let cur = [], size = 0;
    for (const L of arr) {
      const n = utf8len(JSON.stringify(L)) + 1;
      if (n > maxBytes) throw new Error('Eine Anfrage ist größer als ein Paket');
      if (cur.length && (size + n > maxBytes || cur.length >= maxN)) { out.push({ model, lines: cur }); cur = []; size = 0; }
      cur.push(L); size += n;
    }
    if (cur.length) out.push({ model, lines: cur });
  }
  return out;
}
// Pakete aus Anfragen (Schlüssel, Körper, …) planen: Größe wird an der fertigen Zeile gemessen, OpenAI-Pakete nach Modell getrennt
function planItems(vendor, items, maxBytes = 20e6, maxN = 1000) {
  const dummy = '0'.repeat(64);
  const lines = items.map((q, i) => { const L = batchLine(vendor, dummy, q.body); Object.defineProperty(L, '__i', { value: i, enumerable: false }); return L; });
  return planParts(vendor, lines, maxBytes, maxN).map((p) => ({ model: p.model, items: p.lines.map((L) => items[L.__i]) }));
}
const toJsonl = (lines) => lines.map((L) => JSON.stringify(L)).join('\n') + '\n';

/* ---------- Ergebniszeilen auf eine Form bringen ---------- */
// { id, ok, text, stop, usage, billed, retry, fatal, free, pause, why }
//  ok     Text liegt vor, regulär beendet
//  billed Anbieter berechnet die Anfrage (auch bei abgeschnitten/unbrauchbar)
//  retry  darf in einer späteren Runde erneut gefragt werden (zählt als Versuch, außer free)
//  fatal  nicht wiederholen
//  free   nicht berechnet und kein Versuch verbraucht (abgelaufen/abgebrochen)
//  pause  unbekannter Zustand → Auftrag anhalten, nichts löschen, nichts wiederholen
function normAnthropic(line) {
  const r = line && line.result, id = line && line.custom_id;
  if (!r || typeof r.type !== 'string') return { id, ok: false, billed: false, pause: true, why: 'unlesbar' };
  if (r.type === 'succeeded') {
    const m = r.message || {}, u = m.usage || {};
    const text = (m.content || []).filter((b) => b && b.type === 'text').map((b) => b.text || '').join('');
    const usage = { in: u.input_tokens || 0, out: u.output_tokens || 0, cw: u.cache_creation_input_tokens || 0, cr: u.cache_read_input_tokens || 0 };
    const stop = m.stop_reason || '';
    const base = { id, text, stop, usage, billed: true };
    if (stop === 'refusal') return Object.assign(base, { ok: false, fatal: true, why: 'abgelehnt' });
    if (stop === 'max_tokens') return Object.assign(base, { ok: false, retry: true, why: 'abgeschnitten' });
    if (stop !== 'end_turn' && stop !== 'stop_sequence') return Object.assign(base, { ok: false, retry: true, why: 'unerwartet: ' + (stop || 'ohne Ende') });
    if (!text.trim()) return Object.assign(base, { ok: false, retry: true, why: 'leer' });
    return Object.assign(base, { ok: true, why: '' });
  }
  if (r.type === 'errored') {
    const t = (r.error && r.error.error && r.error.error.type) || (r.error && r.error.type) || '';
    return { id, ok: false, billed: false, fatal: t === 'invalid_request_error', retry: t !== 'invalid_request_error', why: 'Fehler ' + t };
  }
  if (r.type === 'canceled' || r.type === 'expired') return { id, ok: false, billed: false, retry: true, free: true, why: r.type };
  return { id, ok: false, billed: false, pause: true, why: 'unbekannter Ergebnistyp ' + r.type }; // nie als kostenlos annehmen
}
function normOpenAI(line) {
  const id = line && line.custom_id;
  if (line && line.error) {
    const code = String(line.error.code || '');
    return { id, ok: false, billed: false, retry: true, free: /expired|cancel/.test(code), why: 'Fehler ' + code };
  }
  const res = line && line.response, b = res && res.body;
  if (!res || res.status_code !== 200 || !b) {
    const st = res && res.status_code;
    return { id, ok: false, billed: false, retry: st !== 400, fatal: st === 400, why: 'HTTP ' + (st || '?') };
  }
  const ch = (b.choices || [])[0] || {}, u = b.usage || {}, msg = ch.message || {};
  const text = typeof msg.content === 'string' ? msg.content : '';
  const cached = (u.prompt_tokens_details && u.prompt_tokens_details.cached_tokens) || 0;
  const usage = { in: (u.prompt_tokens || 0) - cached, out: u.completion_tokens || 0, cw: 0, cr: cached };
  const stop = ch.finish_reason || '', base = { id, text, stop, usage, billed: true };
  if ((typeof msg.refusal === 'string' && msg.refusal.trim()) || stop === 'content_filter') return Object.assign(base, { ok: false, fatal: true, why: 'abgelehnt' });
  if (stop === 'length') return Object.assign(base, { ok: false, retry: true, why: 'abgeschnitten' });
  if (stop !== 'stop') return Object.assign(base, { ok: false, retry: true, why: 'unerwartet: ' + (stop || 'ohne Ende') });
  if (!text.trim()) return Object.assign(base, { ok: false, retry: true, why: 'leer' });
  return Object.assign(base, { ok: true, why: '' });
}
function parseResults(vendor, jsonl) {
  const out = [], bad = [], seen = new Set(), dup = [];
  for (const raw of String(jsonl).split('\n')) {
    const s = raw.trim(); if (!s) continue;
    let j; try { j = JSON.parse(s); } catch (e) { bad.push(s.slice(0, 80)); continue; }
    const r = vendor === 'anthropic' ? normAnthropic(j) : normOpenAI(j);
    if (typeof r.id !== 'string') { bad.push('ohne custom_id'); continue; }
    if (seen.has(r.id)) { dup.push(r.id); continue; }
    seen.add(r.id); out.push(r);
  }
  return { out, bad, dup };
}
// Vollständigkeitsprüfung gegen das, was gesendet wurde: erst wenn nichts fehlt, nichts doppelt oder fremd ist,
// darf ein Teilpaket als erledigt gelten (und beim Anbieter gelöscht werden).
function classifyResults(ext /* extId → key */, parsed, counts) {
  const by = new Map(parsed.out.map((r) => [r.id, r]));
  const missing = Object.keys(ext).filter((e) => !by.has(e));
  const unknown = parsed.out.filter((r) => !(r.id in ext)).map((r) => r.id);
  const total = counts ? Object.values(counts).reduce((a, b) => a + (Number(b) || 0), 0) : null;
  const countMismatch = total !== null && total !== Object.keys(ext).length; // Zähler des Anbieters passen nicht zur Paketgröße
  return { by, missing, unknown, dup: parsed.dup, bad: parsed.bad.length, countMismatch,
    complete: !missing.length && !unknown.length && !parsed.dup.length && !parsed.bad.length && !countMismatch };
}

/* ---------- Auftrag ---------- */
const LIMITS = { rounds: 10, perRound: 40, total: 80, attempts: 2, reloads: 3, waitUnclear: 15 * 60e3 };
const newJob = (id, vendor) => ({ id, vendor, subs: [], inFlight: {}, meta: {}, attempts: {}, answered: {}, cleanup: [], stats: {}, status: 'sammelt' });
// Darf diese Anfrage (noch) in den Batch? Zählt Versuche je Schlüssel.
function canDefer(job, key) {
  const a = job.attempts[key];
  if (a && a.n >= LIMITS.attempts) return { ok: false, why: `Antwort ${a.n}× unbrauchbar (${a.why})` };
  return { ok: true };
}
function noteAttempt(job, key, subNonce, why) {
  const a = job.attempts[key] || { n: 0, why: '', subs: [] };
  if (!a.subs.includes(subNonce)) { a.subs.push(subNonce); a.n++; } // idempotent: ein Import zählt höchstens einmal
  a.why = why; job.attempts[key] = a;
}
// Auch wenn eine eingespielte, geprüfte Antwort beim Wiederabruf nicht mehr besteht (json() prüft erneut): als Versuch zählen
function noteHitFailure(job, key) { noteAttempt(job, key, 'hit-' + (job.attempts[key] ? job.attempts[key].n : 0), 'beim Abruf ungültig'); }
function overLimit(stat) {
  if (stat.rounds > LIMITS.rounds) return 'zu viele Runden';
  if (stat.thisRound > LIMITS.perRound) return 'zu viele Anfragen in einer Runde';
  if (stat.total > LIMITS.total) return 'zu viele Anfragen insgesamt';
  return '';
}
const driftOf = (answeredKeys, hitKeys) => { const hit = new Set(hitKeys); return answeredKeys.filter((k) => !hit.has(k)); };

/* Fehler beim Senden: eindeutig „nicht angelegt“ nur bei bestimmten 4xx; Zeitüberschreitung (408), Konflikt (409),
   5xx, Netz → unklar (der Anbieter könnte den Auftrag angelegt haben). */
const REJECTED = new Set([400, 401, 402, 403, 404, 413, 422, 429]);
const sendState = (e) => (e && REJECTED.has(e.status) ? 'abgelehnt' : 'unklar');

/* Teilpaket senden: Absicht zuerst dauerhaft speichern, erst dann senden. Niemals automatisch erneut senden. */
async function submitSub(job, part, api, save, now = Date.now) {
  const nonce = (await sha256('n|' + job.id + '|' + job.subs.length + '|' + now() + '|' + Math.random())).slice(0, 24);
  const ext = {}, lines = [];
  for (const q of part.items) { const e = await extIdOf(job.id, nonce, q.key); ext[e] = q.key; lines.push(batchLine(job.vendor, e, q.body)); }
  const sub = { nonce, t: now(), n: lines.length, model: part.model, ext, state: 'sendet', id: null, tries: 0, files: {} };
  for (const q of part.items) { job.inFlight[q.key] = nonce; job.meta[q.key] = { step: q.step, works: [...q.works], expect: q.expect || null }; }
  job.subs.push(sub);
  await save(job);                                                       // Absicht dauerhaft, VOR dem Senden
  try { sub.id = await api.create(lines, nonce, sub); sub.state = 'laeuft'; }
  catch (e) {
    sub.state = sendState(e);
    if (sub.state === 'abgelehnt') for (const k of Object.values(ext)) delete job.inFlight[k];
    await save(job);
    throw e;
  }
  await save(job);
  return sub;
}

/* Nach Absturz/Netzfehler: eigenen Auftrag beim Anbieter wiederfinden. Nur eindeutige Treffer, bereits anderen
   Teilpaketen zugeordnete Batch-IDs ausgeschlossen. Sonst Frage an die Lehrkraft (kein Neusenden). */
function matches(vendor, b, sub) {
  if (vendor === 'openai') return !!(b.metadata && b.metadata.kika === sub.nonce);
  const c = Date.parse(b.created_at) / 1000, rc = b.request_counts || {};
  const n = (rc.processing || 0) + (rc.succeeded || 0) + (rc.errored || 0) + (rc.canceled || 0) + (rc.expired || 0);
  return c >= sub.t / 1000 - 120 && c <= sub.t / 1000 + 900 && n === sub.n;
}
async function reconcile(job, api, save, now = Date.now) {
  const open = job.subs.filter((s) => s.state === 'sendet' || s.state === 'unklar');
  if (!open.length) return;
  const list = await api.listAll();                                      // alle Seiten
  const taken = new Set(job.subs.map((s) => s.id).filter(Boolean));
  for (const sub of open) {
    const c = list.filter((b) => !taken.has(b.id) && matches(job.vendor, b, sub));
    if (c.length === 1) { sub.id = c[0].id; sub.state = 'laeuft'; sub.adopted = true; taken.add(sub.id); }
    else if (c.length > 1) sub.state = 'frage';
    else if (now() - sub.t > LIMITS.waitUnclear) sub.state = 'frage';
  }
  await save(job);
}

/* Ergebnisse eines beendeten Teilpakets einspielen. Reihenfolge ist absturzsicher und wiederholbar:
   laden → vollständig prüfen → jede Antwort dauerhaft speichern → erst dann „importiert“ → erst dann beim Anbieter löschen. */
async function importSub(job, sub, api, io, save) {
  if (sub.state !== 'laeuft' && sub.state !== 'nachladen') return sub.state;
  const st = await api.status(sub);
  if (!st.ended) return 'wartet';
  const parsed = parseResults(job.vendor, await api.results(sub, st));
  const cls = classifyResults(sub.ext, parsed, st.counts);
  if (cls.dup.length || cls.unknown.length) { sub.state = 'gesperrt'; sub.why = cls.dup.length ? 'doppelte Kennung' : 'fremde Kennung'; await save(job); return sub.state; } // nichts löschen, nichts senden
  if (!cls.complete) {
    sub.tries++;
    sub.state = sub.tries >= LIMITS.reloads ? 'gesperrt' : 'nachladen';
    sub.why = `unvollständig: ${cls.missing.length} fehlen, ${cls.bad} beschädigt${cls.countMismatch ? ', Zähler passen nicht' : ''}`;
    await save(job);
    return sub.state;                                                      // inFlight bleibt: nichts wird neu gesendet
  }
  for (const [e, key] of Object.entries(sub.ext)) {
    const res = cls.by.get(e), meta = job.meta[key];
    if (res.pause) { sub.state = 'gesperrt'; sub.why = res.why; await save(job); return sub.state; }
    if (res.billed) await io.usage(sub, e, meta, res);                    // entdoppelt über bid = sub.id + ':' + e
    let val = null, why = res.why;
    if (res.ok) { try { val = io.validate(meta.step, res.text, meta.expect); } catch (er) { why = (er && er.why) || 'unbrauchbar'; } }
    if (val) {
      for (const w of meta.works) await io.put(w, key, val);              // dauerhaft (IndexedDB), idempotent
      for (const w of meta.works) { const a = job.answered[w] = job.answered[w] || []; if (!a.includes(key)) a.push(key); }
      delete job.attempts[key];
    } else if (res.fatal) { for (const w of meta.works) await io.failWork(w, why); }
    else if (!res.free) noteAttempt(job, key, sub.nonce, why);
  }
  for (const key of Object.values(sub.ext)) delete job.inFlight[key];
  sub.state = 'importiert';
  job.cleanup.push({ sub: sub.nonce, done: false });
  await save(job);                                                         // erst jetzt gilt das Teilpaket als erledigt
  try { await api.cleanup(sub); job.cleanup.find((c) => c.sub === sub.nonce).done = true; } catch (e) { /* bleibt in job.cleanup, wird wiederholt und angezeigt */ }
  await save(job);
  return sub.state;
}
async function retryCleanup(job, api, save) {
  for (const c of job.cleanup.filter((x) => !x.done)) { const sub = job.subs.find((s) => s.nonce === c.sub); try { await api.cleanup(sub); c.done = true; } catch (e) { /* nächstes Mal */ } }
  await save(job);
}

// Seitenweise Liste (Anthropic: has_more/last_id → after_id). Bricht bei Endlosschleife ab.
async function pagedList(fetchPage, maxPages = 50) {
  const all = []; let after = null;
  for (let i = 0; i < maxPages; i++) {
    const p = await fetchPage(after);
    all.push(...(p.data || []));
    if (!p.has_more || !p.last_id || p.last_id === after) return all;
    after = p.last_id;
  }
  throw new Error('Liste zu lang');
}

if (typeof module !== 'undefined') module.exports = { planItems, utf8len, sha256, extIdOf, batchLine, planParts, toJsonl, normAnthropic, normOpenAI, parseResults, classifyResults, LIMITS, newJob, canDefer, noteAttempt, noteHitFailure, overLimit, driftOf, sendState, submitSub, reconcile, importSub, retryCleanup, matches, pagedList };
```

## Anhang B: Tests zu Anhang A (36 Tests, alle bestanden)

```js
const assert = require('assert');
const B = require('./bausteine.js');
const K = (c) => c.repeat(64);
let n = 0; const queue = [];
const t = (name, f) => queue.push([name, f]);

/* ---------- simulierter Anbieter mit eingebauten Fehlern ---------- */
function provider(vendor, opt = {}) {
  const P = { batches: [], seq: 0, clock: Date.parse('2026-12-17T20:00:00Z'), calls: { create: 0, cleanup: 0, results: 0 }, lose: new Set(), reject: null, lost: 0, corrupt: false, dup: false, foreign: false, wrongCounts: false, kind: () => 'ok', cleanupFail: false, deleted: new Set(), unfinished: false };
  const resp = (line, kind) => {
    const id = line.custom_id, text = '{"ok":1}';
    if (vendor === 'anthropic') {
      if (kind === 'ok') return { custom_id: id, result: { type: 'succeeded', message: { content: [{ type: 'text', text }], stop_reason: 'end_turn', usage: { input_tokens: 10, output_tokens: 5 } } } };
      if (kind === 'cut') return { custom_id: id, result: { type: 'succeeded', message: { content: [{ type: 'text', text: '{"o' }], stop_reason: 'max_tokens', usage: { input_tokens: 10, output_tokens: 99 } } } };
      if (kind === 'bad') return { custom_id: id, result: { type: 'errored', error: { type: 'error', error: { type: 'invalid_request_error' } } } };
      if (kind === 'weird') return { custom_id: id, result: { type: 'surprise' } };
      if (kind === 'expired') return { custom_id: id, result: { type: 'expired' } };
    }
    if (kind === 'ok') return { id: 'r', custom_id: id, response: { status_code: 200, body: { choices: [{ message: { content: text }, finish_reason: 'stop' }], usage: { prompt_tokens: 10, completion_tokens: 5 } } }, error: null };
    if (kind === 'refusal') return { custom_id: id, response: { status_code: 200, body: { choices: [{ message: { content: null, refusal: 'Nein.' }, finish_reason: 'stop' }], usage: {} } } };
    return { custom_id: id, response: { status_code: 200, body: { choices: [{ message: { content: '{"o' }, finish_reason: 'length' }], usage: {} } } };
  };
  P.api = {
    async create(lines, nonce) {
      const i = P.calls.create++;
      if (P.reject && P.reject(i)) throw P.reject(i);
      if (vendor === 'openai') { const m = new Set(lines.map((l) => l.body.model)); if (m.size > 1) throw { status: 400, code: 'bad_request', message: 'mixed models' }; }
      const b = { id: 'b' + (++P.seq), created_at: new Date(P.clock + 5000).toISOString(), lines, metadata: vendor === 'openai' ? { kika: nonce } : undefined };
      P.batches.push(b);
      if (P.lose.has(i)) throw { code: 'network' };
      return b.id;
    },
    async listAll() { return P.batches.map((b) => ({ id: b.id, created_at: b.created_at, request_counts: { processing: b.lines.length, succeeded: 0, errored: 0, canceled: 0, expired: 0 }, metadata: b.metadata })).reverse(); },
    async status(sub) { const b = P.batches.find((x) => x.id === sub.id); const k = b.lines.length; return { ended: !P.unfinished, counts: P.wrongCounts ? { succeeded: k + 1 } : { succeeded: k } }; },
    async results(sub) {
      P.calls.results++;
      const b = P.batches.find((x) => x.id === sub.id);
      let rows = b.lines.map((l, i) => resp(l, P.kind(i, l)));
      if (P.lost > 0 && P.calls.results <= (P.lostTimes || 1)) rows = rows.slice(P.lost);
      let txt = rows.map((r) => JSON.stringify(r)).join('\n');
      if (P.corrupt && P.calls.results <= 1) txt += '\n{kaputt';
      if (P.dup) txt += '\n' + JSON.stringify(rows[0]);
      if (P.foreign) txt += '\n' + JSON.stringify(Object.assign({}, rows[0], { custom_id: K('f') }));
      return txt;
    },
    async cleanup(sub) { if (P.cleanupFail) throw new Error('x'); P.calls.cleanup++; P.deleted.add(sub.id); }
  };
  return P;
}
function env() {
  const saves = []; const store = { puts: [], failAt: -1, calls: 0 }; const usage = new Map(); const failed = [];
  return {
    saves, store, usage, failed,
    save: async (job) => { saves.push(JSON.stringify(job)); },
    io: {
      validate: (step, text) => { try { return JSON.parse(text); } catch (e) { throw { why: 'kein JSON' }; } },
      put: async (w, k, v) => { if (store.calls++ === store.failAt) throw new Error('Absturz'); store.puts.push([w, k]); },
      usage: async (sub, e, meta, res) => { usage.set(sub.id + ':' + e, res.usage); },
      failWork: async (w, why) => { failed.push([w, why]); }
    }
  };
}
const items = (vendor, nItems, model = 'm1') => Array.from({ length: nItems }, (_, i) => ({ key: B.sha256 ? null : null, i, step: 'Sprache', works: new Set(['w' + (i % 2)]), body: vendor === 'anthropic' ? { model, max_tokens: 10, stream: true, messages: [{ role: 'user', content: [{ type: 'text', text: 'ä' + i }] }] } : { model, stream: true, stream_options: {}, messages: [{ role: 'user', content: [{ type: 'text', text: 'ä' + i }] }] } }));
async function withKeys(arr) { for (const q of arr) q.key = await B.sha256('k' + q.i + Math.random()); return arr; }

/* ---------- Hilfsfunktionen ---------- */
t('Größe in UTF-8-Bytes, Reihenfolge bleibt', async () => {
  const mk = (i) => ({ custom_id: String(i).padStart(64, '0'), params: { d: 'ä'.repeat(100) } }); // 200 Bytes Nutzlast
  const lines = Array.from({ length: 6 }, (_, i) => mk(i));
  const one = B.utf8len(JSON.stringify(lines[0])) + 1;
  assert.ok(one > JSON.stringify(lines[0]).length, 'Umlaute zählen doppelt');
  const parts = B.planParts('anthropic', lines, one * 2 + 5, 1000);
  assert.strictEqual(parts.length, 3);
  assert.ok(parts.every((p) => B.utf8len(B.toJsonl(p.lines)) <= one * 2 + 5));
  assert.deepStrictEqual(parts.flatMap((p) => p.lines.map((l) => l.custom_id)), lines.map((l) => l.custom_id));
  assert.throws(() => B.planParts('anthropic', lines, 10));
});
t('OpenAI: ein Modell je Datei; Anthropic darf mischen', async () => {
  const L = (m, i) => ({ custom_id: String(i).padStart(64, '0'), method: 'POST', url: '/v1/chat/completions', body: { model: m } });
  const lines = [L('sol', 1), L('astra', 2), L('sol', 3), L('luna', 4)];
  const o = B.planParts('openai', lines);
  assert.strictEqual(o.length, 3); assert.ok(o.every((p) => new Set(p.lines.map((l) => l.body.model)).size === 1));
  assert.strictEqual(B.planParts('anthropic', lines).length, 1);
});
t('planItems: Modelle getrennt, Größe an der fertigen Zeile, Reihenfolge je Paket', async () => {
  const it = (m, i, big) => ({ key: K('a'), i, body: { model: m, stream: true, messages: [{ role: 'user', content: [{ type: 'text', text: 'ä'.repeat(big || 50) }] }] } });
  const items = [it('sol', 1), it('astra', 2), it('sol', 3), it('sol', 4, 400)];
  const p = B.planItems('openai', items, 100000, 1000);
  assert.deepStrictEqual(p.map((x) => [x.model, x.items.map((q) => q.i)]), [['sol', [1, 3, 4]], ['astra', [2]]]);
  const small = B.planItems('openai', items, 1300, 1000);
  assert.ok(small.length >= 3 && small.every((x) => new Set(x.items.map((q) => q.body.model)).size === 1));
  assert.ok(B.planItems('anthropic', items, 1e6, 1000).length === 1);
  assert.throws(() => B.planItems('openai', [it('sol', 1, 5000)], 1000));
});
t('batchLine: Whitelist, kein stream, kein cache_control, Original unverändert', async () => {
  const body = { model: 'm', stream: true, max_tokens: 5, tools: [1], temperature: 1, messages: [{ role: 'user', content: [{ type: 'image', source: { data: 'x' }, cache_control: { type: 'ephemeral' } }, { type: 'text', text: 'a' }] }], output_config: { effort: 'low' } };
  const L = B.batchLine('anthropic', K('a'), body);
  assert.deepStrictEqual(Object.keys(L.params).sort(), ['max_tokens', 'messages', 'model', 'output_config']);
  assert.ok(!L.params.messages[0].content[0].cache_control && body.messages[0].content[0].cache_control);
  const O = B.batchLine('openai', K('a'), { model: 'g', stream: true, stream_options: {}, reasoning_effort: 'medium', messages: [] });
  assert.deepStrictEqual([O.method, O.url, 'stream' in O.body, O.body.reasoning_effort], ['POST', '/v1/chat/completions', false, 'medium']);
  assert.throws(() => B.batchLine('anthropic', 'kurz', body));
});
t('Externe Kennung: gültig, eindeutig je Auftrag/Teilpaket', async () => {
  const a = await B.extIdOf('job1', 'n1', K('a')), b = await B.extIdOf('job1', 'n2', K('a')), c = await B.extIdOf('job1', 'n1', K('a'));
  assert.ok(/^[a-zA-Z0-9_-]{1,64}$/.test(a)); assert.notStrictEqual(a, b); assert.strictEqual(a, c);
});
t('Ergebniszeilen Anthropic: alle Fälle inkl. unbekannter Typ', async () => {
  const ok = { custom_id: 'a', result: { type: 'succeeded', message: { content: [{ type: 'thinking' }, { type: 'text', text: '{"a":' }, { type: 'text', text: '1}' }], stop_reason: 'end_turn', usage: { input_tokens: 10, output_tokens: 5, cache_read_input_tokens: 2 } } } };
  const mk = (id, result) => ({ custom_id: id, result });
  const rows = [ok, mk('b', { type: 'succeeded', message: { content: [{ type: 'text', text: '{' }], stop_reason: 'max_tokens', usage: {} } }), mk('c', { type: 'errored', error: { error: { type: 'invalid_request_error' } } }), mk('d', { type: 'errored', error: { error: { type: 'overloaded_error' } } }),
    mk('e', { type: 'expired' }), mk('f', { type: 'canceled' }), mk('g', { type: 'succeeded', message: { content: [{ type: 'text', text: 'x' }], stop_reason: 'refusal', usage: {} } }), mk('h', { type: 'neu' }), mk('i', { type: 'succeeded', message: { content: [{ type: 'text', text: 'x' }], stop_reason: 'pause_turn', usage: {} } })];
  const { out, bad } = B.parseResults('anthropic', rows.map(JSON.stringify).join('\n') + '\n{kaputt\n');
  assert.strictEqual(bad.length, 1);
  const m = Object.fromEntries(out.map((r) => [r.id, r]));
  assert.deepStrictEqual([m.a.ok, m.a.text, m.a.usage.in, m.a.usage.cr], [true, '{"a":1}', 10, 2]);
  assert.deepStrictEqual([m.b.why, m.b.retry, m.b.billed], ['abgeschnitten', true, true]);
  assert.deepStrictEqual([m.c.fatal, m.c.billed], [true, false]); assert.deepStrictEqual([m.d.retry, m.d.billed, !!m.d.free], [true, false, false]);
  assert.deepStrictEqual([m.e.free, m.f.free, m.e.billed], [true, true, false]);
  assert.deepStrictEqual([m.g.fatal, m.g.billed], [true, true]);
  assert.deepStrictEqual([m.h.pause, !!m.h.free, !!m.h.retry], [true, false, false], 'unbekannter Typ: weder kostenlos noch wiederholbar');
  assert.deepStrictEqual([m.i.ok, m.i.retry, /unerwartet/.test(m.i.why)], [false, true, true]);
});
t('Ergebniszeilen OpenAI: refusal, length, Fehler, abgelaufen', async () => {
  const ok = { custom_id: 'a', response: { status_code: 200, body: { choices: [{ message: { content: '{"a":1}' }, finish_reason: 'stop' }], usage: { prompt_tokens: 100, completion_tokens: 9, prompt_tokens_details: { cached_tokens: 40 } } } }, error: null };
  const { out } = B.parseResults('openai', [ok,
    { custom_id: 'b', response: { status_code: 200, body: { choices: [{ message: { content: null, refusal: 'Nein' }, finish_reason: 'stop' }], usage: {} } } },
    { custom_id: 'c', response: { status_code: 200, body: { choices: [{ message: { content: '{' }, finish_reason: 'length' }], usage: {} } } },
    { custom_id: 'd', response: { status_code: 400, body: {} } }, { custom_id: 'e', response: null, error: { code: 'batch_expired' } }, { custom_id: 'f', response: null, error: { code: 'server_error' } }].map(JSON.stringify).join('\n'));
  const m = Object.fromEntries(out.map((r) => [r.id, r]));
  assert.deepStrictEqual([m.a.ok, m.a.usage.in, m.a.usage.cr], [true, 60, 40]);
  assert.deepStrictEqual([m.b.fatal, m.b.why], [true, 'abgelehnt']); assert.deepStrictEqual([m.c.why, m.c.billed], ['abgeschnitten', true]);
  assert.deepStrictEqual([m.d.fatal, m.d.billed], [true, false]); assert.deepStrictEqual([m.e.free, !!m.f.free], [true, false]);
});
t('Doppelte Kennung wird erkannt', async () => {
  const r = { custom_id: 'a', result: { type: 'expired' } };
  const p = B.parseResults('anthropic', [r, r, { custom_id: 'b', result: { type: 'expired' } }].map(JSON.stringify).join('\n'));
  assert.deepStrictEqual([p.out.length, p.dup], [2, ['a']]);
});
t('Seitenweise Liste: alle Seiten, Schutz vor Endlosschleife', async () => {
  const pages = { null: { data: [1, 2], has_more: true, last_id: 'p1' }, p1: { data: [3], has_more: true, last_id: 'p2' }, p2: { data: [4], has_more: false } };
  assert.deepStrictEqual(await B.pagedList(async (a) => pages[a]), [1, 2, 3, 4]);
  await assert.rejects(B.pagedList(async (a) => ({ data: [1], has_more: true, last_id: String(a) + 'x' }), 3), /zu lang/);
});
t('Versuche: idempotent je Teilpaket, Grenze greift', async () => {
  const job = B.newJob('j', 'anthropic');
  B.noteAttempt(job, 'k', 'n1', 'abgeschnitten'); B.noteAttempt(job, 'k', 'n1', 'abgeschnitten');
  assert.strictEqual(job.attempts.k.n, 1); assert.ok(B.canDefer(job, 'k').ok);
  B.noteAttempt(job, 'k', 'n2', 'leer'); assert.ok(!B.canDefer(job, 'k').ok);
  const j2 = B.newJob('j', 'anthropic'); B.noteHitFailure(j2, 'x'); B.noteHitFailure(j2, 'x'); assert.ok(!B.canDefer(j2, 'x').ok, 'ungültig beim Abruf zählt');
});
t('Sendefehler: nur bestimmte 4xx eindeutig abgelehnt', async () => {
  for (const s of [400, 401, 403, 413, 429]) assert.strictEqual(B.sendState({ status: s }), 'abgelehnt');
  for (const s of [408, 409, 500, 502, 529, undefined]) assert.strictEqual(B.sendState({ status: s }), 'unklar');
  assert.strictEqual(B.sendState({ code: 'network' }), 'unklar');
});

/* ---------- Ablauf mit simuliertem Anbieter ---------- */
const part = async (vendor, k, model) => ({ model: model || 'm1', items: await withKeys(items(vendor, k, model)) });
for (const vendor of ['anthropic', 'openai']) {
  t(`${vendor}: normaler Ablauf, Löschen erst nach dem Speichern`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 6), P.api, E.save);
    assert.strictEqual(sub.state, 'laeuft'); assert.strictEqual(Object.keys(job.inFlight).length, 6);
    assert.ok(E.saves.length >= 2 && JSON.parse(E.saves[0]).subs[0].state === 'sendet', 'Absicht vor dem Senden gespeichert');
    const realCleanup = P.api.cleanup; let sawSaved = null;
    P.api.cleanup = async (s) => { sawSaved = /"state":"importiert"/.test(E.saves[E.saves.length - 1]) && E.store.puts.length === 6; return realCleanup(s); };
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
    assert.strictEqual(sawSaved, true, 'beim Löschen ist „importiert“ schon dauerhaft gespeichert und alle Antworten liegen im Speicher');
    assert.strictEqual(E.store.puts.length, 6); assert.strictEqual(E.usage.size, 6);
    assert.deepStrictEqual([P.calls.cleanup, Object.keys(job.inFlight).length], [1, 0]);
    assert.ok(job.cleanup.every((c) => c.done));
  });
  t(`${vendor}: fehlende Ergebniszeilen → nachladen statt löschen, danach vollständig`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 8), P.api, E.save);
    P.lost = 3; P.lostTimes = 1;
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'nachladen');
    assert.deepStrictEqual([E.store.puts.length, P.calls.cleanup, Object.keys(job.inFlight).length], [0, 0, 8], 'nichts gelöscht, nichts freigegeben');
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
    assert.deepStrictEqual([E.store.puts.length, P.calls.cleanup], [8, 1]);
  });
  t(`${vendor}: dauerhaft fehlende Zeilen → gesperrt, nichts gelöscht, nichts neu gesendet`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 5), P.api, E.save);
    P.lost = 2; P.lostTimes = 99;
    const s = []; for (let i = 0; i < 4; i++) s.push(await B.importSub(job, sub, P.api, E.io, E.save));
    assert.deepStrictEqual(s.slice(0, 3), ['nachladen', 'nachladen', 'gesperrt']); assert.strictEqual(s[3], 'gesperrt');
    assert.deepStrictEqual([P.calls.cleanup, Object.keys(job.inFlight).length, P.calls.create], [0, 5, 1]);
  });
  t(`${vendor}: beschädigte Zeile → nachladen`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 4), P.api, E.save); P.corrupt = true;
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'nachladen');
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
  });
  t(`${vendor}: doppelte oder fremde Kennung → gesperrt, nichts gelöscht`, async () => {
    for (const f of ['dup', 'foreign']) {
      const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
      const sub = await B.submitSub(job, await part(vendor, 3), P.api, E.save); P[f] = true;
      assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'gesperrt');
      assert.deepStrictEqual([P.calls.cleanup, E.store.puts.length], [0, 0]);
    }
  });
  t(`${vendor}: Zähler des Anbieters passen nicht → nicht übernehmen`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 3), P.api, E.save); P.wrongCounts = true;
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'nachladen'); assert.strictEqual(P.calls.cleanup, 0);
  });
  t(`${vendor}: Absturz mitten im Einspielen → Wiederholung ohne Doppelzählung`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const sub = await B.submitSub(job, await part(vendor, 6), P.api, E.save);
    P.kind = (i) => (i === 5 ? 'cut' : 'ok'); // eine abgeschnittene Antwort (zählt als Versuch), zuletzt verarbeitet
    E.store.failAt = 3;
    await assert.rejects(B.importSub(job, sub, P.api, E.io, E.save), /Absturz/);
    assert.deepStrictEqual([sub.state, P.calls.cleanup], ['laeuft', 0]);
    assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
    assert.strictEqual(E.usage.size, 6, 'je Anfrage genau eine Kostenbuchung');
    const cut = Object.values(job.attempts); assert.deepStrictEqual([cut.length, cut[0].n], [1, 1]);
    assert.strictEqual(Object.keys(job.inFlight).length, 0);
  });
  t(`${vendor}: Ergebnisarten → richtige Folgen`, async () => {
    const P = provider(vendor), E = env(), job = B.newJob('job', vendor);
    const kinds = vendor === 'anthropic' ? ['ok', 'cut', 'bad', 'expired', 'weird'] : ['ok', 'cut', 'refusal', 'ok', 'ok'];
    P.kind = (i) => kinds[i];
    const sub = await B.submitSub(job, await part(vendor, 5), P.api, E.save);
    const r = await B.importSub(job, sub, P.api, E.io, E.save);
    if (vendor === 'anthropic') { assert.strictEqual(r, 'gesperrt', 'unbekannter Typ hält an'); assert.strictEqual(P.calls.cleanup, 0); }
    else { assert.strictEqual(r, 'importiert'); assert.deepStrictEqual([E.failed.length, Object.keys(job.attempts).length], [1, 1]); }
  });
}
t('Anthropic: ungültige Antworten zählen als Versuch, abgelaufene nicht', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic');
  P.kind = (i) => (i === 0 ? 'bad' : i === 1 ? 'expired' : i === 2 ? 'cut' : 'ok');
  const sub = await B.submitSub(job, await part('anthropic', 4), P.api, E.save);
  assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
  assert.strictEqual(E.failed.length, 1, 'invalid_request_error: Arbeit scheitert, keine Wiederholung');
  assert.deepStrictEqual(Object.values(job.attempts).map((a) => a.n), [1]);
  assert.strictEqual(E.usage.size, 2, 'nur berechnete Anfragen (cut, ok) gebucht');
});
t('Anthropic: Absturz beim Senden, zwei Pakete – Zuordnung korrekt, nichts doppelt', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic'); let now = Date.parse('2026-12-17T20:00:00Z');
  const a = await B.submitSub(job, await part('anthropic', 20), P.api, E.save, () => now);       // Antwort kommt an
  P.lose.add(1);
  await assert.rejects(B.submitSub(job, await part('anthropic', 20), P.api, E.save, () => now + 3000)); // Antwort verloren, Batch existiert
  const b = job.subs[1]; assert.strictEqual(b.state, 'unklar'); assert.strictEqual(P.batches.length, 2);
  await B.reconcile(job, P.api, E.save, () => now + 60000);
  assert.strictEqual(b.id, P.batches[1].id, 'zweites Paket bekommt das zweite Batch, nicht das erste');
  assert.notStrictEqual(a.id, b.id); assert.strictEqual(P.calls.create, 2);
});
t('Anthropic: gleiche Anzahl, Batch nicht auffindbar → erst nach Frist Frage, nie automatisch senden', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic'); const now = Date.parse('2026-12-17T20:00:00Z');
  P.reject = () => ({ code: 'network' });
  await assert.rejects(B.submitSub(job, await part('anthropic', 10), P.api, E.save, () => now));
  const sub = job.subs[0]; assert.strictEqual(sub.state, 'unklar');
  await B.reconcile(job, P.api, E.save, () => now + 60000); assert.strictEqual(sub.state, 'unklar');
  await B.reconcile(job, P.api, E.save, () => now + 16 * 60e3); assert.strictEqual(sub.state, 'frage');
  assert.strictEqual(P.calls.create, 1 /* nur der eine Versuch */); assert.strictEqual(Object.keys(job.inFlight).length, 10, 'bleibt gesperrt');
});
t('Anthropic: zwei gleichartige fremde Batches → mehrdeutig, Frage', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic'); const now = Date.parse('2026-12-17T20:00:00Z');
  P.lose.add(0); await assert.rejects(B.submitSub(job, await part('anthropic', 7), P.api, E.save, () => now));
  P.batches.push({ id: 'fremd', created_at: new Date(now + 20000).toISOString(), lines: Array(7).fill({ custom_id: 'x' }) });
  await B.reconcile(job, P.api, E.save, () => now + 60000); assert.strictEqual(job.subs[0].state, 'frage');
});
t('OpenAI: Wiederfinden eindeutig über metadata', async () => {
  const P = provider('openai'), E = env(), job = B.newJob('job', 'openai'); const now = Date.parse('2026-12-17T20:00:00Z');
  P.lose.add(1);
  await B.submitSub(job, await part('openai', 3, 'sol'), P.api, E.save, () => now);
  await assert.rejects(B.submitSub(job, await part('openai', 3, 'sol'), P.api, E.save, () => now + 1000));
  await B.reconcile(job, P.api, E.save, () => now + 5000);
  assert.deepStrictEqual(job.subs.map((s) => s.id), ['b1', 'b2']); assert.strictEqual(P.calls.create, 2);
});
t('Senden: klar abgelehnt gibt frei, unklar nicht', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic');
  P.reject = (i) => (i === 0 ? { status: 400, code: 'bad_request' } : { status: 529, code: 'overloaded' });
  await assert.rejects(B.submitSub(job, await part('anthropic', 3), P.api, E.save));
  assert.deepStrictEqual([job.subs[0].state, Object.keys(job.inFlight).length], ['abgelehnt', 0]);
  await assert.rejects(B.submitSub(job, await part('anthropic', 3), P.api, E.save));
  assert.deepStrictEqual([job.subs[1].state, Object.keys(job.inFlight).length], ['unklar', 3]);
});
t('Löschen schlägt fehl → bleibt vermerkt und wird wiederholt', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic');
  const sub = await B.submitSub(job, await part('anthropic', 2), P.api, E.save); P.cleanupFail = true;
  assert.strictEqual(await B.importSub(job, sub, P.api, E.io, E.save), 'importiert');
  assert.deepStrictEqual(job.cleanup.map((c) => c.done), [false]);
  P.cleanupFail = false; await B.retryCleanup(job, P.api, E.save); assert.deepStrictEqual([job.cleanup[0].done, P.calls.cleanup], [true, 1]);
});
t('Gleiche Anfrage in zwei Arbeiten: einmal gesendet, beiden zugeordnet', async () => {
  const P = provider('anthropic'), E = env(), job = B.newJob('job', 'anthropic');
  const p = await part('anthropic', 1); p.items[0].works = new Set(['w1', 'w2']);
  const sub = await B.submitSub(job, p, P.api, E.save); await B.importSub(job, sub, P.api, E.io, E.save);
  assert.deepStrictEqual(E.store.puts.map((x) => x[0]).sort(), ['w1', 'w2']); assert.strictEqual(P.batches[0].lines.length, 1);
});
t('Drift und Grenzen', async () => {
  assert.deepStrictEqual(B.driftOf(['a', 'b'], ['a']), ['b']); assert.deepStrictEqual(B.driftOf(['a'], ['a', 'c']), []);
  assert.strictEqual(B.overLimit({ rounds: 3, thisRound: 12, total: 30 }), ''); assert.ok(B.overLimit({ rounds: 11, thisRound: 1, total: 1 })); assert.ok(B.overLimit({ rounds: 1, thisRound: 41, total: 41 }));
});

(async () => {
  for (const [name, f] of queue) { try { await f(); n++; console.log('ok', name); } catch (e) { console.log('FEHLER', name, '\n   ', (e && e.stack || e).toString().split('\n').slice(0, 4).join('\n    ')); process.exitCode = 1; } }
  console.log(n + ' von ' + queue.length + ' Tests bestanden');
})();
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
