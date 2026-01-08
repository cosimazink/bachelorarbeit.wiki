## 1. Einleitung
1.1 Projektkontext <br>
1.2 Problemstellung <br>
> - Forschungsfrage

1.3 Zielsetzung <br>
1.4 Aufbau der Arbeit <br>

## 2. Theoretischer Hintergrund
2.1 Fachlicher Kontext
> - Large Language Models (Codegenerierung mit LLMs im Webkontext, Prompts (nur allgemein definieren)) <br>
> - Technische Grundlagen von Browsererweiterungen <br>

2.2 Relevanz/Motivation <br>
> - Warum ist der Einsatz von LLMs im Frontend-Kontext spannend?
> - Welche Entwicklungstrends oder Bedürfnisse greife ich auf?
> - Designer entwerfen auf Basis visueller Eindrücke, die sie bewusst oder unbewusst wiederverwenden

2.3 Marktanalyse <br>
> - Unterschiede zu meiner Anwendung 
> - Warum ist meine Lösung trotzdem sinnvoll und eigenständig?

## 3. Methodik
3.1 Vorgehensweise (Proof-of-Concepts, Kanban, Meilensteine...) <br>
3.2 Abgrenzungen und Einschränkungen (Machbarkeit in 9 Wochen) <br>
> - Was war von Anfang an nicht eingeplant?
> - Geplante und nicht geplante Funktionen (wirkliche Umsetzung in 5.1)
> - Wo habe ich Komplexität bewusst reduziert und warum?

## 4. Modelle
4.1 User Flow <br>
4.2 Architektur der Extension <br>
> - Welche Daten fließen, wann und wohin?

## 5. Ergebnisse und Reflexion
5.1 Technische Umsetzung <br>
> - Was konnte technisch realisiert werden und was nicht?
> - Welche Workarounds oder Alternativen gab es?
> - Selektion im DOM
> - Übermittlung an das LLM (Prompting, mögliche Parameter)
> - Code-Generierung und Ergebnisanzeige (Snippet oder Webkomponente)
> - Umgang mit JS-Funktionalität (manuell ergänzt oder beschrieben)

5.2 Vergleich und Auswahl des LLMs
> - Welche Anforderungen an das LLM waren für meine Anwendung entscheidend?
> - Wie wurde der Test aufgebaut, und warum gerade so?
> - Was hat der Vergleich über die Stärken und Schwächen der Modelle gezeigt?

Quellen: 
- [Studie - Vergleich von LLMs](https://doi.org/10.3390/app142110048) (2024, zu alte Modelle?)

5.3 Konzeptionelle Entscheidungen <br>
> - Welche Faktoren beim Prompting machen die Ergebnisse besser oder schlechter?
> - Prompt-Qualität entscheidend für Ergebnis
> - Vordefinierten Prompt wählen & Manuelles Ergänzen des Prompts
> - Bestimmte Antwortformate (Codeblöcke)
> - Designentscheidungen

## 6. Fazit und Ausblick
6.1 Einordnung der Ergebnisse <br>
6.3 Grenzen der Arbeit und Reflexion <br>
> - Wie könnten Folgeprojekte oder Weiterentwicklungen aussehen?
> - Nutzer kann wählen, welche CSS-Eigenschaften in Code-Generierung einfließen
> - Vorschau des nachgebauten UI-Elements