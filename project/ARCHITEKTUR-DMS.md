# Architekturplan: Schlankes Dokumentenmanagementsystem (DMS) mit Docling + Mini-LLM

**Zielplattform:** Linux Mint 22.3, 8 GB RAM, lokaler Betrieb (keine Cloud)
**Stand:** 09.12.2026 (v1.1: ergänzt um Einbindung in das KaaS-Konzept „Team P“, siehe Kapitel 10 · v1.2: Zielrechner 8 GB / Linux Mint 22.3 · v1.3: Ablage in Apple iCloud Drive)
**Quellen:** eigene Anforderungen · „Team P KaaS – Konzeptübersicht 1.0“ (26.03.2026) · „Wissens-as-a-Service (KaaS) – Architektur für kommerzielles LLM-Produkt“

---

## 1. Anforderungen (zusammengefasst)

| # | Anforderung | Umsetzung |
|---|---|---|
| A1 | Zentrale Dateiablage in **Apple iCloud Drive** auslesen | lokaler Spiegel (rclone oder Mac-Brücke) + periodischer Scanner |
| A2 | Altbestand: `.doc`, `.docx`, `.pdf` | LibreOffice (nur `.doc` → `.docx`), danach Docling |
| A3 | Konvertierung nach Markdown via **Docling** | Docling, ressourcenschonend konfiguriert |
| A4 | Verarbeitung durch ein **Mini-LLM**, Original muss später wieder aufrufbar sein | Klein-LLM für Metadaten/Kategorien + Embeddings; jeder Datensatz verweist per Pfad + SHA-256 auf das Original |
| A5 | Eingabemaske für Parameter, Benachrichtigungen, Fehler | Web-Oberfläche „Einstellungen“ + „Verarbeitungsstatus/Fehler“ |
| A6 | Anwendung mit Volltextsuche, Kategorisierung, Metadaten | Web-App mit Hybrid-Suche (Volltext + semantisch), Kategorien, Tags, Vorschau |

---

## 2. Kernaussage zur Hardware (8 GB RAM, Linux Mint 22.3)

**Zielrechner:** 8 GB RAM, Linux Mint 22.3 (Basis Ubuntu 24.04 LTS, Python 3.12, Kernel 6.x, Support bis 2029).
Mit 8 GB ist die Architektur **komfortabel** betreibbar: OCR für Scans, Tabellenerkennung und ein 3B-Sprachmodell sind möglich. Es gelten weiterhin drei Regeln, damit der Rechner auch tagsüber reaktionsschnell bleibt:

1. **Höchstens eine schwere KI-Komponente gleichzeitig.** Docling-PDF/OCR und das Sprachmodell laufen nicht parallel. Das Embedding-Modell (klein) darf parallel geladen bleiben.
2. **Keine Server-Schwergewichte.** Kein Elasticsearch, kein PostgreSQL, kein Redis, kein Java (Tika). Stattdessen **SQLite** (FTS5 + sqlite-vec): eine Datei, praktisch kein RAM-Overhead.
3. **Indexierung bevorzugt in Leerlaufzeiten.** Die Suche ist leicht, die Erstindexierung ist schwer. Laufende Deltas (wenige neue Dokumente) dürfen auch tagsüber verarbeitet werden.

### RAM-Budget (Richtwerte)

| Komponente | RAM | Wann aktiv |
|---|---|---|
| Linux Mint 22.3 **Cinnamon** (Standard-Edition, Xfce spart ~0,3 GB) | ~1,2–1,5 GB | immer |
| Web-App (FastAPI) + SQLite | ~0,15 GB | immer |
| Embedding-Modell (multilingual-e5-small, ONNX/CPU) | ~0,3–0,5 GB | dauerhaft geladen (Suche + Indexierung) |
| Docling – DOCX | ~0,2 GB | Phase 1 |
| Docling – PDF mit Layout- und Tabellenmodell | ~1,5–2,5 GB | Phase 1 |
| Docling – PDF mit OCR (Tesseract) | +0,3–0,8 GB | Phase 1, nur Scans |
| Sprachmodell **Qwen2.5-3B-Instruct Q4_K_M** (llama.cpp, 4k Kontext) | ~2,3–2,8 GB | Phase 3 |
| **zram-Swap** (4 GB komprimiert) | Puffer | Absicherung |
| **Spitzenlast** (System + App + Embeddings + Sprachmodell) | **~4,5–5,5 GB** | Reserve ~2,5 GB |

➡ Für Arbeitsplatznutzung parallel (Browser, Office) bleibt genug Reserve. Wer den Rechner als reinen Server betreibt, kann statt Qwen2.5-3B auch ein 7B-Modell in Q4 (~5 GB) testen. Dann aber nur nachts und ohne parallele Docling-Läufe.

---

## 3. Architekturübersicht

