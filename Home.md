# Moritz Tools

Moritz Tools ist eine Sammlung von einigen Python Programmen die entweder eine hilfreiche Funktion haben oder der Unterhaltung dienen.

## Installation

Auf dem Schüler Laufwerk gibt es (fast) immer eine install.bat Datei, führe diese aus und du hast den moritz_tools Ornder in deinen Dokumenten.

## Updates

Jedes mal wenn du dich anmeldest wird kurz eine CMD erscheinen, welche Updates herunterlädt. Du kannst trotzdem manuell update.bat ausführen.

## Programme

### chat.py
Ein einfacher Chat mit simpler GUI. Benutzt eine verschlüsselte JSON Datei am Schüler Laufwerk. Unterstützt Farben (z. B. //red//), Commands (z. B. /reset), Pings (z. B. @person was geht ab) und mehr! Evtl. gibt es eine andere Version vom Chat die in der Entwicklung ist und mehr Features hat, diese wird regelmäßig in die Hauptversion integriert.

### send_to_home.py
Ein einfaches Tool um Nachrichten, Dateien und Ordner über Discord zu versenden. Du musst dafür einen eigenen WebHook erstellen und den Link einfügen. Danach kannst du einfach mit `Shift Rechtsklick > Pfad kopieren > Rechtsklick in CMD` Dateien/Ordner versenden.

### ttt.py
Extrem simples Tic Tac Toe mit kommender Multiplayer Funktionalität.

### pinger.pyw
Ein Hintergrund Programm welches dir erlaubt andere Leute die es auch laufen haben zu pingen.

## Andere Dateien

### generate_sth_sc.py
Generate Send To Home Shortcut muss man einmal ausführen um Send To Home dem Kontextmenü hinzuzufügen (Rechtsklick auf Dateien).

### remove_sth_sc.py
Entfernt den Send To Home Shortcut im Kontextmenü.

### settings.json
Beinhaltet deine WebHook URL und den Namen für den WebHook.

## Interne Dateien

### mt.py
moritz_tools.py beinhaltet einige spezifische Funktionen von moritz_tools

### .gitignore
Beinhaltet eine Liste an Dateien die von Updates usw. ignoriert werden.

### .test_env
Kann selbst erstellt werden (kein Inhalt) um z. B. kennzuzeichen, dass man nicht auf einem Schul PC ist.

### autorun.bat
Diese Datei wird mit jeder Anmeldung ausgeführt und macht die Updates.

### autorun.py
Diese Datei wird von autorun.bat ausgeführt und generiert u. A. die install.bat Datei für andere (noch nicht) Benutzer.

### install.bat
Installiert moritz_tools und alle Bibliotheken und fügt den C Compiler dem Pfad hinzu, sodass man Visual Studio Code mit C benutzen kann.

### requirements.txt
Eine Liste mit allen Abhängigkeiten

### ttt.txt
Die Tic Tac Toe "GUI"

## Interne Ordner

### .venv
Beinhaltet alle heruntergeladene Bibliotheken und die Python exe.

### __pycache__
Beinhaltet die gecachte Version von mt.py und allen anderen selbstgeschriebene Bibliotheken.

### .vscode
Beinhaltet settings.json für die Visual Studio Code Einstellungen im Projekt.