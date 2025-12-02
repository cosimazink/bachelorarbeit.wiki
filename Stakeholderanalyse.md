# Stakeholderanalyse: Browserextension zur LLM-basierten Codegenerierung

| Stakeholder               | Beschreibung                                                                 | Interessen und Ziele                                                                                         | Einfluss            |
|---------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|---------------------|
| Webentwickler       | Hauptzielgruppe der Extension                                                | Effizienter Workflow, verständliche Code-Ausgabe, einfache Auswahl und Interaktion                          | Hoch                |
| UX-/UI-Designer    | Potenzielle Nutzer zur Ableitung oder Rekonstruktion von Komponenten        | Optisch konsistenter Output, schnelle Wiederverwendung vorhandener Interfaces                               | Mittel              |
| Frontend-Teams / Agenturen| Teams, die Projekte auf Designsystemen oder Komponentensammlungen aufbauen  | Automatisierte Umwandlung von Mockups/Webseiten in Systemkomponenten                                        | Mittel              |
| LLM-Dienstanbieter        | Anbieter der zugrunde liegenden KI (z. B. OpenAI, Anthropic)                 | Korrekte API-Nutzung, Einhaltung der Nutzungsbedingungen, Auslastung beachten                               | Mittel              |
| Plattformanbieter (Browser) | Chrome, Firefox etc. – ermöglichen Ausführung und Distribution der Extension  | Sicherheit, Datenschutz, Performance der Extension, keine Verletzung von Richtlinien                         | Hoch                |
| Webseitenbetreiber        | Inhalte werden technisch ausgelesen (DOM)                                   | Keine Beeinträchtigung der Funktion, keine Datenschutzverstöße, rechtliche Grenzen bei kommerziellen Seiten | Mittel              |
| Nutzer mit geringen Codekenntnissen | Potenzielle Zielgruppe für visuelle Snippet-Erstellung ohne tiefes Fachwissen | Einfache Bedienbarkeit, verständlicher Output, minimale Konfiguration                                        | Gering bis mittel   |
| Open-Source-Community     | Entwickler, die das Tool weiterentwickeln, testen oder Feedback geben       | Klare Codebasis, Erweiterbarkeit, verständliche Struktur, Lizenzfragen                                       | Gering bis mittel   |


## Erfordernis/Erwartung

## Erfordernis/Erwartung (bereinigt und fokussiert)

- Als **Nutzer** muss man **DOM-Elemente direkt im Browser auswählen können**, um **bestehende UI-Elemente analysieren** zu können.

- Als **Nutzer** muss man **den generierten Code (HTML, CSS, optional JS) exportieren oder kopieren können**, um **ihn direkt in eigene Projekte übernehmen** zu können.

- Als **Nutzer** muss man **bestehendes Verhalten beschreiben oder optional JS-Code manuell ergänzen können**, um **funktionale Snippets mit Interaktion erzeugen** zu können.

- Als **Nutzer** muss man **die generierten Ergebnisse visuell vorab sehen können**, um **deren Qualität und Übereinstimmung mit dem Originalelement prüfen** zu können.

- Als **Nutzer** muss man **eine übersichtliche und einfache Oberfläche bedienen können**, um **die Extension ohne tiefes technisches Wissen nutzen** zu können.

- Als **Plattformanbieter** muss man **sicherstellen können, dass keine unerlaubten Daten gesammelt werden**, um **die Einhaltung von Datenschutz- und Sicherheitsrichtlinien gewährleisten** zu können.

- Als **Plattformanbieter** muss man **überprüfen können, auf welchen Domains die Extension aktiv ist**, um **eine vertrauenswürdige Zulassung ermöglichen** zu können.

- Als **LLM-Dienstanbieter** muss man **strukturierte, kontextbezogene API-Anfragen erhalten**, um **brauchbare, konsistente Antworten liefern** zu können.

- Als **Projektverantwortlicher** muss man **UI-Komponenten aus bestehenden Seiten extrahieren können**, um **Designsysteme oder Komponentenbibliotheken effizienter aufbauen** zu können.

- Als **Open-Source-Entwickler** muss man **auf einen modular aufgebauten Code zugreifen können**, um **die Extension erweitern oder anpassen** zu können.