```
 ┌───────────────────────────────┐
 │ Zentrale Ablage (iCloud Drive)│   Spiegel iCloud → lokal: /srv/dms/ablage
 └──────────────┬────────────────┘
                │ 1. Scan (Polling, mtime + SHA-256)
                ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  INGEST-WORKER (Python, systemd-Service, 1 Job gleichzeitig)  │
 │                                                              │
 │  Phase 0  Erkennen   neu / geändert / gelöscht / verschoben   │
 │  Phase 1  Konvert.   .doc ─LibreOffice→ .docx ─Docling→ .md   │
 │                      .pdf ─Docling (OCR aus/optional)→ .md    │
 │  Phase 2  Chunking + Embeddings (e5-small, ONNX)              │
 │  Phase 3  Mini-LLM:  Kategorie, Schlagworte, Zusammenfassung, │
 │                      Datum, Absender/Ersteller, Dokumenttyp   │
 │  Phase 4  Index:     SQLite FTS5 + sqlite-vec + Metadaten     │
 └──────────────┬───────────────────────────────────────────────┘
                │
                ▼
 ┌──────────────────────────────┐      ┌──────────────────────────┐
 │ SQLite  dms.db               │      │ Markdown-Cache           │
 │ documents, chunks, fts,      │      │ /var/lib/dms/md/<hash>.md│
 │ vectors, categories, jobs,   │      └──────────────────────────┘
 │ settings, events             │
 └──────────────┬───────────────┘
                │
                ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  WEB-APP (FastAPI + Jinja2/HTMX, Port 8080, nur LAN)          │
 │  • Suche (Volltext + semantisch, Filter, Facetten)            │
 │  • Dokumentansicht: MD-Vorschau | „Original öffnen“           │
 │  • Kategorien/Tags pflegen, LLM-Vorschläge bestätigen         │
 │  • Einstellungen-Maske   • Status/Fehler   • Benachrichtigung │
 └──────────────────────────────────────────────────────────────┘
                │
                ▼  Notifier: E-Mail (SMTP) · ntfy (Push) · Desktop (notify-send)
```

---

## 4. Komponenten im Detail

### 4.1 Anbindung der zentralen Ablage (Apple iCloud Drive)

Die zentrale Ablage liegt in **Apple iCloud Drive**. Apple bietet **keinen Linux-Client** und keine offizielle Programmierschnittstelle für iCloud Drive. Das ist der technisch schwächste Punkt der Architektur. Deshalb liest das DMS nie direkt aus iCloud, sondern immer aus einem **lokalen Spiegel** (`/srv/dms/ablage`). Wie dieser Spiegel befüllt wird, ist austauschbar:

| Variante | Funktionsweise | Pro | Contra |
|---|---|---|---|
| **A – rclone, iCloud-Drive-Backend** | `rclone sync icloud:Ablage /srv/dms/ablage` per systemd-Timer, Einbahnstraße iCloud → lokal | läuft direkt auf dem Linux-Rechner, kein Zweitgerät | inoffizielle Schnittstelle (kann bei Änderungen durch Apple brechen); Anmeldung mit Apple-ID + Zwei-Faktor-Code, die **regelmäßig erneuert** werden muss; **„Erweiterter Datenschutz“ (Advanced Data Protection) muss aus** und **„Auf iCloud-Daten im Web zugreifen“ an** sein; kein reiner Lesezugang möglich |
| **B – Mac oder Windows-PC als Brücke** | Ein vorhandener Mac (oder PC mit „iCloud für Windows“) synchronisiert iCloud Drive offiziell und gibt den Ordner per **Syncthing** oder SMB nur lesend an den Linux-Rechner weiter | offizieller Apple-Client, stabil, kein Token-Ablauf | Zweitgerät muss laufen; auf dem Mac „Mac-Speicher optimieren“ für den Ordner abschalten bzw. „Immer heruntergeladen lassen“, sonst liegen nur Platzhalter vor |
| **C – Ablage umziehen** | Zentrale Ablage auf Nextcloud, NAS oder einen Cloud-Speicher mit stabiler Linux-Anbindung verlegen | dauerhaft wartungsarm, echter Nur-Lese-Zugang möglich | Umstellung der Arbeitsweise aller Nutzer |

**Empfehlung:** Pilot mit **Variante A**. Für den Dauerbetrieb **Variante B**, falls ein Mac vorhanden ist, sonst mittelfristig **Variante C**. Das DMS selbst ändert sich dabei nicht, weil es nur den lokalen Spiegel kennt.

> Hinweis: Die Angaben zu Variante A (Voraussetzungen, Erneuerungsintervall der Anmeldung, Funktionsumfang) beruhen auf dem Kenntnisstand zum iCloud-Backend von rclone (ab Version 1.69) und sind vor der Einführung im Pilot zu prüfen. Die Linux-Mint-Paketquellen enthalten ggf. eine ältere rclone-Version; aktuelle Version über rclone.org installieren.

