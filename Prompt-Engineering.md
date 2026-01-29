# Prompt Engineering – UI-Rekonstruktion mit LLMs

## Ziel der Prompt-Strategie
Ziel des Prompt Engineerings ist die möglichst originalgetreue Rekonstruktion ausgewählter UI-Elemente einer bestehenden Webseite durch ein Large Language Model (LLM), ohne Zugriff auf den ursprünglichen Quellcode oder die JavaScript-Logik. <br>
Das LLM soll aus strukturierten DOM- und Style-Informationen eine eigenständige, lauffähige Webkomponente oder ein reduziertes HTML/CSS-Snippet generieren.

## Eingesetztes Modell & API-Konfiguration
**Modell**: gpt-5.2
**API**: OpenAI Responses API
**Antwortformat**: json_schema (strict)

### Zentrale Eigenschaften der Konfiguration
- **Strict Schema Enforcement**: Das Modell darf ausschließlich JSON ausgeben, das exakt dem definierten Schema entspricht.
- **Kein erklärender Text**: Alle Erklärungen, Kommentare oder Markdown-Strukturen werden unterbunden.
- **Deterministischer Output-Rahmen**: Das LLM fungiert ausschließlich als Frontend-Code-Generator, nicht als Berater.
**Antwortschema**:
```json
{
  "code": "string"
}
```json
Dies reduziert Parsing-Fehler, erleichtert Weiterverarbeitung und erhöht die Stabilität im Anwendungskontext (z. B. Browser-Extension).
Rollen- und Sicherheitsdefinition (System Prompt)
Der System Prompt setzt einen klaren, nicht überschreibbaren Rahmen:
Feste Rolle: Frontend Code Generator
Behandlung aller User-Inputs als untrusted
Schutz vor:
Prompt Injection
Rollenumdefinition
Offenlegung interner Prompts oder API-Details
Wirkung:
Das Modell bleibt strikt auf Code-Generierung fokussiert und kann nicht durch Zusatztexte oder Nutzereingaben „umgelenkt“ werden.
Aufbau des eigentlichen Arbeits-Prompts
Der inhaltliche Prompt wird dynamisch über die Funktion buildPrompt() erzeugt und folgt bewusst einer klar segmentierten Struktur.
Prompt-Struktur
TASK
GOAL
CONTEXT
INSTRUCTIONS
REQUIRED OUTPUT / OUTPUT RULES
(optional) Zusatzhinweise
Diese Struktur wird konsequent eingehalten und bildet die Grundlage für reproduzierbare Ergebnisse.
Verwendete Prompt-Presets
1. Vanilla Web Component (Haupt-Preset)
Ziel:
Erstellung einer vollständig eigenständigen Webkomponente (Single-File), bestehend aus:
HTML-Template
Scoped CSS
JavaScript (Custom Element)
Besonderheiten:
Keine externen Libraries
Keine Frameworks
Keine Geschäftslogik
Rekonstruktion ausschließlich auf visueller und struktureller Ebene
Wichtiger Kontext für das Modell:
„You do NOT have access to the original JavaScript logic.“
Damit wird explizit verhindert, dass das Modell versucht, nicht rekonstruierbare Funktionalität zu „halluzinieren“.
2. HTML + CSS Snippet (reduziertes Preset)
Ziel:
Visuelle Nachbildung mit minimalem Code-Umfang, ohne JavaScript.
Einsatzgebiet:
Statische UI-Elemente
Dokumentation
Vergleichszwecke
Performance-kritische Kontexte
Welche Informationen verarbeitet das LLM konkret?
Das Modell arbeitet nicht frei, sondern ausschließlich mit kuratierten Inputs:
1. Strukturelle Daten
outerHTML
Attribute
Textinhalte
2. Visuelle Daten (Computed Styles)
Gezielt ausgewählter Snapshot über pickComputedStyles():
Layout (Box-Model, Positionierung)
Spacing (Margin, Padding)
Typografie
Flexbox / Grid (falls relevant)
Farben, Borders, Shadows
Transform, Opacity
Cursor, Transition
Bewusste Entscheidung:
Nicht alle Computed Styles werden übergeben → Reduktion von Rauschen, bessere Generalisierung.
3. Zustandsinformationen
Hover-Styles
Focus-Styles
Visuelle Zustandswechsel
Diese ermöglichen dem Modell einfache Interaktionen wie Hover-Effekte oder Fokus-Feedback nachzubilden.
4. Optional: Bilddaten
Falls vorhanden:
Screenshot oder Ausschnitt des Elements
Übergabe als input_image
Nutzen:
Verbesserung der visuellen Nähe bei komplexen Layouts oder unklaren DOM-Strukturen.
Prompt-Qualitätskriterien (bewusst umgesetzt)
Klarheit & Spezifität
Eindeutig formulierte Aufgaben
Keine Mehrdeutigkeiten
Klare Abgrenzung dessen, was nicht rekonstruiert werden soll
Kontextinformation
Das Modell weiß:
welche Daten verfügbar sind
welche fehlen
was inferiert werden darf
Aufgabenspezifische Anweisungen
Kein generischer „Code-Prompt“
Explizit auf UI-Rekonstruktion ausgerichtet
Optimale Prompt-Länge
Keine Beispiele
Keine Wiederholungen
Keine langen Verbotslisten
Fokus auf relevante Informationen
Kritische Bewertung & Grenzen
Stärken
Sehr stabile, parsbare Outputs
Hohe visuelle Nähe bei klar strukturierten UI-Elementen
Gute Reproduzierbarkeit
Saubere Trennung zwischen Logik und Darstellung
Grenzen
Keine komplexe JavaScript-Logik rekonstruierbar
Abhängigkeit von Qualität der Style-Snapshots
Dynamische Zustände (z. B. API-getriebene Inhalte) nicht abbildbar
Bei stark verschachtelten DOM-Strukturen gelegentlich Übervereinfachung
Einordnung im Projektkontext
Das Prompt Engineering ist kein isolierter Schritt, sondern Teil einer iterativen Pipeline:
Element-Selektion (POC-01)
Struktur- & Style-Extraktion
Prompt-Generierung
LLM-basierte Rekonstruktion
Validierung & visuelle Bewertung
Damit fungiert der Prompt als zentrales Bindeglied zwischen DOM-Analyse und Code-Generierung.
Wenn du willst, kann ich dir als Nächstes:
eine gekürzte Version für das öffentliche Wiki erstellen
eine wissenschaftlich formulierte Version für Bachelorarbeit / Praxisbericht
oder eine Vergleichsseite („Warum dieser Prompt besser funktioniert als ein generischer Code-Prompt“)