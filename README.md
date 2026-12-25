# PW Game

Trinkspiel für mehrere Handys. Link öffnen, Namen eintragen, mitspielen. Kein Konto, keine App.

**Spielen:** https://philko143.github.io/letzte-runde/

- Bis zu 12 Leute, jeder am eigenen Handy, dazu Bots
- Der Spielleiter wechselt reihum, stellt die Fragen und sucht das nächste Spiel aus
- Die KI macht auf Wunsch Vorschläge, sie stellt keine Fragen
- 17 Spiele, darunter Roulette, Pferderennen, Bombe, Kritzelei und die Steuerprüfung, auch mit Punkten statt Alkohol

Alles steckt in `index.html`. Eigene Karten lassen sich dort im Abschnitt „Inhalte“ ergänzen.

Die Handys verbinden sich verschlüsselt über öffentliche MQTT-Server (EMQX, HiveMQ, Eclipse, Mosquitto). KI-Vorschläge kommen von Pollinations, optional von Google Gemini. Dafür gibt es keine Garantie.