**Dokumentidentität und Änderungserkennung**
- iCloud liefert über rclone keine verlässlichen Prüfsummen. Maßgeblich ist deshalb die **SHA-256-Prüfsumme der Datei im lokalen Spiegel** (zweistufig: erst Änderungszeit + Größe, nur bei Abweichung SHA-256).
- **Verschiebe-/Umbenennungs-Erkennung:** gleicher Hash, neuer Pfad → nur Pfad aktualisieren, keine Neuverarbeitung.
- Bereits indexierte Dokumente werden dadurch nie doppelt verarbeitet; ein Verschieben in ein „Erledigt“-Verzeichnis ist nicht nötig.

**Besonderheiten von iCloud Drive**
- **Pages/Numbers/Keynote-Dateien** sind Apple-Formate, die Docling nicht liest. Sie werden ausgeschlossen und im Status als „nicht unterstütztes Format“ gelistet (Umwandlung nach `.docx`/`.pdf` ggf. auf dem Mac per Stapelexport).
- macOS-Hilfsdateien ausschließen: `.DS_Store`, `._*`, `*.icloud` (Platzhalter), `~$*.docx`.
- **Sicherheitsbremse:** Meldet ein Sync-Lauf mehr als z. B. 10 % gelöschte Dateien, wird der Lauf angehalten und eine Benachrichtigung verschickt (`rclone sync --max-delete`). Das schützt vor Massenlöschung, wenn iCloud wegen einer abgelaufenen Anmeldung eine leere Liste liefert.
- **Ablauf der Anmeldung** (Variante A): Der Health-Check erkennt fehlgeschlagene Sync-Läufe und schickt eine Benachrichtigung „iCloud-Anmeldung erneuern“. Bis dahin arbeitet das DMS mit dem letzten Spiegelstand weiter.
- Da bei Variante A kein Nur-Lese-Zugang möglich ist, verwendet das DMS **ausschließlich `rclone sync` in Richtung lokal** und nie Befehle, die nach iCloud schreiben. Die rclone-Konfiguration enthält den Zugang zum gesamten Apple-Konto und ist **wie ein Passwort zu schützen** (Dateirechte 600, nur Dienstbenutzer).

**Umzug auf einen neuen Rechner**
- rclone (aktuelle Version) installieren und mit `rclone config` neu bei iCloud anmelden (Apple-ID + Zwei-Faktor-Code). Ein Kopieren der alten Konfiguration ist möglich, die gespeicherte Anmeldung kann aber bereits abgelaufen sein. Die Neuanmeldung ist der sicherere Weg.
- **DMS-Datenbank und Spiegelordner aus dem Backup zurückspielen** → keine Neuindexierung. Fehlt der Spiegel, wird er neu heruntergeladen; über die SHA-256-Prüfsummen erkennt das DMS die Dateien wieder und verarbeitet sie nicht erneut.
- Eine manuell eingerichtete iCloud-Anbindung des Altrechners wird nicht übernommen, sondern durch ein Einrichtungsskript ersetzt, damit die Installation reproduzierbar ist.

### 4.2 Konvertierung (Docling)
- **`.docx`** → Docling `DocxBackend` (rein parserbasiert, kein ML-Modell, schnell, wenig RAM).
- **`.doc`** (altes Word) → wird von Docling **nicht** unterstützt → vorher `soffice --headless --convert-to docx` in temporäres Verzeichnis.
- **`.pdf`** → Docling PDF-Pipeline mit:
  - `do_ocr = False` standardmäßig (PDFs mit Textlayer),
  - automatische Erkennung „kein Textlayer“ → OCR mit **Tesseract** (`tesseract-ocr-deu` aus den Mint-Paketquellen), standardmäßig **aktiv**; EasyOCR ist mit 8 GB möglich, aber langsamer auf CPU,
  - `do_table_structure` standardmäßig **aktiv** (mit 8 GB unkritisch, abschaltbar),
  - Seitenlimit pro Dokument und Timeout (Schutz vor Riesen-PDFs).
- **Fallback** bei Docling-Fehler/Out-of-Memory: `pymupdf4llm` (sehr leicht) → Markdown in geringerer Qualität, Dokument wird als „Fallback“ markiert.
- Jede Konvertierung in **separatem Unterprozess** mit Speicherlimit (`ulimit`/`resource.setrlimit`) → ein Absturz reißt nicht den Worker mit.

### 4.3 Mini-LLM – Rolle klar abgrenzen
Ein Mini-LLM ist **nicht** der Ort, an dem Dokumente „gespeichert“ werden. Ein LLM kann sich Dokumente nicht zuverlässig merken. Die Rückverfolgbarkeit zum Original kommt aus der **Datenbank** (Retrieval). Das LLM übernimmt nur Aufgaben, die es gut kann:

