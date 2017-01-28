# Daten revisionssicher speichern

z.B. mit OpenArchive: http://www.openarchive.net/start
https://www.bitfarm-archiv.com/

MySQL Archive Storage Engine? https://en.wikipedia.org/wiki/MySQL_Archive

MariaDB und Audit Plugin? https://mariadb.com/kb/en/mariadb/about-the-mariadb-audit-plugin/

Hash und Timestamp berechnen? http://stackoverflow.com/questions/3990388/how-to-sign-data-in-mysql-database-revision-safe-trusted-timestamping

Historie aller DB-Änderungen mitschreiben: http://stackoverflow.com/questions/12563706/is-there-a-mysql-option-feature-to-track-history-of-changes-to-records

# GoBD
Ausführliche Darstellung anhand der Software OderSprinter: http://www.ordersprinter.de/rechtliches.php

## Nötige Änderungen in WooCommerce
- Funktion zum nachträglichen Bearbeiten von Bestellungen deaktivieren
- Funktion zum Löschen von Bestellungen deaktivieren
- neue Funktion zur Rückgabe von Artikeln
- neue Funktion zur Mitprotokollierung der Guthabeneinzahlungen
- Erzeugung von Z-Bericht und weiteren Protokollen/Bons
- Mitprotokollierung der Änderung von Stammdaten (Artikelpreise, Anlegen/Löschen von Kundenkonten)
- ...?