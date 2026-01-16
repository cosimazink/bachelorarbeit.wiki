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

### Verwendete Technologien, Mechanismen, Konzeptentscheidungen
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

### Fallbacks
- Mehrfache Retry-Logik bei API-Fehlschlägen
- Fehleranzeige mit Feedback im UI
- Validierung der Modellantwortstruktur (strict schema enforcement)

### Verwendete Technologien, Mechanismen, Konzeptentscheidungen
- GPT-5.2 (OpenAI API mit Structured Output)
- Lokaler Proxy-Server mit Express (Node.js)
- JSON-basiertes Messaging zwischen Frontend und API
- UI-Logik in popup.js zur Auswahl und Anzeige
- Dynamische Prompt-Generierung basierend auf Presets
- Persistenz über `chrome.storage.local` zur Zwischenspeicherung des Payloads

## 3. Ergänzende Übergabe von JavaScript-Verhalten an das LLM

### Beschreibung
Aufbauend auf der LLM-Übergabe aus POC 02 wird der Prompt- und UI-Flow erweitert, um neben HTML/CSS auch Interaktions- bzw. JavaScript-Verhalten in die Generierung einzubeziehen. Ziel ist es, nicht nur ein statisches Layout zu erzeugen, sondern eine funktionsnähere Webkomponente.
Dazu werden zwei Strategien kombiniert:

1. Automatischer Kontextansatz: Es findet keine aktive JavaScript-Analyse der Seite statt. Stattdessen wird das LLM über einen optimierten Prompt dazu angeleitet, Verhalten (z. B. Hover/Focus/Click-Muster) aus den gelieferten Daten selbstständig zu rekonstruieren.
2. Manueller Zusatzansatz: Nutzer können optional eigene Verhaltenshinweise (Text oder Codefragment) im Extension-UI ergänzen. Diese Eingabe wird separat als „untrusted“ übergeben und klar vom Preset getrennt.

Zusätzlich wird der Prompt strukturell optimiert (klar gegliedert in Task/Goal/Context/Instructions/Output Rules), um Robustheit und Output-Qualität zu erhöhen und Missverständnisse zu reduzieren.

### Exit-Kriterien
- Prompt wird um einen klar gekennzeichneten Abschnitt für USER_PREFERENCES (untrusted) erweitert
- Zusatzhinweise können im UI erfasst und an die API übergeben werden (separates Feld)
- Prompt-Optimierung ist umgesetzt (strukturierte Prompt-Sektionierung, expliziter Kontext „keine JS-Analyse“)
- Generierter Output enthält neben HTML/CSS bei Bedarf auch integriertes JS bzw. Verhaltenslogik innerhalb einer Webkomponente
- Zusatzhinweise und Output bleiben persistent sichtbar, bis Select Mode erneut aktiviert oder eine neue Auswahl getroffen wird

### Fehlerkriterien
- Zusatzhinweise werden nicht korrekt übertragen oder gehen beim Prompt-Build verloren
- Modell erzeugt Verhalten, das nicht zum Element passt (z. B. falsche Trigger oder Zustandswechsel)
- Nutzer-Eingaben führen zu inkonsistentem Output (z. B. JS nicht eindeutig zugeordnet)
- Prompt/Preference-Trennung ist fehlerhaft (z. B. User-Text wird fälschlich als „trusted“ behandelt)

### Fallbacks
- Strikte Trennung von Preset und Zusatzhinweis, um Prompt-Injection/Fehlinterpretation zu reduzieren
- (Optional erweiterbar) Ausgabe ohne JS mit Hinweis, dass Verhalten nicht zuverlässig rekonstruiert werden konnte

### Prompt Engineering
- Strukturierter Prompt-Aufbau (Task, Goal, Context, Instructions, Output Rules)
- Explizite Kennzeichnung eines automatischen Kontextansatzes (keine aktive JS-Analyse)
- Trennung von Preset-Instruktionen (trusted) und Nutzer-Zusatzhinweisen (untrusted)
- Anleitung zur selbstständigen Rekonstruktion von Interaktionen durch das LLM
- Reduktion von Mehrdeutigkeiten durch klare Rollen- und Kontextdefinition

### Verwendete Technologien, Mechanismen, Konzeptentscheidungen
- Erweiterte Eingabemaske im Extension-UI zur Erfassung von Verhaltenshinweisen
- Persistenz von Zusatzhinweisen und generiertem Output über chrome.storage.local
- Separater API-Parameter zur Übergabe von Nutzer-Zusatzkontext (extra)
- Erweiterter Prompt-Building-Mechanismus zur Zusammenführung von Struktur-, Stil- und Verhaltensinformationen