| Aufgabe | Werkzeug |
|---|---|
| Semantische Suche („Rechnungen zu Dachreparatur“) | **Embedding-Modell** `intfloat/multilingual-e5-small` (deutschfähig, 118 M Parameter, ONNX) |
| Kategorie-Vorschlag aus fester Liste | Mini-LLM, JSON-Ausgabe mit Grammatik-Zwang (llama.cpp GBNF) |
| Schlagworte, Kurz-Zusammenfassung (3 Sätze), Dokumentdatum, Absender, Dokumenttyp | Mini-LLM, JSON |
| Optional: Frage an Dokumente („Wann lief der Vertrag X aus?“) mit Quellenangabe | RAG: Suche → Top-3-Chunks → Mini-LLM → Antwort + Link zum Original |

- **Runtime:** `llama.cpp` (`llama-server`), CPU, startet nur in Phase 3 und wird danach beendet (oder `--mlock` aus, Idle-Timeout).
- **Modell-Empfehlung 8 GB:** `Qwen2.5-3B-Instruct` **Q4_K_M** (~2 GB Datei), deutlich bessere Deutsch-Qualität für Klassifikation, Extraktion und Zusammenfassung als 1.5B.
  Alternativen: `Llama-3.2-3B-Instruct` Q4; für schnelle Massenläufe `Qwen2.5-1.5B-Instruct` Q4 (~1 GB).
- Eingabe ans LLM: die **ersten ~3.000 Tokens** + Dateiname + Ordnerpfad (Ordnerstruktur enthält oft schon Kategorie-Information) → schnell und speicherschonend.
- LLM-Ergebnisse sind **Vorschläge** (Status „vorgeschlagen“), die in der App bestätigt oder korrigiert werden können. Korrekturen fließen als Few-Shot-Beispiele in künftige Prompts.

### 4.4 Rückverknüpfung zum Original (A4)
Jeder Datensatz enthält:
- `doc_id` (UUID), `sha256`, `source_path` (aktueller Pfad in der Ablage), `source_mtime`, `size`, `mime`,
- `md_path` (Markdown-Cache), Seiten-/Abschnittsbezug je Chunk (Docling liefert Seitenzahl und Überschriften-Hierarchie),
- Versionshistorie (bei geänderter Datei: neue Version, alte bleibt referenzierbar).

„Original öffnen“ in der App = Auslieferung der Originaldatei über `/doc/<id>/original` (aus dem lokalen Spiegel), bei PDFs direkt mit Sprung auf die Fundstelle (`#page=N`). Ist die Datei nicht mehr auffindbar, sucht der Scanner sie über den Hash an neuem Ort; sonst Status „Original fehlt“ + Benachrichtigung.

### 4.5 Datenhaltung (SQLite, eine Datei)
```
documents   (id, sha256, source_path, title, doc_type, doc_date, sender,
             summary, category_id, status, version, created_at, updated_at,
             kaas_release BOOLEAN)                    -- für KaaS freigegeben (Kap. 10)
chunks      (id, doc_id, ord, page, heading_path, text,
             content_type,  -- framework | case_study | exercise | sonstiges
             target_role,   -- C-Level | B-Level | alle
             difficulty,    -- einsteiger | fortgeschritten | experte
             flagged)       -- zu kurz / ohne Kontext (Qualitätskontrolle)
chunks_fts  FTS5 (text, title, tags)  tokenize='unicode61 remove_diacritics 2'
chunk_vec   sqlite-vec (embedding float[384])
categories  (id, name, parent_id, description)        -- Baumstruktur
tags / doc_tags
jobs        (id, doc_id, phase, status, attempts, error, started, finished)
events      (id, level, source, message, doc_id, ts)  -- Fehler/Info-Protokoll
settings    (key, value, updated_at)
```
Backup: nächtlich `sqlite3 .backup` + Markdown-Cache auf eine externe USB-Platte bzw. ein NAS (bewusst nicht nach iCloud, damit der iCloud-Zugang nie schreibend genutzt wird).

### 4.6 Suche (A6)
- **Hybrid-Suche:** BM25 aus FTS5 (exakte Begriffe, Aktenzeichen, Rechnungsnummern) + Vektor-Suche (Bedeutung) → Zusammenführung per **Reciprocal Rank Fusion**.
- Filter/Facetten: Kategorie, Dokumenttyp, Jahr, Ordner, Dateityp, Tags, Status.
- Trefferanzeige mit hervorgehobenem Textausschnitt, Seitenzahl, Kategorie, Button „Original öffnen“.
- Antwortzeit-Ziel: < 1 s bei 50.000 Dokumenten (FTS5 + sqlite-vec schaffen das auf dieser Hardware).

