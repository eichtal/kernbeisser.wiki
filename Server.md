# Installation

Diese Dokumentation beschreibt die Einrichtung eines *Testservers* für das Ladenprogramm auf der Basis von Ubuntu Server 16.10. Das Installationsmedium für den Server selbst gibt es bei [Ubuntu](https://www.ubuntu.com/download/server). Während der Installation kann auf Wunsch automatisch ein LAMP-Server installiert werden.

## Apache

1. Bei Bedarf installieren, inklusive Pakete für PHP und MySQL: `apt-get -y install libapache2-mod-php5 php5-mysql`
2. Im Konfigurationsverzeichnis von Apache2 `cd /etc/apache2/sites-enabled` die Datei 000-default.conf editieren `sudo nano 000-default.conf` und dort den Pfad für den DocumentRoot anpassen: `DocumentRoot  /var/www/wordpress`.
3. Apache2 neustarten: `sudo /etc/init.d/apache2 restart`.


### Pretty Permalinks aktivieren

1. Apache Rewrite Module aktivieren: `sudo a2enmod rewrite`, siehe ausführlich das [Ubuntu-Wiki](https://wiki.ubuntuusers.de/Apache/mod_rewrite/)
2. AllowOverride directive in der apache2.conf setzen, mittels `sudo nano /etc/apache2/apache2.conf` im Abschnitt `<Directory /var/www/>` die Direktive `AllowOverride All` setzen.
3. Sicherstellen, dass die Zugriffsrechte für die Datei `/var/www/wordpress/.htaccess` korrekt gesetzt sind. Anzeige mittels `ls -la`, Besitzer sollte `www-data` sein.
4. Server neustarten mittels `sudo /etc/init.d/apache2 restart`

## MySQL
1. Bei Bedarf MySQL-Server installieren: `apt-get -y install mysql-server`
2. Datenbank für Wordpress anlegen. Dazu einloggen `mysql -u root -p` und in der MySQL-Konsole eine neue Datenbank mit Namen "Wordpress" anlegen: `create database wordpress;` Das Semikolon nicht vergessen.
3. Anschließend Datenbanknutzer für Wordpress einrichten: `create user wordpress@localhost identified by 'mein_passwort';`.
4. Dann müssen noch die nötigen Berechtigungen gesetzt werden, für den Testserver einfach pauschal alle Berechtigungen für den Benutzer "wordpress" auf die Datenbank "wordpress": `grant all privileges on wordpress.* to wordpress@localhost;`.
5. Abschließend den Cache leeren und den MySQL-Prompt verlassen: `flush privileges;` und `exit`.

## PHP

## Wordpress

Wordpress kann per Paketmanager installiert werden. Um die aktuellste Version zu nutzen, muss diese manuell installiert werden:

    sudo mkdir -p /var/www
    cd /var/www
    sudo wget https://de.wordpress.org/latest-de_DE.tar.gz
    tar xvfz latest-de_DE.tar.gz

Es werden noch die zusätzlichen Pakete php-gd und libssh2-php(?) benötigt: `apt install php-gd libssh2-php`.

Schließlich die Konfigurationsdatei für Wordpress anlegen: `sudo cp wp-config-sample.php wp-config.php`. Die Datei öffnen und dort die Datenbank eintragen:

     // ** MySQL settings - You can get this info from your web host ** //
     /** The name of the database for WordPress */
     define('DB_NAME', 'wordpress');
     
     /** MySQL database username */
     define('DB_USER', 'wordpress');
     
     /** MySQL database password */
     define('DB_PASSWORD', 'mein_passwort');

Und das Wordpress-Verzeichnis dem Webserver überschreiben:`chown -R www-data:www-data /var/www/wordpress`

Weitere Konfiguration siehe [[Wordpress]]
