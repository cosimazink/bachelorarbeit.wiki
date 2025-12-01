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