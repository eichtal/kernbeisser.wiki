# Import der KK-Preisliste in die Ladensoftware

## Eigenschaften und Struktur der KK-Preisliste

Kornkraft (KK) stellt monatlich(?) eine Preisliste als Textdatei bereit (z.B. KK-Preisliste 2017-01.bnn), die in die Ladensoftware importiert werden muss. Auf der Seite von WooCommerce ist dafür ein entsprechendes Plugin für den CSV-Import nötig.

Die KK-Preisliste liegt im Zeichensatz Westeuropa DOS/OS2-850/International vor und ist im Format CSV angelegt. Als Trenner zwischen den einzelnen Spalten innerhalb einer Zeile dient ein Semikolon.

Die Bedeutung der einzelnen Spalten ist vermutlich wie folgt:

    Spalte:   Bedeutung:
     1 / A    Kornkraft-Artikelnr.
     5 / E    Barcode
     6 / F    Weiterer Barcode?
     7 / G    Artikelname
    11 / K    Erzeuger (SÖB, KK, DEH, GLM, DFL, ÖMA…)
    13 / M    Herkunftsland
    14 / N    Anbauverband/Ökosiegel/konventionell
    22 / V    Gebindestring
    23 / W    Gebindegröße
    24 / X    Packungsmenge
    27 / AA   Einzelpfand-Verweis (Kornkraft-Artikelnr. des Einzelpfandes)
    27 / AA   Kistenpfand-Verweis (27 oder 28?)
    34 / AH   MWSt (1 entspricht 7%)
    36 / AJ   Bruttopreis/empfohlener Verkaufspreis
    38 / AL   Netto-Einzelpreis

Beispieleinträge aus der KK-Preisliste:

    5145;A;20161102;;4008471507031;;Vanillepudding;;;;SÖB;;D;DB;;10;200;2;5;;;6 x 150 g;6;150 g;1;N;;;;1,98;;;;1;;0,69;;0,46;N;;;;;;;;;;;;;;;;;;;;;;F;;;;;kg;6,667
    28205;A;20161102;;4000430002717;;Buchweizen Nudeln;;;;WER;;D;C%;;249;600;6;28;;1;8 x 200 g;8;200 g;1;N;;;;2;;;;1;;2,79;;1,78;J;;;;;;;;;;;;;;;;;;;;;;T;;;;;kg;5
    50226;A;20151102;;4015533022289;;Bio Zisch Mate;;;;VOE;;D;C%;;233;1200;11;50;;1;12 x 0,33 l;12;0,33 l;1;N;99926;99910;;8,93;;;;2;;0,99;;0,6;J;;;;;;;;;;;;;;;;;;;;;;T;;;;;l;3,03
    61390;A;20160219;;4019886000239;;Handspülmittel Lemon;;;;SOD;;D;WP;;9999;1500;12;61;;1;6 x 0,5 l;6;0,5 l;1;N;;;;3,5;;;;2;;2,39;;1,4;J;;;;;;;;;;;;;;;;;;;;;;W;;;;;l;2
    600804;A;20150504;;4021457613571;;basis Feuchtigkeitscreme;;;;LAV;;D;NK;;291;1400;12;60;;1;1 x 50 ml;1;50 ml;1;N;;;;0,071;;;;2;;7,99;;4,41;N;;;;;;;;;;;;;;;;;;;;;;W;;;;;100 ml;2

Die alte Ladensoftware importiert nur die Spalten 1 Kornkraft-Artikelnr., 5 Barcode, 7 Artikelname, 11 Erzeuger, 22 Gebindestring, 23 Gebindegröße, 24 Packungsmenge, 27 Einzelpfand-Verweis, 27(?) Kistenpfand-Verweis, 34 Mehrwertsteuer, 38 Netto-Einzelpreis

Der Grundpreisfaktor dient dazu aus der Gebindegröße und dem Verkaufspreis den Grundpreis (also Preis je 100g, je kg).

## Import in LibreOffice Calc

Die CSV-Datei kann in LibreOffice importiert und manuell bearbeitet werden. Dazu über "Datei > Öffnen…" die CSV-Datei auswählen. Bei den folgenden Einstellungen folgendes auswählen:
* Zeichensatz: Westeuropa (DOS/OS2-850/International)
* Ab Zeile: 2
* Trennoptionen: getrennt, nur "Semikolon" auswählen

## Import in WooCommerce

mittels Plugin, die KK-Preisliste muss ggf. mittels eines kleinen Skripts umformatiert und mit Zusatzinfos angereichert werden, bevor es in WooCommerce importiert werden kann