# SC Mining Assistant

Kostenloses Windows-Programm für Miner in Star Citizen. Es liest den Mining-Bildschirm mit, rechnet und zeigt das Ergebnis als Overlay über dem Spiel. Im Spiel selbst löst es nichts aus.

**[⬇ Neueste Version herunterladen](https://github.com/ZenEiby/SC-Mining-Assistant/releases)**

## Was es kann
- **Stein bewerten:** knackbar oder nicht, passende Laserleistung in Prozent, geschätzter Wert
- **Gadgets und Module** in die Rechnung einbeziehen
- **Raffinerie:** Station mit dem höchsten Erlös für die ganze Ladung und die nächstgelegene
- **Zusammen minen:** Schiff, Laser und Fracht der Gruppe sehen, große Steine gemeinsam berechnen
- **Ertrag aufteilen**, auch für frühere Sessions und für Erz, das schon in der Raffinerie liegt

## Installieren
1. ZIP herunterladen und den **ganzen Ordner** entpacken.
2. `SC Mining Assistant.exe` starten. Die Datei ist nicht signiert, deshalb kann Windows beim ersten Start warnen.
3. Im Spiel unter *Options > Comms, FOIP, VR & Head Tracking* **Game Telemetry** auf *Yes* stellen und die Passphrase kopieren.
4. Im Tool unter *Einstellungen* einfügen und auf *Verbinden* klicken.

Mehr steht in der Anleitung (PDF) im Ordner.

## Grenzen
- Alle Ergebnisse sind Schätzungen.
- **Prospector:** am besten bei 3440 × 1440. Bei kleiner Auflösung werden Zahlen öfter falsch gelesen.
- **MOLE:** in Erprobung (vorderer und rechter Turm mit Arbor MH2).
- **Golem:** in Erprobung (Pitman-Laser). Je nach Anzeige werden die Werte erst gelesen, wenn ein Stein anvisiert ist.
- Das Overlay braucht das Spiel im rahmenlosen Fenster (Borderless).

## Deine Daten
- Die Telemetrie des Spiels bleibt auf deinem PC.
- Nur wenn du selbst eine Gruppe eröffnest oder ihr beitrittst, gehen Name, gewähltes Schiff, Laser, Module, Gadgets, Fracht, eingetragener Erlös und der letzte Stein an deine Gruppe und ihren Server. *Gruppe verlassen* beendet das. Der Server speichert davon nichts dauerhaft, außer Name und Kennung bei einer Sperre oder Ernennung zum Admin/Mod.
- Preise und Spieldaten werden von api.star-citizen.wiki und api.uexcorp.space geladen.

## Fragen, Fehler, Datenschutz
Bitte über [Issues](https://github.com/ZenEiby/SC-Mining-Assistant/issues). Diese Seite ist öffentlich: keine Passphrase und keine privaten Daten posten.

---
Inoffizielles, kostenloses Hobbyprogramm. Es ist unabhängig und wird von Roberts Space Industries oder Cloud Imperium Games weder unterstützt noch empfohlen. Lizenzen der verwendeten Bausteine liegen im Ordner `LIZENZEN`.
