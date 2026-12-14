# AzubiAce — Local-First Vocational Training & Quiz Engine (Concept Blueprint)

> **Status:** Open Concept / Looking for Maintainers — Dieses Repository stellt den Architektur-Blueprint und Konzept-Seed für eine lokal betriebene Lern- und Prüfungsplattform für Auszubildende bereit. Es handelt sich nicht um ein aktiv weitergeführtes Kernprodukt von CoreSystems; Entwickler dürfen das Konzept frei aufgreifen, ausbauen und unter eigenem Namen weiterführen.

## Vision & Problem

Viele Lern- und Quiz-Anwendungen im Bildungsumfeld setzen auf Cloud-Abos, zentrale Server, externe KI-APIs oder undurchsichtige Nutzer-Telemetrie. Für Auszubildende, Berufsschulen und lokale Lernumgebungen entstehen dadurch wiederkehrende Kosten, Latenzabhängigkeiten sowie Datenschutz- und Kontrollverluste über Lernstände und generierte Inhalte.

**AzubiAce** verfolgt einen Gegenentwurf: ein **strikt lokal ausgeführtes System**, das Lerninhalte entlang der Struktur *Beruf → Lehrjahr → Lernfeld* aufbereitet, Quizfragen über eine lokale LLM-Instanz erzeugt und durch eine Agenten-Schicht prüft, damit Aufgaben fachlich passend bleiben und sich nicht wiederholen.

## Kern-Funktionen

- **Hierarchische Ausbildungsstruktur:** Auswahl und Filterung nach *Beruf*, *Lehrjahr* (z. B. 1. bis 3. Lehrjahr) und zugehörigen *Lernfeldern* des Rahmenlehrplans.
- **Lokale KI-Quiz-Generierung (`HybridQuizEngine`):** Erzeugung kontextbezogener Aufgaben über ein lokales GGUF-Modell oder lokalen Ollama-Endpunkt (Standard: `http://localhost:11434`, Modell: `qwen2.5:3b /1,5b oder gemma`) ohne Zwang zu externen Cloud-Diensten.
- **Agenten-Schicht (`Pedagogical & Anti-Duplication Guardian`):**
  - *Curriculum-Abgleich:* Prüft Fragen und Prompts gegen den Kontext des gewählten Lernfelds und Lehrjahrs.
  - *Deduplizierung:* Gleicht geplante/generierte Fragen gegen eine lokale Historie ab und injiziert explizite Negativ-Vorgaben in den Prompt, um Wiederholungen zu vermeiden.
- **Lokale Persistenz & Fortschrittstracking:** Speicherung von Ausbildungsmetadaten, Fragenhistorie, Erfolgsquoten pro Lernfeld und Knoten-Konfiguration lokal auf dem Gerät.
- **UI-Anbindung:** Ausgelegt auf native Android-Oberflächen mit Jetpack Compose / Material Design sowie als Referenz für alternative Clients.

## Technische Architektur & Datenfluss

1. **Auswahl & Kontextbildung:** Der Nutzer wählt *Beruf*, *Lehrjahr* und *Lernfeld*. Die Komponente bündelt diese Parameter zusammen mit relevanten Historien-Einträgen.
2. **Agenten-Prüfung & Prompt-Steuerung:** Die Agenten-Schicht validiert die Zielvorgaben und ergänzt den Prompt um bereits gestellte Themen/Fragen, um Duplikate zu unterdrücken.
3. **Lokale Inferenz:** Die Engine sendet den strukturierten Prompt asynchron an den lokalen Ollama-Server (`/api/generate`) und parst die Antwort in ein festes Quiz-Datenformat.
4. **Lokale Speicherung:** Ergebnisse, Beantwortungen und Lernstatistiken verbleiben lokal in der Datenbank.

Details zum Aufbau und zu den Schnittstellen finden sich in [ARCHITECTURE.md](./ARCHITECTURE.md).

## Leitplanken & Prinzipien

- **100 % lokal ausführbar:** Keine verpflichtende Cloud-Anbindung und keine versteckten externen API-Aufrufe.
- **Keine Cloud-Telemetrie:** Keine Nutzungs- oder Lern-Telemetrie an externe Server.
- **Transparenz & Nachvollziehbarkeit:** Klare Trennung zwischen UI, Datenmodell, Engine-Logik und Agenten-Regeln.
- **Offene Weiternutzung:** Freie Weiterentwicklung, Forking und eigenständige Produktführung unter der MIT-Lizenz.

## Status: Open Concept / Looking for Maintainers

Dieses Blueprint-Paket ist als **offenes Konzept und Startpunkt** veröffentlicht. Aktive Weiterentwicklung, Packaging, Testabdeckung und Release-Pflege sind offen für Maintainer oder Teams, die das Konzept übernehmen möchten.

## Credits & Ursprung

Ursprünglicher Konzept-Seed und Architektur-Impuls von **Kevin Albrecht / CoreSystems**.
