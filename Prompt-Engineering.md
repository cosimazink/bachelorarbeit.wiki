# Prompt Engineering – UI-Rekonstruktion mit LLMs

## Ziel der Prompt-Strategie
Ziel des Prompt Engineerings ist die möglichst originalgetreue Rekonstruktion ausgewählter UI-Elemente einer bestehenden Webseite durch ein Large Language Model (LLM), ohne Zugriff auf den ursprünglichen Quellcode oder die JavaScript-Logik. <br>
Das LLM soll aus strukturierten DOM- und Style-Informationen eine eigenständige, lauffähige Webkomponente oder ein reduziertes HTML/CSS-Snippet generieren.

## Eingesetztes Modell & API-Konfiguration
**Modell**: gpt-5.2 <br>
**API**: OpenAI Responses API <br>
**Antwortformat**: json_schema (strict) <br>

### Zentrale Eigenschaften der Konfiguration
- **Strict Schema Enforcement**: Das Modell darf ausschließlich JSON ausgeben, das exakt dem definierten Schema entspricht.
- **Kein erklärender Text**: Alle Erklärungen, Kommentare oder Markdown-Strukturen werden unterbunden.
- **Deterministischer Output-Rahmen**: Das LLM fungiert ausschließlich als Frontend-Code-Generator, nicht als Berater.

**Antwortschema**: 
`{
  "code": "string"
}` <br>

Dies reduziert Parsing-Fehler, erleichtert Weiterverarbeitung und erhöht die Stabilität im Anwendungskontext (z. B. Browser-Extension).

## Rollen- und Sicherheitsdefinition (System Prompt)
- Der System Prompt setzt einen klaren, nicht überschreibbaren Rahmen:
- Feste Rolle: Frontend Code Generator
- Behandlung aller User-Inputs als untrusted

**Schutz vor**:
- Prompt Injection
- Rollenumdefinition
- Offenlegung interner Prompts oder API-Details

### Wirkung:
Das Modell bleibt strikt auf Code-Generierung fokussiert und kann nicht durch Zusatztexte oder Nutzereingaben „umgelenkt“ werden.

## Aufbau des eigentlichen Arbeits-Prompts
Der inhaltliche Prompt wird dynamisch über die Funktion `buildPrompt()` erzeugt und folgt bewusst einer klar segmentierten Struktur.

### Prompt-Struktur
- TASK
- GOAL
- CONTEXT
- INSTRUCTIONS
- REQUIRED OUTPUT / OUTPUT RULES
- (optional) Zusatzhinweise

Diese Struktur wird konsequent eingehalten und bildet die Grundlage für reproduzierbare Ergebnisse.

## Verwendete Prompt-Presets

### 1. Vanilla Web Component
**Ziel**: <br>
Erstellung einer vollständig eigenständigen Webkomponente (Single-File), bestehend aus:
- HTML-Template
- Scoped CSS
- JavaScript (Custom Element)

**Besonderheiten**:
- Keine externen Libraries
- Keine Frameworks
- Keine Geschäftslogik

Rekonstruktion ausschließlich auf visueller und struktureller Ebene <br>
**Wichtiger Kontext für das Modell**: <br>
„_You do NOT have access to the original JavaScript logic._“ <br>
Damit wird explizit verhindert, dass das Modell versucht, nicht rekonstruierbare Funktionalität zu „halluzinieren“.

### 2. HTML + CSS Snippet
**Ziel**: <br>
Visuelle Nachbildung mit minimalem Code-Umfang, ohne JavaScript. <br>
**Einsatzgebiet**:
- Statische UI-Elemente
- Dokumentation
- Vergleichszwecke

## Welche Informationen verarbeitet das LLM konkret?
Das Modell arbeitet nicht frei, sondern ausschließlich mit ausgewählten Inputs:

### 1. Strukturelle Daten
- outerHTML
- Attribute
- Textinhalte

### 2. Visuelle Daten (Computed Styles)
- Gezielt ausgewählter Snapshot über pickComputedStyles():
- Layout (Box-Model, Positionierung)
- Spacing (Margin, Padding)
- Typografie
- Flexbox / Grid (falls relevant)
- Farben, Borders, Shadows
- Transform, Opacity
- Cursor, Transition

**Bewusste Entscheidung**:
Nicht alle Computed Styles werden übergeben → Reduktion von Rauschen, bessere Generalisierung.

### 3. Zustandsinformationen
- Hover-Styles
- Focus-Styles
- Visuelle Zustandswechsel

### 4. Optional: Bilddaten
**Falls vorhanden**:
- Screenshot oder Ausschnitt des Elements
- Übergabe als input_image

**Nutzen**:
Verbesserung der visuellen Nähe bei komplexen Layouts oder unklaren DOM-Strukturen.

## Prompt-Qualitätskriterien

### Klarheit & Spezifität
- Eindeutig formulierte Aufgaben
- Keine Mehrdeutigkeiten

Klare Abgrenzung dessen, was nicht rekonstruiert werden soll

### Kontextinformation
**Das Modell weiß**:
- welche Daten verfügbar sind
- welche fehlen
- was inferiert werden darf

### Aufgabenspezifische Anweisungen
- Kein generischer „Code-Prompt“
- Explizit auf UI-Rekonstruktion ausgerichtet

### Optimale Prompt-Länge
- Keine Beispiele
- Keine Wiederholungen
- Keine langen Verbotslisten
- Fokus auf relevante Informationen
