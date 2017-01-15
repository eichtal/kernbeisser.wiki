# Installation

Diese Dokumentation beschreibt die Einrichtung eines *Testservers* für das Ladenprogramm auf der Basis von Ubuntu Server 16.10.

## Apache

### Pretty Permalinks aktivieren

1. Apache Rewrite Module aktivieren: `sudo a2enmod rewrite`, siehe ausführlich das [Ubuntu-Wiki](https://wiki.ubuntuusers.de/Apache/mod_rewrite/)
2. AllowOverride directive in der apache2.conf setzen, mittels `sudo nano /etc/apache2/apache2.conf` im Abschnitt `<Directory /var/www/>` die Direktive `AllowOverride All` setzen.
3. Sicherstellen, dass die Zugriffsrechte für die Datei `/var/www/wordpress/.htaccess` korrekt gesetzt sind. Anzeige mittels `ls -la`, Besitzer sollte `www-data` sein.
4. Server neustarten mittels `sudo /etc/init.d/apache2 restart`

## MySQL

## PHP

## Wordpress

siehe [[Wordpress]]
