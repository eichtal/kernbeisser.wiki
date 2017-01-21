bei Uberspace
User kbtest

https://kbtest.aldebaran.uberspace.de/wordpress/


Einrichtung grundsätzlich wie hier beschrieben: https://wiki.uberspace.de/cool:wordpress

Davon abweichend in der wp-config:

Datenbanktabellenpräfix: wp_kbtest1_
Wordpress-Debug-Modus: true
define( 'SCRIPT_DEBUG', true );

/* Deaktivierung des Editors für Themes und Plugins */
define( 'DISALLOW_FILE_MODS', true );

define( 'FORCE_SSL_ADMIN', true );

Erläuterung, siehe https://codex.wordpress.org/Editing_wp-config.php

Wordpress-Installation sichern: https://www.klebsattel.de/2013/08/wordpress-blog-bei-uberspace-sichern/
