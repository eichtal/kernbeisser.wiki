Bei dem Hosting-Anbieter [Uberspace](https://uberspace.de/) ist ein Testserver eingerichtet, der frei über das Internet zugänglich ist. Anders als die Konfiguration für den lokalen Testserver, sind hier daher bereits verschiedene Sicherheitsmaßnahmen vorgesehen.

Der User bei Uberspace heißt "kbtest". Der Server ist unter der Adresse https://kbtest.aldebaran.uberspace.de/wordpress/ zu erreichen. Die Einrichtung erfolgt grundsätzlich wie hier beschrieben https://wiki.uberspace.de/cool:wordpress

Zugriff auf die Datenbank per Weboberfläche ist über Adminer möglich: https://adminer.aldebaran.uberspace.de/

Davon abweichend sind in der Konfigurationdatei von Wordpress (wp-config.php) folgende Änderungen vorgenommen:
* Datenbanktabellenpräfix: wp_kbtest1_
* Wordpress-Debug-Modus: true
* Editor und Installation sowie Updates für Themes und Plugins sind deaktiviert
* Zugriff und Login nur über SSL

Erläuterungen hierzu unter https://codex.wordpress.org/Editing_wp-config.php

Die Konfigurationsdatei ist im Ordner Testserver/Uberspace-Testserver hinterlegt.

# Nutzung
## Nutzer
Der Admin-Nutzer ist bei Stefan hinterlegt.

## Backup anlegen
Vor Änderungen am Testserver ist immer ein Backup anzulegen. Hierfür liegt im Verzeichnis ~/wp_backup ein Skript `wpbackup.sh`. Dieser legt einen Datenbank-Dump an und kopiert diesen in das Wordpressverzeichnis. Anschließend wird das komplette Wordpress-Verzeichnis in ein Archiv kopiert, gepackt und im Order ~/wp_backup hinterlegt. Das Skript erwartet ein Kürzel oder Stichwort als Eingabe. Dieses wird dann im Dateinamen des Archivs integriert. Hier sollte ein Wort gewählt werden, was das angelegte Backup kurz charakterisiert: `./wpbackup.sh erstinstallation`. Nach Abschluss der Arbeiten ist auf gleichem Wege ebenfalls ein Backup anzulegen. Bei wichtigen Änderungen ist das Backup dann zusätzlich hier im Repository einzuchecken. Der Backup-Skript liegt im Ordner Testserver/Uberspace-Testserver. Standardmäßig wird die wp-config.php nicht mitgespeichert im Backup, da hier Passwörter hinterlegt sind. Mit dem Schalter "wp-config" kann diese in das Backup eingeschlossen werden, z.B. `./wpbackup erstinstallation wp-config`. Backups, welche die wp-config einschließen, dürfen (zumindest solange die Passwörter und Hashes enthalten sind) logischerweise nicht im öffentlichen Repository landen.

## Installation/Updates von Plugins und Themes
Diese Funktionen sind standardmäßig für alle Nutzer und Admins deaktiviert. Zunächst ist daher die entsprechende Zeile in der wp-config.php auf "false" zu setzen `define('DISALLOW_FILE_MODS', false);` Anschließend Wordpress neu laden und Änderungen vornehmen. Nach Abschluss der Arbeiten ist die Sperre wieder zu aktivieren.


