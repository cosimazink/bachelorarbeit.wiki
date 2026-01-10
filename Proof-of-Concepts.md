# Proof of Concepts

## 1. Auswahl von UI-Elementen über DOM-Interaction (Select Mode)

### Beschreibung
Nutzer sollen per Browserextension ein beliebiges UI-Element auf einer beliebigen Webseite gezielt auswählen können. Dafür wird ein sogenannter „Select Mode“ implementiert, der das DOM interaktiv zugänglich macht: Beim Überfahren der Seite werden HTML-Elemente hervorgehoben und durch Klick ausgewählt. Die gewählte Komponente wird gespeichert und ist Grundlage für die spätere Analyse und Codegenerierung.

### Exit-Kriterien
- Aktivierung und Deaktivierung des Select Modes über die Extension
- Visuelles Feedback beim Überfahren und Auswählen von DOM-Elementen
- Eindeutige Auswahl eines Elements (inkl. Zugriff auf HTML-Struktur)
- Übergabe der Auswahl in Form eines strukturierten Payloads an nachfolgende Module

### Fehlerkriterien
- Keine oder fehlerhafte Hervorhebung bei Hover
- Mehrdeutige Auswahl oder fehlerhafte Identifikation des Elements
- DOM-Element nicht erreichbar oder durch Shadow DOM blockiert
- Ausgewähltes Element nicht an nächsten Prozess übergebbar

### Fallbacks (konzeptionell)
- Timeout oder Reset-Funktion bei fehlerhafter Auswahl
- Automatische Auswahl von Elternkomponente bei tief verschachtelten DOMs

### Technologien
- Chrome Extension (Manifest V3)
- Content Scripts zur Interaktion mit dem DOM der besuchten Webseite
- DOM- und CSSOM-APIs (`getComputedStyle`, `cloneNode`)
- Chrome Extension APIs
- Messaging (`chrome.runtime`, `chrome.tabs`)
- Persistenz (`chrome.storage.local`)
- HTML / CSS / Vanilla JavaScript

## 2. Übergabe an und Kommunikation mit einem LLM

### Beschreibung
Basierend auf der DOM-Auswahl aus POC 1 werden HTML-, CSS- und Kontextinformationen als strukturierter Payload an ein externes Large Language Model (GPT-5.2) übergeben. Ziel ist es, eine visuell möglichst originalgetreue Webkomponente zu erzeugen. Die Kommunikation erfolgt über eine lokal laufende Server-API, welche den Prompt und Payload an das Modell sendet und die Antwort strukturiert zurückliefert.

### Exit-Kriterien
- Integration eines API-Calls zur Übergabe von Prompt und Payload an GPT-5.2
- Auswahl zwischen zwei Prompt-Presets im UI (Snippet oder Webkomponente)
- Modellantwort wird im Extension-UI als Codefeld angezeigt
- Erfolgreiches Parsen und Anzeigen des JSON-Antwortformats { code: string }

### Fehlerkriterien
- Keine oder fehlerhafte Modellantwort (leere oder ungültige Antwort)
- Fehlerhafte API-Kommunikation (Timeouts, Netzwerkfehler)
- Payload wird nicht korrekt übertragen (fehlende oder falsche Struktur)
- UI zeigt keine Rückmeldung bei Fehlern oder leerer Antwort

### Fallbacks (konzeptionell)
- Mehrfache Retry-Logik bei API-Fehlschlägen
- Fehleranzeige mit Feedback im UI
- Validierung der Modellantwortstruktur (strict schema enforcement)

### Technologien
- GPT-5.2 (OpenAI API mit Structured Output)
- Lokaler Proxy-Server mit Express (Node.js)
- JSON-basiertes Messaging zwischen Frontend und API
- UI-Logik in popup.js zur Auswahl und Anzeige
- Dynamische Prompt-Generierung basierend auf Presets
- Persistenz über `chrome.storage.local` zur Zwischenspeicherung des Payloads

## 3. Ergänzende Übergabe von JavaScript-Verhalten an das LLM

### Beschreibung
Neben HTML- und CSS-Struktur kann das Verhalten eines UI-Elements auch durch JavaScript beeinflusst werden. Ziel dieses PoCs ist es, eine Strategie zu integrieren, mit der auch dieses Verhalten dem LLM zur Verfügung gestellt werden kann. Damit eine funktionsnahe Webkomponente generiert werden kann, nicht nur ein statisches Layout. <br>

**Es werden zwei Ansätze erprobt:** <br>
1. Automatischer Kontextansatz: Die Extension macht keine aktive JS-Analyse, sondern liefert dem LLM über den Prompt die Anweisung, das Verhalten möglichst selbstständig zu rekonstruieren.

2. Manueller Zusatzansatz: Der Nutzer kann über das Extension-UI optional eigenes Verhalten in Textform oder als Codefragment an das LLM übergeben.

### Exit-Kriterien
- Erweiterung des Prompts mit Platzhalter oder strukturiertem Zusatz für das Verhalten
- LLM liefert zusätzliches Script oder eingebundenes Verhalten im Snippet
- Benutzer können alternativ eigenes Verhalten in einem Eingabefeld ergänzen
- Ausgabe im Extension-UI zeigt HTML/CSS plus vorgeschlagenes oder integriertes JS

### Fehlerkriterien
- LLM liefert kein oder unbrauchbares Verhalten
- Ergänzter Code bricht die Darstellung
- Benutzerergänzungen werden nicht übernommen
- JS wird zwar erzeugt, aber nicht eindeutig zugewiesen

### Fallbacks
- Ausgabe ohne JS, mit Hinweis auf Limit
- Auswahl vordefinierter Interaktionsmuster zur einfachen Ergänzung
- Prompt-Anpassung mit Beispielcode als Hilfestellung

### Technologien
- Prompt Engineering (z. B. „Generate JS to toggle a class on click…“)
- Eingabemaske im Extension-UI (Textarea oder Dropdown)
- kombinierter Prompt-Aufbau (HTML/CSS + Verhaltensteil)
- optional: JSON-Promptstruktur für erweiterbare Funktionen
- LLM-basierte Validierung der Ausgabe (z. B. „explain this JS briefly“)