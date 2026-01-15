## 1. Einleitung
### 1.1 Projektkontext 
### 1.2 Problemstellung
> - Forschungsfrage

### 1.3 Zielsetzung
1.4 Aufbau der Arbeit <br>

## 2. Theoretischer Hintergrund
### 2.1 Technische Grundlagen von Browsererweiterungen
### 2.2 Large Language Models
> - Codegenerierung mit LLMs im Webkontext
> - Prompts (nur allgemein definieren)

- [ChatGPT in Softwareprojekten: mit KI Codequalität, Anforderungen und Dokumentation verbessern](https://content-select.com/de/portal/media/view/66cc3b99-27bc-412d-a949-4d55ac1b0006?forceauth=1)

### 2.2 Relevanz/Motivation
> - Warum ist der Einsatz von LLMs im Frontend-Kontext spannend?
> - Welche Entwicklungstrends oder Bedürfnisse greife ich auf?
> - Designer entwerfen auf Basis visueller Eindrücke, die sie bewusst oder unbewusst wiederverwenden

### 2.3 Marktanalyse
> - Unterschiede zu meiner Anwendung 
> - Warum ist meine Lösung trotzdem sinnvoll und eigenständig?

## 3. Methodik
### 3.1 Vorgehensweise (Proof-of-Concepts, Kanban, Meilensteine...) 
### 3.2 Abgrenzungen und Einschränkungen (Machbarkeit in 9 Wochen)
> - Was war von Anfang an nicht eingeplant?
> - Geplante und nicht geplante Funktionen (wirkliche Umsetzung in 5.1)
> - Wo habe ich Komplexität bewusst reduziert und warum?
> - Einschränkung: keine Erprobung durch echte Nutzer
> - Sicherheitsmaßnahmen nicht beachtet, außer "system"-Rolle stark eingeschränkt (z.B. Blacklist für typische Injection-Phrasen, Allowlist/Blocklist (network Calls verhindern))

## 4. Modelle
### 4.1 User Flow 
### 4.2 Architektur der Extension 
> - Welche Daten fließen, wann und wohin?

## 5. Ergebnisse und Bewertung
> - einzelne Aspekte bewerten, nicht alles zusammen 

### 5.1 Technische Umsetzung 
> - Was konnte technisch realisiert werden und was nicht?
> - Abgrenzungen und Einschränkungen (erneut aufgreifen)
> - Welche Workarounds oder Alternativen gab es?
> - Selektion im DOM
> - Übermittlung an das LLM (Prompting, mögliche Parameter)
> - Code-Generierung und Ergebnisanzeige (Snippet oder Webkomponente)
> - Umgang mit JS-Funktionalität (manuell ergänzt oder beschrieben)

### 5.2 Vergleich und Auswahl des LLMs
> - Anhand welcher Kriterien wurden die LLMs verglichen?
> - Welche Anforderungen an das LLM waren für meine Anwendung entscheidend?
> - Wie wurde der Test aufgebaut, und warum gerade so? (eigener Test)
> - Was hat der Vergleich über die Stärken und Schwächen der Modelle gezeigt?

- [Studie - Vergleich von LLMs](https://doi.org/10.3390/app142110048) (2024, zu alte Modelle?)

### 5.3 Konzeptionelle Entscheidungen
> - Welche Faktoren beim Prompting machen die Ergebnisse besser oder schlechter?
> - Prompt-Qualität entscheidend für Ergebnis
> - Vordefinierten Prompt wählen & Manuelles Ergänzen des Prompts
> - Bestimmte Antwortformate (Codeblöcke)
> - Designentscheidungen

- [Prompt Engineering](https://doi.org/10.1007/978-3-031-82062-5_7)

## 6. Fazit und Ausblick
### 6.1 Einordnung der Ergebnisse
### 6.3 Grenzen der Arbeit und Reflexion
> - Wie könnten Folgeprojekte oder Weiterentwicklungen aussehen?
> - Nutzer kann wählen, welche CSS-Eigenschaften in Code-Generierung einfließen
> - Vorschau des nachgebauten UI-Elements