### 4.7 Eingabemaske „Einstellungen“ (A5)

| Bereich | Parameter |
|---|---|
| **Quellen** | Ablagepfad(e), Include/Exclude-Muster, Scan-Intervall, max. Dateigröße |
| **Konvertierung** | OCR an/aus, OCR-Sprache (deu/eng), Tabellenerkennung an/aus, max. Seiten, Timeout je Dokument |
| **Chunking** | Chunk-Größe (256/512/1024 Tokens), Überlappung, Mindestlänge (kürzere werden markiert), Trennung an Überschriften an/aus |
| **KI** | Modell-Datei, Kontextlänge, Temperatur, Kategorienliste, Zusammenfassung an/aus, Auto-Übernahme ab Konfidenz X |
| **Zeitplan** | Verarbeitungsfenster (z. B. 19:00–07:00), max. Dokumente pro Lauf, Pause bei Benutzeraktivität |
| **Benachrichtigung** | Kanäle (E-Mail/SMTP, ntfy-Push, Desktop), Ereignisse (Fehler, Lauf beendet, Original fehlt, Speicher knapp), Tageszusammenfassung |
| **Fehlerbehandlung** | Anzahl Wiederholungen, Wartezeit, Quarantäne nach n Fehlversuchen |
| **System** | Backup-Ziel, Log-Level, Aufbewahrung Logs |

Zusätzlich die Seite **„Status & Fehler“**: Warteschlange, laufender Job, Fortschritt, Fehlerliste mit Ursache (z. B. „passwortgeschütztes PDF“, „Timeout“, „OOM“), Buttons *Erneut versuchen* / *Ignorieren* / *Mit Fallback verarbeiten*.

### 4.8 Benachrichtigung & Fehler
- Zentraler `Notifier` mit Ereignis-Typen und Schweregrad; Kanäle per Einstellung.
- Bündelung (kein Mail-Sturm): Fehler sammeln → max. 1 Mail/Stunde + Tagesbericht.
- Health-Check: freier Speicher, freier Plattenplatz, iCloud-Sync erfolgreich (Anmeldung gültig), Alter des letzten Spiegelstands, Modell-Datei vorhanden → Warnung bei Problemen.

---

## 5. Technologie-Stack (Empfehlung)

| Schicht | Wahl | Begründung |
|---|---|---|
| OS | Linux Mint 22.3 (Cinnamon oder Xfce), zram aktiv (`zram-tools`) | LTS-Basis Ubuntu 24.04, Support bis 2029 |
| Sprache | Python 3.12 (Systemversion) in eigenem **venv** unter `/opt/dms` | Systempython ist per PEP 668 gesperrt, daher kein `pip install` global |
| Konvertierung | Docling, LibreOffice headless (nur .doc), pymupdf4llm (Fallback), Tesseract (`tesseract-ocr-deu`) | |
| Embeddings | multilingual-e5-small via `fastembed`/ONNX Runtime | ohne PyTorch zur Laufzeit, klein, deutschfähig |
| LLM | llama.cpp `llama-server` + Qwen2.5-3B-Instruct Q4_K_M | CPU-tauglich, JSON-Grammatik |
| DB / Suche | SQLite + FTS5 + sqlite-vec | 0 Zusatzdienste |
| Web | FastAPI + Jinja2 + HTMX + Pico.css | kein Node-Build, minimaler RAM |
| Jobs | eigener Worker mit SQLite-Jobtabelle, systemd-Services/-Timer | kein Redis/Celery |
| Benachrichtigung | SMTP, ntfy, notify-send | |
| Betrieb | 2 systemd-Units: `dms-web`, `dms-worker`; venv unter `/opt/dms` | |

---

## 6. Bewertete Alternativen

| Option | Pro | Contra | Urteil |
|---|---|---|---|
| **Paperless-ngx** (+ paperless-ai) | fertiges, ausgereiftes DMS, gute UI | übernimmt/verschiebt Dateien in eigenes Archiv (nicht „Ablage nur lesen“), Office-Dateien brauchen Tika + Gotenberg (Java, RAM-hungrig), Redis nötig, kein Docling | auch mit 8 GB lauffähig, passt aber nicht zur Anforderung (Ablage nur lesen, Docling, eigene Pipeline) |
| **Elasticsearch/OpenSearch + Ollama** | mächtige Suche | allein ES braucht ≥ 2 GB Heap | auf 8 GB möglich, aber unverhältnismäßig |
| **Meilisearch** statt FTS5 | sehr gute Tippfehler-Toleranz | zusätzlicher Dienst, ~200–500 MB | **sinnvolle Option** bei 8 GB, falls Tippfehler-Toleranz wichtig ist |
| **Ollama** statt llama.cpp | bequemer | eigener Daemon, etwas mehr Overhead | gleichwertig, llama.cpp schlanker |
| **Eigenentwicklung (dieser Plan)** | exakt passend, minimaler RAM, Originale unangetastet | Entwicklungsaufwand | ✅ **Empfehlung** |

