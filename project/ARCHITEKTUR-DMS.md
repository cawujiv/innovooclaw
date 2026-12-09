# Architekturplan: Schlankes Dokumentenmanagementsystem (DMS) mit Docling + Mini-LLM

**Zielplattform:** Linux Mint, 4 GB RAM, lokaler Betrieb (keine Cloud)
**Stand:** 09.12.2026

---

## 1. Anforderungen (zusammengefasst)

| # | Anforderung | Umsetzung |
|---|---|---|
| A1 | Zentrale Dateiablage / Ordner auslesen (NAS/SMB-Share oder lokaler Ordner) | Read-only-Mount + periodischer Scanner |
| A2 | Altbestand: `.doc`, `.docx`, `.pdf` | LibreOffice (nur `.doc` → `.docx`), danach Docling |
| A3 | Konvertierung nach Markdown via **Docling** | Docling, ressourcenschonend konfiguriert |
| A4 | Verarbeitung durch ein **Mini-LLM**, Original muss später wieder aufrufbar sein | Klein-LLM für Metadaten/Kategorien + Embeddings; jeder Datensatz verweist per Pfad + SHA-256 auf das Original |
| A5 | Eingabemaske für Parameter, Benachrichtigungen, Fehler | Web-Oberfläche „Einstellungen“ + „Verarbeitungsstatus/Fehler“ |
| A6 | Anwendung mit Volltextsuche, Kategorisierung, Metadaten | Web-App mit Hybrid-Suche (Volltext + semantisch), Kategorien, Tags, Vorschau |

---

## 2. Kernaussage zur Hardware (4 GB RAM)

4 GB sind **machbar, aber knapp**. Das Design folgt deshalb drei Regeln:

1. **Nie zwei schwere Komponenten gleichzeitig im RAM.** Docling, Embedding-Modell und LLM laufen nacheinander (Batch-Phasen), nicht parallel.
2. **Keine Server-Schwergewichte.** Kein Elasticsearch, kein PostgreSQL, kein Redis, kein Java (Tika). Stattdessen **SQLite** (FTS5 + sqlite-vec) – eine Datei, praktisch kein RAM-Overhead.
3. **Der Abfragebetrieb (Suche) ist leicht**, die Indexierung ist schwer. Die Indexierung läuft nachts/in Leerlaufzeiten.

### RAM-Budget (Richtwerte)

| Komponente | RAM | Wann aktiv |
|---|---|---|
| Linux Mint **Xfce** (statt Cinnamon) | ~0,8–1,0 GB | immer |
| Web-App (FastAPI) + SQLite | ~0,15 GB | immer |
| Docling – DOCX | ~0,2 GB | Phase 1 |
| Docling – PDF mit Layout-Modell, ohne OCR | ~1,2–1,8 GB | Phase 1 |
| Embedding-Modell (multilingual-e5-small, ONNX/CPU) | ~0,3–0,5 GB | Phase 2 + bei jeder Suche (klein) |
| Mini-LLM Qwen2.5-1.5B-Instruct Q4_K_M (llama.cpp) | ~1,2–1,5 GB | Phase 3 |
| **zram-Swap** (2 GB komprimiert) | Puffer | Absicherung |

➡ **Starke Empfehlung:** RAM auf **8 GB** aufrüsten (Kosten ca. 20–40 €). Das halbiert die Verarbeitungszeit, ermöglicht OCR für gescannte PDFs und ein 3B-Modell. Die Architektur funktioniert aber auch mit 4 GB.

---

## 3. Architekturübersicht

