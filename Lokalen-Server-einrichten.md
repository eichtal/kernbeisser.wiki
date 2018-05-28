# Installation

Diese Dokumentation beschreibt die Einrichtung eines *Testservers* für das Ladenprogramm auf der Basis von Ubuntu Server 18.04. Das Installationsmedium für den Server selbst gibt es bei [Ubuntu](https://www.ubuntu.com/download/server).

Ein fertiges Image für VirtualBox kann hier herunterladen werden: ###tbd
Siehe hierzu die Konfigurationshinweise zu VirtualBox weiter unten auf dieser Seite. Der Administrator ist "kernbeisser" mit Passwort "kbb71". Das gilt für das Betriebssystem wie auch für Wordpress gleichermaßen.

## LAMP-Server installieren

Am einfachsten geht die Installation der nötigen Komponenten als [LAMP-Server](https://de.wikipedia.org/wiki/LAMP_(Softwarepaket)) über [Tasksel](https://wiki.ubuntuusers.de/tasksel/).

1. Installation von tasksel per `sudo sudo apt install tasksel`.
2. Installation des LAMP-Servers mit dem Befehl `sudo tasksel install lamp-server`
3. Oder starten des Programms per `sudo tasksel` und Auswahl von "LAMP Server" in der Menüoberfläche. Nach Bestätigen mit "Ok" werden alle nötigen Komponenten automatisch installiert.

### Installation testen
Überprüfen der einzelnen Dienste mittels `sudo service apache2 status` und `sudo service mysql status`. Sollte dabei eine Log-Datei geöffnet werden, schließt man diese mittels `:q`.

### Zusätzliche PHP-Module
Zusätzliche PHP-Module installieren mittels `sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-mysql`. Dies sind einige Standard-Module, die im Zusammenspiel mit Wordpress benötigt werden. weitere kommen je nach genutzten Addons hinzu.

## Apache

1. Bei Bedarf installieren, inklusive Pakete für PHP und MySQL: `apt-get -y install libapache2-mod php-mysql` (Apache2 wird ggf. automatisch mitinstalliert).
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

## Wordpress

Wordpress kann per Paketmanager installiert werden. Um die aktuellste Version zu nutzen, muss diese manuell installiert werden:

    cd /var/www
    sudo wget https://de.wordpress.org/latest-de_DE.tar.gz
    tar -xvzf latest-de_DE.tar.gz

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

## VirtualBox

Wenn der Server in einer virtuellen Maschine unter VirtualBox läuft, kann ein Netzwerkadapter eingerichtet werden, sodass man den Webshop aus dem Browser des Host-Systems nutzen kann. Parallel dazu hat die VM Zugriff auf das Internet, um von dort z.B. Plugins für Wordpress zu laden:

1. In VirtualBox unter `Datei > Einstellungen > Netzwerk` im Reiter "Host-only Netzwerk" einen Adapter hinzufügen durch Klicken auf das Plus am rechten Rand. Standardeinstellungen übernehmen, DHCP-Server sollte aktiviert sein.
2. Die virtuelle Maschine mit dem Server auswählen und unter `Ändern > Netzwerk` zwei Netzwerk-Adapter einrichten, Adapter 1 ist ein "Host-only Adapter" (unter Name den entsprechenden Adapter wählen (standardmäßig "vboxnet0")), Adapter 2 ist angeschlossen an "NAT".
3. Im Server innerhalb der virtuellen Maschine die Adapter entsprechend in `/etc/network/interfaces` eintragen.

Dazu die folgenden Zeilen ergänzen bzw. ändern:

    # The primary network interface
    auto enp0s3
    iface enp0s3 inet dhcp

    # The secondary network interface
    auto enp0s8
    iface enp0s8 inet dhcp

Im Host-Rechner sollte bei `ifconfig` ein entsprechender Adapter "vboxnet0" auftauchen, standardmäßig unter der Adresse 192.168.56.1. In der VM zeigt ifconfig entsprechend einen Adapter unter dem Namen "enp0s3", standardmäßig unter der Adresse 192.168.56.101. Unter dieser Adresse kann der Webshop dann im Browser im Host-Rechner aufgerufen werden. Sollte die Netzwerkverbindung zwischen Host und VM zwischendrin unerwartet nicht mehr funktionieren, hilft es oftmals den Host komplett neuzustarten.