---

## 7. Umsetzungsplan

| Phase | Inhalt | Ergebnis | Aufwand |
|---|---|---|---|
| **1 – Fundament** | lokaler Spiegel von iCloud Drive (Variante A oder B), Scanner, SQLite-Schema, Docling-Konvertierung DOCX/PDF/DOC, FTS5-Volltextsuche, minimale Web-Suche mit „Original öffnen“ | durchsuchbarer Altbestand | 1–2 Wochen |
| **2 – Bedienung** | Einstellungsmaske, Status-/Fehlerseite, Notifier (Mail/ntfy), Retry/Quarantäne, Backup | betriebsfähig | 1 Woche |
| **3 – KI** | Embeddings + Hybrid-Suche, Mini-LLM für Kategorie/Tags/Zusammenfassung, Bestätigungs-Workflow | semantische Suche, Auto-Kategorisierung | 1–2 Wochen |
| **4 – Ausbau** | OCR-Pfad, RAG-Fragefunktion mit Quellen, Versionierung, Benutzer-Login | Komfort | nach Bedarf |

**Pilot vorab (1–2 Tage):** 200 repräsentative Dokumente (inkl. schlechter Scans) durch Docling schicken, RAM und Dauer messen. Erwartung auf 8 GB / aktueller Mittelklasse-CPU: DOCX < 1 s, PDF mit Textlayer ca. 1–2 s pro Seite, Scan-PDF mit OCR ca. 3–6 s pro Seite, LLM-Metadaten (3B) ~15–40 s/Dokument. Für 10.000 Dokumente → Erstindexierung über einige Nächte bzw. ein Wochenende; danach nur Deltas.

---

## 8. Risiken & Gegenmaßnahmen

| Risiko | Gegenmaßnahme |
|---|---|
| Out-of-Memory bei großen PDFs | Unterprozess mit Speicherlimit, Seitenlimit, Fallback pymupdf4llm, zram |
| Gescannte PDFs ohne Text | automatische OCR (Tesseract), große Scans in Nachtfenster verschieben |
| Falsche LLM-Kategorien | nur Vorschläge, feste Kategorienliste, Bestätigung durch Benutzer, Few-Shot aus Korrekturen |
| iCloud / Internet nicht erreichbar, Anmeldung abgelaufen, Apple ändert Schnittstelle | Health-Check, Benachrichtigung; DMS arbeitet mit dem lokalen Spiegel weiter; Sync pausiert statt Löschungen zu melden |
| Massenlöschung durch fehlerhaften Sync (z. B. leere Liste bei abgelaufener Anmeldung) | `--max-delete`-Grenze, Lauf wird angehalten + Benachrichtigung |
| Datenschutz | vollständig lokal, keine Cloud-API, Web-App nur im LAN, optional Login |
| Lange Erstindexierung | Zeitfenster, Priorisierung (neueste Dokumente zuerst) |

---

## 9. Empfehlung

1. **Eigenentwicklung als schlanke Python-Anwendung** nach diesem Plan: Docling → Markdown → SQLite (FTS5 + sqlite-vec) → FastAPI/HTMX-Oberfläche. Originale bleiben read-only in der zentralen Ablage und sind über Pfad + Hash jederzeit eindeutig aufrufbar.
2. **Mini-LLM gezielt einsetzen:** Embedding-Modell (multilingual-e5-small) für die semantische Suche, Qwen2.5-3B (Q4) für Kategorisierung, Metadaten und Zusammenfassungen. Das LLM „speichert“ keine Dokumente; die Wiederauffindbarkeit kommt aus dem Index.
3. **Schwere Schritte nacheinander**, Erstindexierung nachts oder am Wochenende. Tagsüber laufen Suche, Oberfläche und kleine Deltas.
4. **Linux Mint 22.3 mit 8 GB + zram**: OCR und Tabellenerkennung standardmäßig an, 3B-Sprachmodell. Installation in einem Python-venv, Dienste als systemd-Units.
5. **Mit Phase 1 starten** (Volltextsuche über den Altbestand). Das liefert nach ca. 2 Wochen echten Nutzen. Die KI-Funktionen kommen in Phase 3 hinzu.

---

## 10. Einbindung in das KaaS-Konzept „Team P“

Die beiden beigefügten Dokumente beschreiben, was **mit** dem aufbereiteten Wissen geschehen soll:
- **„Team P KaaS – Konzeptübersicht“**: Coaching-Wissen wird erfasst, für jeden Klienten passende Methoden gefunden und daraus ein Trainingsplan-Entwurf erzeugt. Der Coach gibt ihn frei.
- **„Wissens-as-a-Service“**: Das Fachwissen wird als Produkt vermarktet. Kunden betreiben eine lokale LLM-Instanz und erhalten Wissens-Updates zentral per Push.

