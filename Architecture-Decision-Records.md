# Architekturentscheidungen (ADRs) – LLM-basierte Browserextension

## Übersicht

| ADR-Nr. | Thema                                | Mögliche Optionen                                                                 |
|--------|--------------------------------------|------------------------------------------------------------------------------------|
| ADR-01 | Auswahlmechanismus für DOM-Elemente  | Custom DOM-Inspector, `querySelector`, browserseitiger Select-Modus              |
| ADR-02 | Kommunikation mit LLM                | REST API (OpenAI), lokales LLM, In-Browser-LLM                                   |
| ADR-03 | Übergabe zusätzlicher JS-Informationen | Manuell durch Nutzer, automatische Extraktion, DOM-Snapshot                     |
| ADR-04 | Ausgabeformat                        | HTML/CSS, Web Components, JSX, konfigurierbar im UI                              |
| ADR-05 | UI-Integration                       | Extension Popup, Seitenpanel, Developer Tools Panel                              |
| ADR-06 | Speichern/Exportieren des Codes      | Zwischenablage, Download, lokale Speicherung                                     |
| ADR-07 | Fehlerbehandlung & Rückgabe          | UI-Feedback, Retry-Option, Diff-Vergleich                                        |

---

## ADR-01: Auswahlmechanismus für DOM-Elemente

### Optionen
- Custom DOM-Inspector mit Overlay
- Verwendung von `document.querySelector`
- Content Script mit visuellem Select-Modus

### Vorteile / Nachteile
- **Custom Inspector:** visuell präzise – aber komplexer Aufbau
- **querySelector:** einfach, aber nicht nutzerfreundlich
- **Select-Modus:** UX-optimiert – benötigt aber mehr Berechtigungen

### Empfehlung
**Content Script mit visuellem Select-Modus** für intuitive DOM-Auswahl direkt auf der Seite.

---

## ADR-02: Kommunikation mit LLM

### Optionen
- REST API (z. B. OpenAI GPT-4)
- Lokale LLMs (z. B. Ollama)
- In-Browser-LLMs

### Vorteile / Nachteile
- **REST API:** hohe Qualität, schnell – aber kostenpflichtig und extern
- **Lokale LLMs:** datenschutzfreundlich – aber ressourcenintensiv
- **Browser-LLM:** experimentell – aber lokal und unabhängig

### Empfehlung
**REST API (z. B. OpenAI)** für stabile und leistungsstarke Integration im Prototyp.

---

## ADR-03: Übergabe zusätzlicher JS-Informationen

### Optionen
- Manuelle Eingabe durch Nutzer
- Automatische Extraktion von Event-Listenern
- DOM-Snapshot mit Verhalten

### Vorteile / Nachteile
- **Manuell:** zuverlässig – aber aufwendig
- **Automatisch:** komfortabel – aber fehleranfällig
- **DOM-Snapshot:** umfangreich – aber tokenintensiv

### Empfehlung
**Manuelle Übergabe**, ggf. ergänzt durch einfache Heuristik-basierte Extraktion im Prototyp.

---

## ADR-04: Ausgabeformat

### Optionen
- HTML + CSS
- Web Components (Shadow DOM)
- JSX für Frameworks
- UI-basierte Formatwahl

### Vorteile / Nachteile
- **HTML/CSS:** direkt einsetzbar – aber keine Logik
- **Web Components:** modular – aber komplexer
- **JSX:** frameworknah – aber nicht allgemein nutzbar

### Empfehlung
**HTML/CSS als Default**, optionale Web Component-Ausgabe für Fortgeschrittene.

---

## ADR-05: UI-Integration

### Optionen
- Extension-Popup
- Seitenpanel
- Developer Tools Panel

### Vorteile / Nachteile
- **Popup:** leicht zugänglich – aber eingeschränkt in Fläche
- **Seitenpanel:** ergonomisch – mehr Designaufwand
- **Dev Tools:** nur für Entwickler relevant

### Empfehlung
**Seitenpanel**, um komfortable Interaktion und Vorschau zu ermöglichen.

---

## ADR-06: Speichern/Exportieren des Codes

### Optionen
- Kopieren in Zwischenablage
- Datei-Download
- Speicherung im localStorage

### Vorteile / Nachteile
- **Clipboard:** schnell und direkt – aber flüchtig
- **Download:** persistent – aber extra Schritt
- **LocalStorage:** bequem – aber lokal begrenzt

### Empfehlung
**Zwischenablage als Standard**, optionaler Download-Button für persistente Speicherung.

---

## ADR-07: Fehlerbehandlung & Rückgabe

### Optionen
- Fehlermeldungen im UI
- Retry-Funktion
- Diff-Vergleich von Original vs. Snippet

### Vorteile / Nachteile
- **Fehlermeldung:** notwendig – aber begrenzt in Komplexität
- **Retry:** einfach – nützlich bei API-Aussetzern
- **Diff-Vergleich:** hilfreich – technisch aber anspruchsvoll

### Empfehlung
**UI-Feedback mit Retry**, Visual Diff als mögliche Erweiterung in späterer Version.
