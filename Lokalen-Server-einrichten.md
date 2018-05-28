# Installation

Diese Dokumentation beschreibt die Einrichtung eines *Testservers* für das Ladenprogramm auf der Basis von Ubuntu Server 18.04 (Linux) unter [VirtualBox](https://de.wikipedia.org/wiki/VirtualBox). Ein fertiges Image für VirtualBox kann [hier herunterladen werden](https://www.dropbox.com/s/4fbeye1ul2zvg04/WooCommerceTestserver.zip?dl=0). Unbedingt hierzu die Konfigurationshinweise zu VirtualBox weiter unten auf dieser Seite lesen. Der Administrator ist der Nutzer "kernbeisser" mit Passwort "kbb71". Das gilt für das Betriebssystem wie auch für Wordpress und MySQL gleichermaßen.

## Virtuelle Maschine anlegen und Betriebssystem installieren
Zunächst auf dem jeweiligen Rechner [VirtualBox herunterladen](https://www.virtualbox.org/wiki/Downloads) und installieren. Wenn gewünscht, können auch das Extensionpack und Gasterweiterungen für VirtualBox installiert werden. Diese machen die Arbeit mit der virtuellen Maschine etwas bequemer. Anschließend das Installationsmedium für den Server bei [Ubuntu herunterladen](https://www.ubuntu.com/download/server). In VirtualBox eine neue virtuelle Maschine anlegen, als Betriebssystem "Linux 64Bit" auswählen und ansonsten die Standardwerte übernehmen. Als Installationsmedium die heruntergeladene Iso-Datei von Ubuntu angeben. Bei der Serverinstallation können die Standardwerte übernommen werden.

## Virtuellen Netzwerkadapter einrichten

Wenn der Server in einer virtuellen Maschine (VM) unter VirtualBox läuft, kann ein Netzwerkadapter eingerichtet werden, sodass man den Webshop aus dem Browser des Host-Systems heraus nutzen kann. Parallel dazu hat die VM Zugriff auf das Internet, um von dort z.B. Plugins für Wordpress zu laden (siehe ausführlich im [Handbuch von VirtualBox](https://www.virtualbox.org/manual/ch06.html)). Dazu müssen zwei Netzwerkadapter eingerichtet werden, einer für den Zugriff des Testservers aufs Internet, und einen für den Kontakt zum Host:

1. Auf dem Testserver mittels `sudo apt install net-tools` einige hilfreiche Programme zur Netzwerkanalyse installieren. Beim Aufruf von `ifconfig`sollte ein Netzwerkadapter "enp0s3" und die lokale Schleife "lo" angezeigt werden.

2. Die virtuelle Maschine herunterfahren. Hierfür im Testserver einfach `sudo shutdown -h now` eingeben und mit Enter bestätigen.

3. In VirtualBox die virtuelle Maschine mit dem Testserver auswählen und unter "Ändern > Netzwerk" zwei Netzwerk-Adapter einrichten, Adapter 1 ist ein "Host-only Adapter" mit dem Host-only-Netzwerkadapter (standardmäßig "vboxnet0"), Adapter 2 ist angeschlossen an "NAT". Alle sonstigen Einstellungen einfach übernehmen und Testserver neu starten. Die verfügbaren Host-only-Netzwerkadapter können in VirtualBox in der Hauptanwendung im Menü "Datei/Host-only Netzwerk-Manager" eingesehen werden.

4. Im Host-Rechner sollte bei `ifconfig` ein entsprechender Adapter "vboxnet0" auftauchen, standardmäßig unter der Adresse 192.168.56.1. In der VM zeigt ifconfig entsprechend ein Netzwerkinterface unter dem Namen "enp0s3", standardmäßig unter der Adresse 192.168.56.101. Unter dieser Adresse kann der Webshop dann im Browser im Host-Rechner aufgerufen werden. Per Ping sollte sowohl vom Host-Rechner aus die VM erreichbar sein, als auch umgekehrt aus der VM der Host-Rechner unter der IP-Adresse von vboxnet0.

5. Jetzt muss im Testserver noch das zweite Netwerinterface eingerichtet werden, was dann die Verbindung zum Internet wieder herstellt. Dazu im Testserver den Befehl `ifconfig -a` eingeben, um den Namen des zweiten Interfaces zu sehen (standardmäßig "enp0s8"). Anschließend eine Konfigurationsdatei für [netplan](https://netplan.io/) anlegen mittels `sudo nano /etc/netplan/10-virtualbox.yaml` und wie folgt eintragen:

```
network:
  version: 2
    renderer: networkd
    ethernets:
      enp3s0:
        dhcp4: true
      enp0s8:
        dhcp4: true
```

Die Einrückungen je Stufe müssen dabei immer genau zwei Leerzeichen sein. Anschließend den Syntax der Konfigurationsdatei mittels `sudo netplan try` überprüfen und im Erfolgsfall mit `sudo netplan apply` akzeptieren. Jetzt sollten nach Eingabe von `ifconfig` beide Netzwerkadapter angezeigt werden. Die VM sollte sowohl eine Verbindung ins Internet aufbauen können als auch vom Host-Rechner aus erreicht werden können.

Sollte die Netzwerkverbindung zwischen Host und VM zwischendrin unerwartet nicht mehr funktionieren, hilft es oftmals den Host komplett neuzustarten.

## Virtuelle Maschine per Kommandozeile einrichten

Bisher nur kurz angetestet. Könnte ggf. mal nützlich werden, falls man die Erzeugung von Testservern automatisieren möchte.

1. Virtuelle Maschine anlegen: `VBoxManage createvm --name "WooCommerce" --ostype Linux_64 --register`
2. Netzwerkadapter anlegen: `vboxmanage hostonlyif create`
3. Virtuelle Maschine einrichten: `VBoxManage modifyvm "WooCommerce" --memory 1024 --acpi on --boot1 dvd --nic1 hostonly --nic2 nat`
4. Virtuelle Festplatte anlegen: `VBoxManage createhd --filename "WooCommerce.vdi" --size 10000`
5. IDE-Controller anlegen: `VBoxManage storagectl "WooCommerce" --name "IDE Controller"
      --add ide --controller PIIX4`
6. Festplatte der VM zuordnen: `VBoxManage storageattach "WooCommerce" --storagectl "IDE Controller"
      --port 0 --device 0 --type hdd --medium "WooCommerce.vdi"`
7. Installationsmedium einlegen: `VBoxManage storageattach "WooCommerce" --storagectl "IDE Controller"
      --port 0 --device 1 --type dvddrive --medium /full/path/to/iso.iso`
8. Virtuelle Maschine starten: `VBoxHeadless --startvm "WooCommerce"`

siehe ausführlich das [VirtualBox Handbuch](https://www.virtualbox.org/manual/ch07.html).

## Weitere Grundkonfiguration am Server vornehmen
### Zugriff per SSH einrichten
1. SSH-Server per tasksel installieren: `sudo tasksel install openssh-server`
2. Anschließend kann man sich in einem Termin im Host-System (hier im Beispiel auch Linux) per `ssh kernbeisser@192.168.56.101` im Testserver einloggen.

Der Zugriff per SSH ist insbesondere interessant, weil man die virtuelle Maschine auch "headless" starten kann (siehe nächster Abschnitt).

### Headless-Modus nutzen
In der Kommandozeile des Hosts den Befehl `VBoxManage startvm "VM name" --type headless` eingeben. Anschließend kann man sich per SSH in der VM einloggen, ohne das nebenbei ein eigenes Fenster laufen muss.


## LAMP-Server installieren

Am einfachsten geht die Installation der nötigen Komponenten als [LAMP-Server](https://de.wikipedia.org/wiki/LAMP_(Softwarepaket)) über [Tasksel](https://wiki.ubuntuusers.de/tasksel/).

1. Installation von tasksel per `sudo sudo apt install tasksel`.
2. Installation des LAMP-Servers mit dem Befehl `sudo tasksel install lamp-server`
3. Oder starten des Programms per `sudo tasksel` und Auswahl von "LAMP Server" in der Menüoberfläche. Nach Bestätigen mit "Ok" werden alle nötigen Komponenten automatisch installiert.

### Installation testen
Überprüfen der einzelnen Dienste mittels `sudo service apache2 status` und `sudo service mysql status`. Sollte dabei eine Log-Datei geöffnet werden, schließt man diese mittels `:q`. Die Apache-Testseite sollte aus dem Browser des Host-Systems erreichbar sein, indem man in der Adresszeile des Browsers die IP-Adresse des virtuellen Netzwerkadapters eingibt (hier standardmäßig http://192.168.56.101). Die Installation von PHP kann mittels `php -version` geprüft werden. Um das Zusammenspiel von PHP und Apache zu testen, kann eine kleine Testdatei angelegt werden. Dazu mit folgendem Befehl einen Texteditor aufrufen `sudo nano /var/www/html/info.php` und dort die folgenden Zeilen hereinkopieren:
```php
<?php
phpinfo();
```
Dann im Browser des Hostsystems per Adresszeile "http://192.168.56.101/info.php" die Datei aufrufen. Es sollte eine Info-Seite zur PHP-Installation erscheinen.

## Server für Wordpress vorbereiten
### Zusätzliche PHP-Module installieren
Zusätzliche PHP-Module installieren mittels `sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-mysql libapache2-mod-php`. Dies sind einige Standard-Module, die im Zusammenspiel mit Wordpress benötigt werden, ggf. sind einzelne davon auch durch tasksel bereits installiert worden. Weitere kommen je nach genutzten Addons später hinzu.

### Datenbank anlegen
1. Datenbank für Wordpress anlegen. Dazu einloggen `sudo mysql -u root -p`, die Abfrage nach Admin-Kennwort für sudo entsprechend ausfüllen und die Abfrage nach dem Userpasswort für MySQL leer lassen. In der MySQL-Konsole eine neue Datenbank mit Namen "wordpress" anlegen: `create database wordpress;` Das Semikolon am Ende jedes Befehls nicht vergessen.
2. Anschließend Datenbanknutzer für Wordpress einrichten: `create user kernbeisser@localhost identified by 'kbb71';`.
4. Dann müssen noch die nötigen Berechtigungen gesetzt werden, für den Testserver einfach pauschal alle Berechtigungen für den Benutzer "kernbeisser" auf die Datenbank "wordpress": `grant all privileges on wordpress.* to kernbeisser@localhost;`.
5. Abschließend den Cache leeren und den MySQL-Prompt verlassen: `flush privileges;` und `exit;`.

### Wordpress downloaden
Wordpress kann zwar per Paketmanager installiert werden, um die aktuellste Version zu nutzen, muss diese jedoch manuell heruntergeladen werden:

```
cd /var/www
sudo wget https://de.wordpress.org/latest-de_DE.tar.gz
sudo tar -xvzf latest-de_DE.tar.gz
```
Anschließend noch die Rechte an den Dateien auf den Webserver übertragen: `sudo chown -R www-data:www-data /var/www/wordpress`

### Apache konfigurieren

1. Für den Testserver einfach den bereits angelegte virtuellen Host auf das Wordpress-Verzeichnis umleiten. Im Konfigurationsverzeichnis von Apache2 `cd /etc/apache2/sites-enabled` die Datei 000-default.conf editieren `sudo nano 000-default.conf` und dort den Pfad für den DocumentRoot anpassen: `DocumentRoot  /var/www/wordpress`.
2. Apache neustarten: `sudo systemctl reload apache2`.

#### Pretty Permalinks aktivieren

1. Apache Rewrite Module aktivieren: `sudo a2enmod rewrite`, siehe ausführlich das [Ubuntu-Wiki](https://wiki.ubuntuusers.de/Apache/mod_rewrite/)
2. AllowOverride directive in der apache2.conf setzen, mittels `sudo nano /etc/apache2/apache2.conf` im Abschnitt `<Directory /var/www/>` die Direktive `AllowOverride All` setzen.
3. Sicherstellen, dass die Zugriffsrechte für die Datei `/var/www/wordpress/.htaccess` korrekt gesetzt sind. Anzeige mittels `ls -la`, Besitzer sollte `www-data` sein. Ggf. leere Datei neu anlegen, falls sie noch nicht existiert.
4. Server neustarten mittels `sudo systemctl reload apache2`.


## Wordpress konfigurieren
### Basisinstallation
Die Konfigurationsdatei für Wordpress anlegen oder per Assistent anlegen lassen (siehe nächster Schritt).

#### Manuelles Anlegen
Bestehende Konfigurationsdatei kopieren: `sudo cp wp-config-sample.php wp-config.php`. Anschließend die Datei öffnen und dort die oben angelegte Datenbank eintragen:

     // ** MySQL settings - You can get this info from your web host ** //
     /** The name of the database for WordPress */
     define('DB_NAME', 'wordpress');
     
     /** MySQL database username */
     define('DB_USER', 'kernbeisser');
     
     /** MySQL database password */
     define('DB_PASSWORD', 'kbb71');

#### Installation mittels Web-Assistent
1. Die URL http://192.168.56.101/index.php aufrufen und dort die entsprechenden Werte von der MySQL-Konfiguration eintragen und auf der folgenden Seite die Installation starten:

| Feld           | Eingabe      |
| :------------- |:------------ |
| Datenbankname  | wordpress    |
| Benutzername   | kernbeisser  |
| Passwort       | kbb71        |
| Datenbank-Host | localhost    |
| Tabellenpräfix | wp_          |

2. Anschließend die Grundinformationen der Webseite eintragen:

| Feld                | Eingabe        |
| :-------------      |:------------   |
| Titel der Website   | Kassensoftware |
| Benutzername        | kernbeisser    |
| Passwort            | kbb71          |
| Passwort bestätigen | AKTIVIEREN     |
| Deine E-Mail-Adresse| kassensoftware@eichtal.net  |
| Sichtbarkeit für Suchmaschinen | AKTIVIEREN       |

Die E-Mail-Adresse muss für den eigenen Testserver durch eine individuelle Adresse ausgetauscht werden. Ansonsten landen die Nachrichten bei Stefan ;-) Bei Download der fertigen virtuellen Maschine, diese Einstellung daher auch entsprechend ändern unter "Einstellungen > Allgemein > E-Mail-Adresse".

3. Auf "Wordpress installieren" klicken. Anschließend kann man sich bei Wordpress mit den gewählten Zugangsdaten anmelden. 

### Weitere Einstellungen
* Auf der Seite "Plugins" die standardmäßig mitgelieferten Plugins ("Hello Dolly" und "Akismet") löschen.
* Unter "Einstellungen > Allgemein" den Untertitel auf "Testserver" ändern.
* Ggf. unter "Einstellungen > Allgemein > E-Mail-Adresse" eine eigene Admin-E-Mail eintragen.

### WooCommerce installieren
1. Auf die Seite "Plugins > installieren" wechseln.
2. Nach dem Stichwort "WooCommerce" suchen und beim entsprechenden Plugin auf "Jetzt installieren" klicken (aber noch nicht aktivieren).

# Nächste Schritte
Das Grundsystem ist damit installiert. Das Image zum herunterladen spiegelt den hier dokumentierten Stand wieder. Als nächstes geht es darum [[Wordpress]] und die zugehörigen Plugins weiter zu konfigurieren.

## Installierte Komponenten in der virtuellen Maschine

| Software        | Version        | Paketnamen        |
| :-------------  |:------------   |:------------     |
| Ubuntu Server   | 18.04 LTS      |
| Apache          | 2.4.29    | apache2, apache2-bin, apache2-data, apache2-utils   |
| MySQL           | 5.7.22          | mysql-client-5.7, mysql-client-core-5.7, mysql-common, mysql-server     |
| PHP             | 7.2.5            | libapache2-mod-php, php-common, php-curl, php-gd, php-mbstring, php-mysql, php-xml, php-xmlrpc    |
| Wordpress       | 4.9.6          | manuelle Installation    |
| WooCommerce     | 3.4     | Installation über Wordpress   |

## Genutzte Version von VirtualBox

| Software        | Version        | Paketname        |
| :-------------  |:------------   |:------------     |
| VirtualBox      | 5.2            | 5.2.12-122591-Ubuntu-xenial |

## Downloadlink der VM-Datei
Downloadlink: https://www.dropbox.com/s/4fbeye1ul2zvg04/WooCommerceTestserver.zip?dl=0