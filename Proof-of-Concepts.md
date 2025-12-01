# Proof of Concepts

## 1. Auswahl von UI-Elementen über DOM-Interaction (Select Mode)

### Beschreibung
Nutzer sollen per Browserextension ein beliebiges UI-Element auf einer beliebigen Webseite gezielt auswählen können. Dafür wird ein sogenannter „Select Mode“ implementiert, der das DOM interaktiv zugänglich macht: Beim Überfahren der Seite werden HTML-Elemente hervorgehoben und durch Klick ausgewählt. Die gewählte Komponente wird gespeichert und ist Grundlage für die spätere Analyse und Codegenerierung.

### Exit-Kriterien
- Aktivierung und Deaktivierung des Select Modes über die Extension
- Visuelles Feedback beim Überfahren und Auswählen von DOM-Elementen
- Eindeutige Auswahl eines Elements (inkl. Zugriff auf HTML-Struktur)
- Übergabe der ausgewählten Komponente an nachfolgende Module

### Fehlerkriterien
- Keine oder fehlerhafte Hervorhebung bei Hover
- Mehrdeutige Auswahl oder fehlerhafte Identifikation des Elements
- DOM-Element nicht erreichbar oder durch Shadow DOM blockiert
- Ausgewähltes Element nicht an nächsten Prozess übergebbar

### Fallbacks
- Timeout oder Reset-Funktion bei fehlerhafter Auswahl
- Scrollverriegelung zur besseren Auswahl bei großen Seiten
- Automatische Auswahl von Elternkomponente bei tief verschachtelten DOMs

### Technologien
- JavaScript / DOM APIs
- content_script in Manifest v3
- CSS für Hover-Styling
- Messaging zwischen content_script und popup

## 2. Übergabe an und Kommunikation mit einem LLM
### Beschreibung
Die selektierten HTML- und CSS-Informationen werden als Eingabe an ein externes Large Language Model (LLM) übergeben (z. B. GPT-4 via API). Ziel ist es, auf Basis dieser strukturellen Informationen ein Snippet oder eine Webkomponente zu generieren, die dem Originalelement möglichst nahekommt. Die Kommunikation mit dem Modell erfolgt über einen API-Call mit vorbereiteten Prompts.

### Exit-Kriterien
- HTML- und CSS-Daten werden korrekt extrahiert
- API-Key-Verwaltung und Kommunikation mit dem LLM funktioniert
- Modellantwort enthält vollständiges Snippet / Webkomponente
- Antwort wird im UI der Extension korrekt dargestellt

### Fehlerkriterien
- Kein oder fehlerhafter API-Response
- Zeitüberschreitung / Instabilität beim Modellzugriff
- Modellantwort ist unvollständig oder nicht formatierbar
- Keine Rückmeldung im Interface bei Fehlern

### Fallbacks
- Wiederholungsversuch bei API-Timeout
- Anzeige eines vereinfachten Codes statt vollständiger Komponente
- Platzhalterausgabe bei Modellversagen

### Technologien
- OpenAI API / Claude / anderes LLM-API
- Fetch/Axios für HTTP-Requests
- Prompt Engineering (Test-Prompts)
- optional: Retry-Logik / API-Ratelimit-Handling

## 3. Ergänzende Übergabe von JavaScript-Verhalten an das LLM

### Beschreibung
Neben HTML- und CSS-Struktur kann das Verhalten eines UI-Elements auch durch JavaScript beeinflusst werden (z. B. bei Dropdowns, Modalen, Tabs, Buttons mit Event Listenern). Ziel dieses PoCs ist es, eine Strategie zu integrieren, mit der auch dieses Verhalten dem LLM zur Verfügung gestellt werden kann – um eine funktionsnahe Webkomponente zu generieren, nicht nur ein statisches Layout. <br>

**Es werden zwei Ansätze erprobt:** <br>
1. Automatischer Kontextansatz: Die Extension macht keine aktive JS-Analyse, sondern liefert dem LLM über den Prompt die Anweisung, das Verhalten möglichst selbstständig zu rekonstruieren („…ergänze typische Interaktionen basierend auf dem Elementtyp“).
2. Manueller Zusatzansatz: Der Nutzer kann über das Extension-UI optional eigenes Verhalten in Textform oder als Codefragment an das LLM übergeben (z. B. einen onclick-Handler oder eine grobe Verhaltensbeschreibung wie „öffnet ein Modal“).
Exit-Kriterien
Erweiterung des Prompts mit Platzhalter oder strukturiertem Zusatz für das Verhalten
LLM liefert zusätzliches Script oder eingebundenes Verhalten im Snippet
Benutzer können alternativ eigenes Verhalten in einem Eingabefeld ergänzen
Ausgabe im Extension-UI zeigt HTML/CSS plus vorgeschlagenes oder integriertes JS
Fehlerkriterien
LLM liefert kein oder unbrauchbares Verhalten
Ergänzter Code bricht die Darstellung
Benutzerergänzungen werden nicht übernommen
JS wird zwar erzeugt, aber nicht eindeutig zugewiesen
Fallbacks
Ausgabe ohne JS, mit Hinweis auf Limit
Auswahl vordefinierter Interaktionsmuster zur einfachen Ergänzung
Prompt-Anpassung mit Beispielcode als Hilfestellung
Technologien
Prompt Engineering (z. B. „Generate JS to toggle a class on click…“)
Eingabemaske im Extension-UI (Textarea oder Dropdown)
kombinierter Prompt-Aufbau (HTML/CSS + Verhaltensteil)
optional: JSON-Promptstruktur für erweiterbare Funktionen
LLM-basierte Validierung der Ausgabe (z. B. „explain this JS briefly“)