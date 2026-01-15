# Anforderungen: Browserextension zur LLM-basierten Generierung von Webkomponenten

## Funktionale Anforderungen

1. Die Extension muss es Nutzern ermöglichen, ein DOM-Element auf einer beliebigen Webseite per Klick auszuwählen.
2. Die Extension muss das ausgewählte DOM-Element visuell hervorheben.
3. Die Extension muss HTML- und CSS-Informationen des ausgewählten Elements automatisch extrahieren.
4. Die Extension muss die extrahierten Daten an ein externes LLM übergeben können.
5. Die Extension muss die vom LLM erzeugten Code-Snippets (HTML, CSS, ggf. JS) empfangen und dem Nutzer in strukturierter Form anzeigen.
6. Die Extension muss Nutzern ermöglichen, zusätzliches Verhalten (z. B. in Textform oder als JS-Code) optional an das LLM mitzugeben.
7. Die Extension muss Nutzern ermöglichen, den generierten Code als Text zu kopieren.
8. Die Extension soll eine Vorschau des generierten Codes anzeigen.
9. Die Extension soll dem Nutzer bei fehlgeschlagener LLM-Antwort eine verständliche Fehlermeldung anzeigen.

## Nicht-funktionale Anforderungen
1. Die Extension muss in modernen Chromium-basierten Browsern (z. B. Chrome, Edge) stabil funktionieren.
2. Die Bedienung soll ohne technisches Vorwissen möglich sein und eine klare Benutzerführung bieten.
3. Die Benutzeroberfläche muss visuelles Feedback bei Aktionen wie Auswahl, Datenübertragung oder Antwortanzeige geben.
4. Die Kommunikation mit dem LLM muss über gesicherte Schnittstellen (HTTPS, API-Key) erfolgen.
5. Der generierte Code soll übersichtlich formatiert und semantisch korrekt ausgegeben werden.
6. Die Extension muss so aufgebaut sein, dass sie modular und wartbar erweitert werden kann.