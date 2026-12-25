# PW Game

Trinkspiel für mehrere Handys. Link öffnen, Namen eintragen, mitspielen. Kein Konto, keine App.

**Spielen:** https://philko143.github.io/pw-Game-/

- Bis zu 12 Leute, jeder am eigenen Handy, dazu Bots
- Ein Main-Spielleiter führt durchs Spiel, Fragen, Malen und Behauptungen gehen reihum
- Die KI macht auf Wunsch Vorschläge, sie stellt keine Fragen
- 17 Spiele, darunter Zuckerguss, Roulette, Pferderennen, Bombe, Kritzelei und die Steuerprüfung, auch mit Punkten statt Alkohol

Alles steckt in `index.html`. Eigene Karten lassen sich dort im Abschnitt „Inhalte“ ergänzen.

Die Handys verbinden sich verschlüsselt über öffentliche MQTT-Server (EMQX, HiveMQ, Eclipse, Mosquitto). KI-Vorschläge kommen von Pollinations, optional von Google Gemini. Dafür gibt es keine Garantie.
