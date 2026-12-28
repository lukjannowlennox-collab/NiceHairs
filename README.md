# NiceHairs für Windows

NiceHairs speichert die letzten 15 Sekunden bis 5 Minuten deines Spiels als MP4 auf deinem PC. Wähle Auflösung, FPS und deine Clip-Tasten in der App. Standardmäßig versucht NiceHairs zuerst **Alt + S**.

**[Setup für Windows x64 herunterladen](https://github.com/lukjannowlennox-collab/NiceHairs/releases/latest/download/NiceHairs-Setup.exe)** · [Website](https://nicehairs.scholarlyapron512.chatgpt.site/) · [Alle Versionen](https://github.com/lukjannowlennox-collab/NiceHairs/releases)

## Pflichtupdate auf 0.3.0

- **Version 0.2.0** zeigt bei der nächsten erfolgreichen Updateprüfung „Update erforderlich“. Klicke auf **Jetzt aktualisieren**. Die manuelle Prüfung findest du unter **Einstellungen → Start & Beenden → Erneut prüfen**.
- **Version 0.1.0** hat noch keine Updateprüfung. Beende NiceHairs per Rechtsklick auf das Symbol neben der Uhr und starte einmal das aktuelle Setup.

Gespeicherte Clips und Einstellungen bleiben erhalten. Die App prüft die signierte Versionsdatei und die Prüfsumme des Downloads. Zum Aufnehmen braucht NiceHairs FFmpeg. Falls es fehlt, bietet das Setup die Installation über WinGet an.

## Wann wird aufgenommen?

Ab 0.3.0 startet Replay standardmäßig automatisch, auch beim optionalen Windows-Autostart. Es puffert den Hauptmonitor und die gewählten Audioquellen lokal. Das Mikrofon ist bei einer neuen Installation aus. Bereits gewählte Audioeinstellungen bleiben erhalten.

- **Replay stoppen** beendet den Puffer für die laufende Sitzung.
- Unter **Einstellungen → Start & Beenden** kannst du den automatischen Replay-Start abschalten.
- Das **X** minimiert NiceHairs. Ein laufendes Replay bleibt aktiv. Zum Beenden klickst du mit der rechten Maustaste auf das Symbol neben der Uhr und wählst **NiceHairs beenden**.
