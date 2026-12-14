# Architektur-Blueprint: AzubiAce

Dieses Dokument beschreibt den technischen Zielaufbau des Konzepts **AzubiAce** auf Basis der bisherigen Entwürfe für eine lokal betriebene Lern- und Quiz-Anwendung.

## 1. Architektonische Leitgedanken

- **Local-First & Zero-Cloud-Pflicht:** Die Inferenz läuft gegen einen lokalen Ollama-Knoten (`http://localhost:11434`), die Datenhaltung erfolgt lokal auf dem Endgerät.
- **Trennung der Verantwortlichkeiten (Separation of Concerns):** Benutzeroberfläche, Persistenz, Quiz-Engine und Agenten-Prüflogik sind in getrennte Schichten/Pakete gegliedert.
- **Deterministische Weiterverarbeitung:** LLM-Ausgaben werden in strukturierte Datenmodelle überführt, bevor sie in der UI gerendert oder in der Historie abgelegt werden.

## 2. Schichten & Komponenten

### 2.1 Daten- & Persistenzschicht (`data`)
Verantwortlich für Stammdaten, Lernfortschritt und Anti-Duplikations-Historie:
- **Hierarchische Entitäten:** `Beruf`, `Lehrjahr` (1–3) und `Lernfeld` als Filter- und Zuordnungsstruktur.
- **Fragen- & Antwortmodelle:** Strukturierte Repräsentation von Quizfragen, Antwortoptionen, Lösungen, Erklärungen und Lernfeld-Bezug.
- **Historien-Speicher (z. B. Room / SQLite):** Hält bereits generierte oder beantwortete Fragen bzw. Themen-Signaturen lokal vor, um Wiederholungen zu erkennen und Statistiken pro Lernfeld zu berechnen.
- **Knoten-Konfiguration:** Lokale Speicherung von Endpunkt-Parametern (z. B. `ollamaBaseUrl` und Modellname).

### 2.2 Agenten-Schicht (`agents`)
Agieren als Prüf- und Steuerungsinstanz rund um die Aufgabenerstellung:
- **Curriculum / Lernfeld-Guardian:** Stellt sicher, dass Aufgabenstellung, Schwierigkeitsgrad und Fachbezug zum gewählten Beruf, Lehrjahr und Lernfeld passen.
- **Deduplication Guardian:** Liest vorhandene Einträge aus der lokalen Fragenhistorie aus, verdichtet sie zu Ausschlusskriterien und ergänzt den Prompt um explizite Negativ-Constraints (*keine Wiederholung bereits gestellter Fragen oder identischer Aufgabenmuster*).

### 2.3 Quiz-Engine (`engine` — z. B. `HybridQuizEngine`)
Steuert die Kommunikation mit dem lokalen Sprachmodell:
- **Asynchrone Ausführung:** Führt Netzwerkanfragen an den lokalen Ollama-Endpunkt (`/api/generate`) nicht-blockierend im Hintergrund aus (z. B. über Coroutines / `Dispatchers.IO`).
- **Prompt-Komposition:** Führt *Beruf*, *Lehrjahr*, *Lernfeld*, fachliche Vorgaben und Anti-Duplikations-Hinweise zu einem strukturierten Prompt zusammen.
- **Response-Parsing:** Validiert und parst die Modell-Antwort (bevorzugt im JSON-Format) in typisierte Quiz-Objekte und fängt fehlerhafte oder unvollständige Ausgaben sauber ab.

### 2.4 Benutzeroberfläche (`ui`)
Bietet den Nutzerfluss über Jetpack Compose und Material Design:
- **Dashboard:** Übersicht über Lernfortschritt, letzte Auswahl und Schnellstart.
- **Training Setup:** Geführte Auswahl von *Beruf*, *Lehrjahr* und *Lernfeld*.
- **Quiz & Training Center:** Interaktive Bearbeitung generierter Fragen mit Rückmeldung und Fortschrittsaktualisierung.
- **Fortschritt & Statistik:** Auswertung bearbeiteter Fragen und Erfolgsquoten je Lernfeld.
- **Einstellungen:** Pflege des lokalen Ollama-Endpunkts und Modell-Parameters.

## 3. Datenfluss im Überblick

```text
[UI: Beruf, Lehrjahr, Lernfeld]
            │
            ▼
[Agents: Lernfeld-Check & Historien-Abgleich]
            │  (Prompt + Negativ-Constraints gegen Wiederholungen)
            ▼
[HybridQuizEngine -> Lokales Ollama (/api/generate)]
            │  (JSON-Antwort)
            ▼
[Parser & Validierung -> Quiz-Modell]
            │
            ├──► [UI: Frage anzeigen & auswerten]
            └──► [Lokale DB: Historie & Lernfeld-Statistik aktualisieren]
```

## 4. Ordnerstruktur als Textbaum

```text
azubiace-blueprint/
├── README.md
├── ARCHITECTURE.md
├── LICENSE
├── .gitignore
└── src/
    └── com/
        └── coresystems/
            └── azubiace/
                ├── data/
                │   ├── models/            # TODO: Modelle für Beruf, Lehrjahr, Lernfeld & Quizfrage
                │   ├── local/             # TODO: Lokale Datenbank (Room/SQLite), DAOs & Fragenhistorie
                │   └── repository/        # TODO: Repository für Lehrplan-Daten, Statistik & Settings
                ├── agents/
                │   ├── curriculum/        # TODO: Agenten-Logik für Lernfeld- & Lehrjahr-Abgleich
                │   └── deduplication/     # TODO: Anti-Wiederholungs-Agent & Prompt-Negativvorgaben
                ├── engine/
                │   ├── ollama/            # TODO: Lokaler Ollama-Client (z. B. /api/generate)
                │   └── quiz/              # TODO: HybridQuizEngine & JSON-Response-Parser
                └── ui/
                    ├── theme/             # TODO: Compose Material Theme, Farben, Typografie
                    ├── screens/           # TODO: Dashboard, Setup, Quiz Center, Statistik, Settings
                    └── components/        # TODO: Wiederverwendbare UI-Bausteine