```
 ┌───────────────────────────────┐
 │ Zentrale Dateiablage (NAS/SMB)│   read-only gemountet (/mnt/ablage)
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

### 4.1 Anbindung der zentralen Ablage
- Mount per **CIFS/SMB read-only** (`/etc/fstab`, `ro,credentials=…`). Originale werden **nie verändert**.
- **Polling-Scan** (z. B. alle 15 min, konfigurierbar) statt inotify – inotify funktioniert auf Netzlaufwerken nicht zuverlässig.
- Änderungserkennung zweistufig: zuerst `mtime + Größe` (billig), nur bei Abweichung SHA-256 (teuer).
- **Verschiebe-Erkennung:** gleicher Hash, neuer Pfad → nur Pfad aktualisieren, keine Neuverarbeitung.
- Include/Exclude-Muster (z. B. `~$*.docx`, `Thumbs.db`, Ordner `Archiv_alt/`).

### 4.2 Konvertierung (Docling)
- **`.docx`** → Docling `DocxBackend` (rein parserbasiert, kein ML-Modell, schnell, wenig RAM).
- **`.doc`** (altes Word) → wird von Docling **nicht** unterstützt → vorher `soffice --headless --convert-to docx` in temporäres Verzeichnis.
- **`.pdf`** → Docling PDF-Pipeline mit:
  - `do_ocr = False` standardmäßig (PDFs mit Textlayer),
  - automatische Erkennung „kein Textlayer“ → Dokument in Warteschlange **„OCR erforderlich“**; OCR mit **Tesseract** (deutlich sparsamer als EasyOCR), nur wenn in Einstellungen aktiviert,
  - `do_table_structure` konfigurierbar (kostet RAM/Zeit),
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
- **Modell-Empfehlung 4 GB:** `Qwen2.5-1.5B-Instruct` **Q4_K_M** (~1 GB Datei), gute Deutsch-Leistung für Klassifikation/Extraktion.
  Alternative bei 8 GB: `Qwen2.5-3B-Instruct` oder `Llama-3.2-3B-Instruct` Q4.
- Eingabe ans LLM: nur die **ersten ~1.500 Tokens** + Dateiname + Ordnerpfad (Ordnerstruktur enthält oft schon Kategorie-Information) → schnell und speicherschonend.
- LLM-Ergebnisse sind **Vorschläge** (Status „vorgeschlagen“), die in der App bestätigt oder korrigiert werden können. Korrekturen fließen als Few-Shot-Beispiele in künftige Prompts.

### 4.4 Rückverknüpfung zum Original (A4)
Jeder Datensatz enthält:
- `doc_id` (UUID), `sha256`, `source_path` (aktueller Pfad in der Ablage), `source_mtime`, `size`, `mime`,
- `md_path` (Markdown-Cache), Seiten-/Abschnittsbezug je Chunk (Docling liefert Seitenzahl und Überschriften-Hierarchie),
- Versionshistorie (bei geänderter Datei: neue Version, alte bleibt referenzierbar).

„Original öffnen“ in der App = Auslieferung der Originaldatei über `/doc/<id>/original` (gestreamt vom Mount), bei PDFs direkt mit Sprung auf die Fundstelle (`#page=N`). Ist die Datei nicht mehr auffindbar, versucht der Scanner, sie per Hash an neuem Ort zu finden; sonst Status „Original fehlt“ + Benachrichtigung.

### 4.5 Datenhaltung (SQLite, eine Datei)
```
documents   (id, sha256, source_path, title, doc_type, doc_date, sender,
             summary, category_id, status, version, created_at, updated_at)
chunks      (id, doc_id, ord, page, heading_path, text)
chunks_fts  FTS5 (text, title, tags)  tokenize='unicode61 remove_diacritics 2'
chunk_vec   sqlite-vec (embedding float[384])
categories  (id, name, parent_id, description)        -- Baumstruktur
tags / doc_tags
jobs        (id, doc_id, phase, status, attempts, error, started, finished)
events      (id, level, source, message, doc_id, ts)  -- Fehler/Info-Protokoll
settings    (key, value, updated_at)
```
Backup: nächtlich `sqlite3 .backup` + Markdown-Cache per `rsync` auf die NAS.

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
| **KI** | Modell-Datei, Kontextlänge, Temperatur, Kategorienliste, Zusammenfassung an/aus, Auto-Übernahme ab Konfidenz X |
| **Zeitplan** | Verarbeitungsfenster (z. B. 19:00–07:00), max. Dokumente pro Lauf, Pause bei Benutzeraktivität |
| **Benachrichtigung** | Kanäle (E-Mail/SMTP, ntfy-Push, Desktop), Ereignisse (Fehler, Lauf beendet, Original fehlt, Speicher knapp), Tageszusammenfassung |
| **Fehlerbehandlung** | Anzahl Wiederholungen, Wartezeit, Quarantäne nach n Fehlversuchen |
| **System** | Backup-Ziel, Log-Level, Aufbewahrung Logs |

Zusätzlich die Seite **„Status & Fehler“**: Warteschlange, laufender Job, Fortschritt, Fehlerliste mit Ursache (z. B. „passwortgeschütztes PDF“, „Timeout“, „OOM“), Buttons *Erneut versuchen* / *Ignorieren* / *Mit Fallback verarbeiten*.

### 4.8 Benachrichtigung & Fehler
- Zentraler `Notifier` mit Ereignis-Typen und Schweregrad; Kanäle per Einstellung.
- Bündelung (kein Mail-Sturm): Fehler sammeln → max. 1 Mail/Stunde + Tagesbericht.
- Health-Check: freier Speicher, freier Plattenplatz, Mount erreichbar, Modell-Datei vorhanden → Warnung bei Problemen.

---

## 5. Technologie-Stack (Empfehlung)

| Schicht | Wahl | Begründung |
|---|---|---|
| OS | Linux Mint **Xfce** Edition, zram aktiv | spart ~300–400 MB ggü. Cinnamon |
| Sprache | Python 3.11+ | Docling, llama-cpp, ONNX nativ |
| Konvertierung | Docling, LibreOffice headless (nur .doc), pymupdf4llm (Fallback), Tesseract (optional) | |
| Embeddings | multilingual-e5-small via `fastembed`/ONNX Runtime | ohne PyTorch zur Laufzeit, klein, deutschfähig |
| LLM | llama.cpp `llama-server` + Qwen2.5-1.5B-Instruct Q4_K_M | CPU-tauglich, JSON-Grammatik |
| DB / Suche | SQLite + FTS5 + sqlite-vec | 0 Zusatzdienste |
| Web | FastAPI + Jinja2 + HTMX + Pico.css | kein Node-Build, minimaler RAM |
| Jobs | eigener Worker mit SQLite-Jobtabelle, systemd-Services/-Timer | kein Redis/Celery |
| Benachrichtigung | SMTP, ntfy, notify-send | |
| Betrieb | 2 systemd-Units: `dms-web`, `dms-worker`; venv unter `/opt/dms` | |

