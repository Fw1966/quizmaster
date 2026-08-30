# QuizMaster

QuizMaster ist eine responsive, lokal lauffähige Quiz- und Lernplattform in HTML5, CSS3 und Vanilla JavaScript. Es werden keine Frameworks, Build-Werkzeuge oder externen Bibliotheken benötigt.

## Start

Ein lokaler Webserver ist empfohlen, damit die JSON-Datei direkt geladen werden kann:

```powershell
cd QuizMaster
python -m http.server 8080
```

Danach `http://localhost:8080` öffnen. Ohne Server kann je nach Browser auch `index.html` direkt geöffnet werden; in diesem Fall verwendet QuizMaster automatisch den enthaltenen JavaScript-Fragen-Fallback. Für den Online-Modus wird eine Internetverbindung benötigt. Ist die Open Trivia Database nicht erreichbar, startet automatisch ein lokales Allgemeinwissen-Quiz.

## Funktionen

- thematisch gefilterte Fragen aus der Open Trivia Database für neun Themen
- automatische Übersetzung englischer Datenbankfragen ins Deutsche mit lokalem Cache
- fachbezogene Erklärungen aus nachvollziehbarer Berechnung oder der deutschen Wikipedia
- 90 redaktionelle lokale Fragen als automatische Ausfallsicherung
- eigene Fragen über den Administrationsbereich
- zufällige Fragen- und Antwortreihenfolge ohne Duplikate
- Open Trivia Database mit Session-Token und lokalem Fallback
- Lernmodus: Nach drei richtigen Antworten in Folge gilt eine Frage als gelernt
- lokale Statistik mit Erfolgsquote, Themenauswertung und Antwortzeit
- JSON- und CSV-Import/Export
- responsiver Dark Mode und optionaler Light Mode
- vollständige Speicherung von Statistik, Einstellungen und eigenen Fragen im LocalStorage

## Datenformat

Die Datei `data/questions.json` enthält Objekte dieser Form:

```json
{
  "id": "local-1",
  "frage": "Welcher Planet ist der Sonne am nächsten?",
  "antworten": ["Merkur", "Venus", "Erde", "Mars"],
  "richtig": 0,
  "erklaerung": "Merkur bewegt sich auf der innersten Umlaufbahn unseres Sonnensystems.",
  "schwierigkeit": "mittel",
  "thema": "Allgemeinwissen",
  "quelle": "NASA"
}
```

Bei CSV-Dateien lautet die Kopfzeile: `frage,antwort1,antwort2,antwort3,antwort4,richtig,erklaerung,schwierigkeit,thema,quelle`. Der Index der richtigen Antwort liegt zwischen 0 und 3.

## Architektur und Erweiterung

- `js/app.js`: Oberfläche, Navigation und Ereignisbindung
- `js/quiz-engine.js`: zustandslose Quiz-Auswertung
- `js/storage.js`: LocalStorage-Zugriff und Lernlogik
- `js/question-service.js`: lokaler Fragenpool und Antwortmischung
- `js/api-service.js`: Online-API, Entity-Dekodierung und Session-Token
- `js/translation-service.js`: automatische Englisch-Deutsch-Übersetzung und Übersetzungs-Cache
- `js/explanation-service.js`: Rechenerklärungen, Wikipedia-Kurztexte und lokaler Cache
- `js/import-export.js`: validierter CSV-/JSON-Datenaustausch
- `js/ai-provider.js`: vorbereitete Schnittstelle für spätere KI-Anbieter
- `js/config.js` und `config/app-config.json`: zentrale Konfiguration

Ein späterer KI-Adapter erweitert `AIQuestionProvider` und gibt Fragen im dokumentierten Datenformat zurück. Ein zusätzlicher Anbieter lässt sich analog zu `TriviaApiService` implementieren, ohne Quizlogik oder Oberfläche zu verändern.

## Datenschutz

QuizMaster besitzt kein Backend. Statistiken, Lernfortschritt und eigene Fragen verbleiben im Browser des verwendeten Geräts. Die neun Standardthemen und der Online-Modus kommunizieren mit der Open Trivia Database; englische Fragetexte werden zur Übersetzung an MyMemory übertragen. Bei fehlender Verbindung nutzt QuizMaster automatisch den lokalen Fragenpool. Eigene Fragen und persönliche Daten werden nicht übertragen.
