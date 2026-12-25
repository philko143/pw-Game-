# PW Game

Trinkspiel für mehrere Handys. Link öffnen, Namen eintragen, mitspielen. Kein Konto, keine App.

**Spielen:** https://philko143.github.io/letzte-runde/

- Bis zu 12 Leute, jeder am eigenen Handy, dazu 6 Bots
- Toni leitet das Spiel, auf Wunsch mit KI-Karten, oder ihr leitet selbst
- 15 Spiele, darunter Bombe, Kritzelei, Zeit stoppen und Pferderennen, auch mit Punkten statt Alkohol

Alles steckt in `index.html`. Eigene Karten lassen sich dort im Abschnitt „Inhalte“ ergänzen.

Die Handys verbinden sich verschlüsselt über öffentliche MQTT-Server (EMQX, HiveMQ, Eclipse, Mosquitto). KI-Karten kommen von Pollinations, optional von Google Gemini. Dafür gibt es keine Garantie.
