# Zahlo

Eine Mathe-Übungs-App für Kinder. Rechenarten (Plus, Minus, Mal, Geteilt), Zahlenraum, Einmaleins-Reihen und Schwierigkeit einstellen, dann die Aufgaben-Liste lösen und Zahlo mit richtigen Ergebnissen füttern.

- Tipp-Knopf mit Rechenweg, der das Ergebnis nicht verrät
- Zahlo liest seine Sprüche vor (Stimme des Browsers)
- Alles steckt in einer einzigen `index.html`, ohne Build-Schritt

## Stimme

Zahlos Sprüche liegen als Aufnahmen im Ordner `audio/`. Sie wurden mit [Piper](https://github.com/rhasspy/piper) und der deutschen Stimme „Kerstin“ erzeugt (Trainingsdaten unter CC0) und leicht in der Tonhöhe angehoben. `audio/clips.json` ordnet jedem Satz seine Datei zu. Fehlt ein Satz, spricht die Stimme des Geräts.
