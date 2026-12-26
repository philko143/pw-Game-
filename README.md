# PW Game

Trinkspiel für mehrere Handys. Link öffnen, Namen eintragen, mitspielen. Kein Konto, keine App.

**Spielen:** https://philko143.github.io/pw-Game-/

- Bis zu 12 Leute, jeder am eigenen Handy, dazu Bots
- Ein Main-Spielleiter führt durchs Spiel, Fragen, Malen und Behauptungen gehen reihum
- Die KI macht auf Wunsch Vorschläge, sie stellt keine Fragen
- Vor jeder Runde stimmen alle ab, was als Nächstes kommt
- Eigenes Gesicht aussuchen, Reaktionen auf allen Handys, Zeugnis und Stille-Post-Ketten als Bild teilen
- 23 Spiele, darunter Stille Post, Tauziehen, Der Boden ist Lava, GOON-Keks, Roulette, Pferderennen, Bombe, Kritzelei und die Steuerprüfung, auch mit Punkten statt Alkohol

Alles steckt in `index.html`. Eigene Karten lassen sich dort im Abschnitt „Inhalte“ ergänzen.

Die Handys verbinden sich verschlüsselt über öffentliche MQTT-Server (EMQX, HiveMQ, Eclipse, Mosquitto). KI-Vorschläge kommen von Pollinations, optional von Google Gemini. Dafür gibt es keine Garantie.
