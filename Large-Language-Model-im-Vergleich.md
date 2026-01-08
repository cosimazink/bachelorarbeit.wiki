# Vergleich aktueller LLMs für eine Browsererweiterung zur Code-Generierung 

| LLM | Kosten     | Informationen                          |
|----------------|-------------------|---------------------------------------------------|
| GPT-5.2        | Eingabe: 1,750$ pro 1 Mio. Token Output 14,00$ pro 1 Mio. Token | -  Wissensgrenze: 30. Sept. 2024 <br> -  Text & Image Input <br> -  Features: Streaming Function calling & Structured outputs <br> - Tools: Code interpreter <br> [GPT-5.2 API](https://platform.openai.com/docs/models/gpt-5.2)|
| Sonnet 4.5 (Claude) | Eingabe: 3,00$ pro 1 Mio. Token Output: 15,00$ pro 1 Mio. Token | - Wissensgrenze: Jan. 2025 <br> - intelligentestes Modell für Codierung <br> - Text & Image Input <br> [Sonnet 4.5 API](https://www.claude.com/platform/api)|
| Gemini 3 Pro | Eingabe: 2,00$ pro 1 Mio. Token Output 12,00$ pro 1 Mio. Token | - geeignet für Programmier- & komplexe Denkaufgaben <br> - kein Kontext-Caching <br> [Gemini 3 Pro API](https://ai.google.dev/gemini-api/docs/pricing?hl=de) |

# Vergleich der LLMs im Test

## Ziel des Tests
Ziel dieses Tests war es zu untersuchen, wie gut verschiedene Large Language Models (LLMs) in der Lage sind, aus einem selektierten UI-Element einer bestehenden Website eine **visuell möglichst originalgetreue Webkomponente** zu generieren.  
Der Fokus lag dabei auf der **Rekonstruktion bestehender Interfaces** und weniger auf einer freien Neugestaltung.

## Testaufbau
Alle Modelle erhielten **denselben Prompt** sowie einen **Screenshot des Original-Elements**.  
Zusätzlich wurde ein strukturierter JSON-Payload übergeben, der Basis-Styles, das originale HTML sowie Kontextinformationen (Parent-Element, Klassen, Tag-Namen) enthielt. Außerdem erhielten alle Modelle eine Beschreibung zum Verhalten des Elements, welche von dem Nutzer der Browsererweiterung stammen könnte.

### Verwendeter Prompt
> _Erstelle eine Webkomponente in Vanilla JavaScript, die auf einem gegebenen HTML-Input-Element basiert. Die Komponente soll visuell möglichst nah am Original bleiben._ <br>

> _Beim hovern über das Element wird das Element leicht hervorgehoben und ein weißer Schatten entsteht._ <br>

### Anhang:
- Screenshot des Original-Elements 
- Extrahierter Code der Browsererweiterung

<img width="600" alt="Original" src="https://github.com/user-attachments/assets/86c6827d-fb83-40b5-94a4-8b189878f508" />
<br> Original Element

## Beobachtung pro Modell
### GPT-5.2 
**bestes Ergebnis**
- Output war am nächsten am Original (Card-Look, Icon-Platzierung, Button-Position/Optik insgesamt stimmig)
- Hover-Effekt entspricht größtenteils dem Original (leichte Hervorhebung + weißer Schatten (wesentlich dezenter als beim Original))
- Ergebnis war am ehesten als direkt nutzbare Webkomponente interpretierbar
Fazit: Für das Anwendungsszenario aktuell beste Wahl, weil es am zuverlässigsten die visuelle Rekonstruktion trifft.
<img width="600" alt="ChatGPT" src="https://github.com/user-attachments/assets/dbf79f98-d155-40a8-988c-62f5a13e7677" />

### Claude Sonnet 4.5 
**solide, aber weniger originalgetreu**
- Generierte Komponente war grundsätzlich korrekt, wirkte aber weniger nah am Original
- Einzelne Layoutentscheidungen (Spacing / Positionierung) wirkten stärker “neu interpretiert” statt rekonstruiert
- Insgesamt: brauchbar, aber im direkten Vergleich nicht so präzise in der visuellen Annäherung
Fazit: Gute Code-Qualität möglich, aber für “pixelnahe Rekonstruktion” in diesem Test schwächer als ChatGPT.
<img width="600" alt="Claude" src="https://github.com/user-attachments/assets/58f35b01-6137-4915-8033-2aed654c5a95" />

### Gemini 3 Pro 
**zusätzlicher Prompt nötig**
- Bei der ersten Antwort hat Gemini keine geschlossene Webkomponente erzeugt, sondern den Output stärker getrennt (HTML / CSS / JS separat) bzw. anders strukturiert als gewünscht
- Erst nach einer zusätzlichen Anweisung kam ein Ergebnis, das in Richtung Ziel ging
- Visuell insgesamt am weitesten vom Original entfernt.
Fazit: Funktioniert, erfordert in meinem Szenario aber mehr Prompt-Kontrolle / Nachsteuerung.
<img width="600" alt="Gemini" src="https://github.com/user-attachments/assets/ae1d6e8d-3e6c-4eed-9ad4-6103c6e8fd3e" />
