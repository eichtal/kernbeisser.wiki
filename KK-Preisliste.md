# Import der KK-Preisliste in die Ladensoftware

## Eigenschaften und Struktur der KK-Preisliste

Kornkraft (KK) stellt regelmäßig eine Preisliste als Textdatei bereit, die in die Ladensoftware importiert werden muss. Auf der Seite von WooCommerce ist dafür ein entsprechendes Plugin für den CSV-Import nötig.

Die KK-Preisliste liegt im Zeichensatz Westeuropa DOS/OS2-850/International vor und ist im Format CSV angelegt. Als Trenner zwischen den einzelnen Spalten innerhalb einer Zeile dient ein Semikolon.

Die Bedeutung der einzelnen Spalten, vermutlich wie folgt:

    Spalte:   Bedeutung:
    1         Kornkraft-Artikelnr.
    5         Barcode
    7         Artikelname
    11        Erzeuger
    22        Gebindestring
    23        Gebindegröße
    24        Packungsmenge
    27        Einzelpfand-Verweis (Kornkraft-Artikelnr. des Einzelpfandes)
    27        Kistenpfand-Verweis
    34        MWSt (1 entspricht 7%)
    38        Netto-Einzelpreis

Beispieleinträge aus der KK-Preisliste:

## Import in LibreOffice Calc

Die CSV-Datei kann in LibreOffice importiert und bearbeitet werden.