Das hier geplante DMS ist in beiden Konzepten die **Wissensquelle**: die *Coach Layer* plus *Knowledge Layer* bei Team P und der *lokale Rechner des Wissens-Providers* (Content Management + Build-Pipeline) im KaaS-Modell.

### 10.1 Zuordnung der Schichten

| Schicht (Team P) | Aufgabe | Wo umgesetzt |
|---|---|---|
| Coach Layer | Materialien hochladen und einlesen | **DMS**: Scanner + Docling (Kap. 4.1–4.2) |
| Knowledge Layer | Chunking, Embeddings, Metadaten, semantische Suche | **DMS**: SQLite + sqlite-vec, Export nach Qdrant (Kap. 10.4) |
| Intelligence Layer | Klientenprofil (Mem0) + Wissen → Trainingsplan (Claude) | **KaaS-Server**, nicht auf dem DMS-Rechner |
| Orchestration Layer | Workflow-Steuerung (LangGraph), Fallback-Suche, Quality Gate | KaaS-Server |
| Delivery Layer | Coach-Dashboard, Freigabe, Versand (Composio: E-Mail, Slack, Kalender) | KaaS-Server |

**Grundsatz:** Auf dem DMS-Rechner (8 GB) laufen nur Erfassung, Aufbereitung, Pflege und Suche. Klientenprofile, Planerstellung und Auslieferung laufen auf einem eigenen Server (Team P: „lokaler/VPS-Server, ca. 50–100 €/Monat“). Das hält den DMS-Rechner stabil und trennt Wissensdaten von personenbezogenen Klientendaten.

### 10.2 Erweiterungen am DMS aus den Konzepten

1. **Fachliches Metadaten-Schema** je Chunk (bereits in Kap. 4.5 ergänzt): `content_type` (Framework, Fallstudie, Übung), `target_role` (C-Level, B-Level), `difficulty`. Der Mini-LLM schlägt die Werte **mit Konfidenzwert** vor. Pflichtfelder müssen vor der Freigabe gesetzt sein.
2. **Chunk-Vorschau und Qualitätskontrolle** (aus dem Coach-Onboarding-Konzept):
   - Chunk-Karten mit markierter Überlappung,
   - Chunk-Größe und Überlappung per Regler,
   - problematische Chunks markieren oder entfernen,
   - Sammelbearbeitung der Metadaten für mehrere Chunks.
3. **Test-Abfrage und Lücken-Detektor:** Freitextsuche mit den Top-3-Treffern und Ähnlichkeitswerten. Zusätzlich eine Themenliste mit Ampel (gut / schwach / nicht abgedeckt), damit sichtbar wird, wo Material fehlt.
4. **Quellenangabe zu 100 %:** Jeder Treffer trägt `doc_id · chunk_id · Seite`. Das entspricht der Team-P-Anforderung „Diese Methode stammt aus Dokument XY, Seite 23“ und ist zugleich der Rückweg zum Original (Kap. 4.4).
5. **Freigabe für KaaS:** Pro Dokument das Merkmal `kaas_release`. Nur freigegebene Dokumente werden exportiert. So entscheidet der Wissens-Eigentümer, welche Materialien das System nutzen darf (Team P: „Sie entscheiden, welche Materialien das System nutzen darf“).
6. **Versionierte Wissens-Releases:** Ein Export-Lauf erzeugt ein Paket mit Version (Datum), SHA-256-Prüfsumme und nur den Änderungen (neu / geändert / gelöscht). Das passt direkt zur Update-API des KaaS-Konzepts (`POST /api/v1/knowledge/update`).

### 10.3 Datenfluss DMS → KaaS

```
 Zentrale Ablage ─► DMS (8 GB, lokal)                    KaaS-Server / Kunden-Instanzen
                    Docling → Chunks → Metadaten
                    → Embeddings (e5-small)
                    → Prüfung & Freigabe (Mensch)
                    → Release-Paket (Version, SHA-256,  ──HTTPS/TLS──►  Sync-API ─► Qdrant (zentral)
                      nur freigegebene Chunks)                              │
                                                                            ▼
                                                         Kunden-Sync-Agent ─► lokale Vektor-DB + LLM
                                                         Team-P-Agent ─► Mem0 + Claude ─► Coach-Freigabe ─► Klient
```

Auslösung: manuell per Knopf „Release erstellen“ in der Einstellungsmaske, oder zeitgesteuert nach dem nächtlichen Verarbeitungslauf. Ergebnis und Fehler laufen über den vorhandenen Notifier (Kap. 4.8).