---

## 6. Bewertete Alternativen

| Option | Pro | Contra | Urteil |
|---|---|---|---|
| **Paperless-ngx** (+ paperless-ai) | fertiges, ausgereiftes DMS, gute UI | übernimmt/verschiebt Dateien in eigenes Archiv (nicht „Ablage nur lesen“), Office-Dateien brauchen Tika + Gotenberg (Java, RAM-hungrig), Redis nötig, kein Docling | auf 4 GB mit Office-Altbestand zu schwer, passt nicht zur Anforderung |
| **Elasticsearch/OpenSearch + Ollama** | mächtige Suche | allein ES braucht ≥ 2 GB Heap | ungeeignet für 4 GB |
| **Meilisearch** statt FTS5 | sehr gute Tippfehler-Toleranz | zusätzlicher Dienst, ~200–500 MB | optional ab 8 GB |
| **Ollama** statt llama.cpp | bequemer | eigener Daemon, etwas mehr Overhead | gleichwertig, llama.cpp schlanker |
| **Eigenentwicklung (dieser Plan)** | exakt passend, minimaler RAM, Originale unangetastet | Entwicklungsaufwand | ✅ **Empfehlung** |

---

## 7. Umsetzungsplan

| Phase | Inhalt | Ergebnis | Aufwand |
|---|---|---|---|
| **1 – Fundament** | Mount, Scanner, SQLite-Schema, Docling-Konvertierung DOCX/PDF/DOC, FTS5-Volltextsuche, minimale Web-Suche mit „Original öffnen“ | durchsuchbarer Altbestand | 1–2 Wochen |
| **2 – Bedienung** | Einstellungsmaske, Status-/Fehlerseite, Notifier (Mail/ntfy), Retry/Quarantäne, Backup | betriebsfähig | 1 Woche |
| **3 – KI** | Embeddings + Hybrid-Suche, Mini-LLM für Kategorie/Tags/Zusammenfassung, Bestätigungs-Workflow | semantische Suche, Auto-Kategorisierung | 1–2 Wochen |
| **4 – Ausbau** | OCR-Pfad, RAG-Fragefunktion mit Quellen, Versionierung, Benutzer-Login | Komfort | nach Bedarf |

**Pilot vorab (1–2 Tage):** 200 repräsentative Dokumente (inkl. schlechter Scans) durch Docling schicken, RAM und Dauer messen. Erwartung auf 4 GB/älterer CPU: DOCX < 1 s, PDF mit Textlayer ca. 1–3 s pro Seite, LLM-Metadaten ~10–30 s/Dokument. Für 10.000 Dokumente → Erstindexierung über einige Nächte; danach nur Deltas.

---

## 8. Risiken & Gegenmaßnahmen

| Risiko | Gegenmaßnahme |
|---|---|
| Out-of-Memory bei großen PDFs | Unterprozess mit Speicherlimit, Seitenlimit, Fallback pymupdf4llm, zram |
| Gescannte PDFs ohne Text | Erkennung + separate OCR-Warteschlange (Tesseract), nachts |
| Falsche LLM-Kategorien | nur Vorschläge, feste Kategorienliste, Bestätigung durch Benutzer, Few-Shot aus Korrekturen |
| Netzlaufwerk nicht erreichbar | Health-Check, Benachrichtigung, Scan pausiert statt Löschungen zu melden |
| Datenschutz | vollständig lokal, keine Cloud-API, Web-App nur im LAN, optional Login |
| Lange Erstindexierung | Zeitfenster, Priorisierung (neueste Dokumente zuerst) |

---

## 9. Empfehlung

1. **Eigenentwicklung als schlanke Python-Anwendung** nach diesem Plan: Docling → Markdown → SQLite (FTS5 + sqlite-vec) → FastAPI/HTMX-Oberfläche. Originale bleiben read-only in der zentralen Ablage und sind über Pfad + Hash jederzeit eindeutig aufrufbar.
2. **Mini-LLM gezielt einsetzen:** Embedding-Modell (multilingual-e5-small) für die semantische Suche, Qwen2.5-1.5B (Q4) nur für Kategorisierung und Metadaten. Das LLM „speichert“ keine Dokumente; die Wiederauffindbarkeit kommt aus dem Index.
3. **Strikt sequenzielle Verarbeitung** in einem Nachtfenster, damit 4 GB reichen. Am Tag laufen nur Suche und Oberfläche.
4. **Linux Mint Xfce + zram** verwenden und **RAM auf 8 GB aufrüsten**. Das ist die mit Abstand wirksamste Einzelmaßnahme.
5. **Mit Phase 1 starten** (Volltextsuche über den Altbestand). Das liefert nach ca. 2 Wochen echten Nutzen. Die KI-Funktionen kommen in Phase 3 hinzu.
