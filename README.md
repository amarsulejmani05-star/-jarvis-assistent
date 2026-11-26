# -jarvis-assistent
Mein eigener KI-Assistent Jarvis
A.R.V.I.S. – iPhone-Webversion

## Enthalten
- Deine ursprüngliche JARVIS-Oberfläche und lokale Aufgaben/Termine
- Ruhigere, tiefere Sprachausgabe (soweit iOS-Stimmen verfügbar sind)
- KI-Chat und Websuche über einen sicheren Node-Server
- Echtes Wetter über Open-Meteo (Ort in SYSTEM einstellbar)
- Apps/Webseiten öffnen (keine vollständige Fernsteuerung anderer iPhone-Apps)
- Kalender als .ics exportieren

## Start (mit Hilfe einer erwachsenen Person)
1. Node.js 20 oder neuer auf einem Computer installieren.
2. Diesen Ordner auf den Computer kopieren.
3. Einen OpenAI-API-Schlüssel auf dem Server als Umgebungsvariable `OPENAI_API_KEY` setzen. Den Schlüssel niemals in die HTML-Datei oder in einen Chat kopieren. API-Nutzung kann Geld kosten; vorher Kosten und Limits mit einer erwachsenen Person prüfen.
4. Im Ordner `node server.js` starten.
5. Auf dem iPhone dieselbe lokale Netzwerkadresse des Computers mit `:3000` im Safari öffnen. Für Zugriff außerhalb des Heimnetzes ist ein sicher gehosteter HTTPS-Server nötig.
6. In SYSTEM kannst du den KI-Endpunkt (`/api/chat`) und den Wetter-Ort ändern.

## Grenzen auf dem iPhone
- Die Spracherkennung per Browser hängt von iOS/Safari-Version und Berechtigungen ab. Falls MIC nicht funktioniert, verwende Texteingabe oder öffne die Seite in einem Browser, der Web Speech Recognition unterstützt.
- Browser-JavaScript darf andere iPhone-Apps nicht beliebig bedienen. Die APPS-Seite öffnet nur unterstützte Webseiten/Links.
- Termine werden zunächst lokal in JARVIS gespeichert. Über „Kalender exportieren“ kannst du eine .ics-Datei in Apples Kalender importieren.
- Für KI und Websuche ist eine Internetverbindung und ein eingerichteter Server erforderlich.