### 10.4 Technische Abstimmung – wichtige Hinweise

| Punkt | Hinweis | Empfehlung |
|---|---|---|
| **Gleiches Embedding-Modell überall** | Vektoren sind nur mit dem Modell vergleichbar, das sie erzeugt hat. Die Suchanfrage beim Kunden muss mit **demselben** Modell eingebettet werden. Die Konzepte nennen unterschiedliche Modelle (OpenAI, Cohere, Nomic, Ollama). | Ein Modell festlegen und im Release-Paket mitschreiben (Name + Version + Dimension). Empfehlung: `multilingual-e5-small` (lokal, deutschfähig, auch beim Kunden ohne GPU lauffähig). Wechsel = vollständige Neuberechnung. |
| **„Nur Vektoren, kein Original“** | Das KaaS-Konzept speichert beim Kunden neben dem Vektor auch den **Chunk-Text** (sonst kann das LLM nicht antworten). Es wird also lesbarer Wissenstext übertragen, nicht nur „Zahlen-Arrays“. Zudem lassen sich Embeddings teilweise in Text zurückrechnen. | Aussage in Kundenunterlagen korrigieren: „Originaldateien verlassen den Rechner nie. Übertragen werden freigegebene Textabschnitte und deren Vektoren, verschlüsselt.“ Verschlüsselung (TLS + AES-256 at rest) wie im Konzept beibehalten. |
| **Original wieder aufrufbar** vs. „Original verworfen“ | Im Klientenportal-Konzept werden **Klienten-Uploads** nach der Verarbeitung verworfen. Das ist richtig für Klientendaten (Datenschutz). | Zwei getrennte Regeln: **Wissensdokumente** bleiben als Original in der Ablage und sind über Pfad + Hash aufrufbar. **Klientendokumente** (CV usw.) werden nie im DMS abgelegt, sondern nur transient auf dem KaaS-Server verarbeitet. |
| **Vektor-DB** | Konzepte: Qdrant (zentral), ChromaDB/Qdrant (Kunde). DMS: sqlite-vec. | Lokal sqlite-vec behalten (RAM). Exporter schreibt im Qdrant-Format (Collection `coaching_methods`, `case_studies`, `exercises` bzw. Payload-Feld `content_type`). |
| **Claude API** | Team P nutzt Claude für die Planerstellung. Laut Konzept nur mit anonymisierten Anfragen. | Bleibt auf dem KaaS-Server. Das DMS sendet nichts an externe Dienste. Das Mini-LLM im DMS dient nur der Metadaten-Vorbereitung. |
| **Composio / WhatsApp / Slack** | Auslieferungskanäle von Team P | Nicht Teil des DMS. Der DMS-Notifier (E-Mail/ntfy) bleibt für Betriebsmeldungen. |

### 10.5 Ergänzung des Umsetzungsplans

| Phase | Inhalt | Bezug |
|---|---|---|
| **5 – KaaS-Anbindung** | Metadaten-Schema (content_type, target_role, difficulty), Chunk-Vorschau, Lücken-Detektor, `kaas_release`, versionierter Release-Export mit Prüfsumme, Push an Sync-API | Team-P-Phase 1 „Knowledge Base“ / KaaS-Woche 1 |
| **6 – Betrieb im Verbund** | Rückmeldung aus dem Coach-Review (welche Quellen wurden genutzt oder verworfen) zurück ins DMS → Qualitätswerte je Chunk | Team P „System lernt aus Korrekturen“ |

Die Team-P-Erfolgskriterien lassen sich direkt als Abnahmetest für das DMS übernehmen:
- Die Test-Abfrage „CEO Empathie“ liefert relevante Methoden aus den eigenen Dokumenten, mit Quelle und Seite.
- Für 5–10 Kerndokumente (50–100 Seiten) sind Aufbereitung, Metadaten-Prüfung und Release in einem Arbeitstag möglich.

### 10.6 Ergänzte Empfehlung

6. **Das DMS als „Wissens-Werkbank“ für Team P/KaaS auslegen:** erfassen, aufbereiten, prüfen, freigeben, versioniert ausliefern. Die rechenintensiven und personenbezogenen Teile (Klientenprofile, Claude, Workflow, Auslieferung) gehören auf einen separaten Server, nicht auf den DMS-Rechner.
7. **Vor dem Start festlegen:** ein gemeinsames Embedding-Modell für DMS, zentrale Qdrant-Instanz und Kunden-Instanzen, sowie das Metadaten-Schema. Beides nachträglich zu ändern bedeutet eine komplette Neuindexierung bei allen Kunden.
8. **Datenschutz-Aussage präzisieren:** Originale bleiben beim Wissens-Eigentümer. Übertragen werden nur freigegebene Textabschnitte samt Vektoren. Klientendaten berühren das DMS nicht.
