# Beschreibung der Basisfunktionalitäten (für Kokkos)

### Diese User Stories wurden als Muss-Anforderungen eingestuft.

<b>Ladendienstsession starten und beenden</b><br/>Als Ladendienst möchte ich eine Ladendienstsession unter meinem Namen und mit dem aktuellen Datum starten und beenden können , um den Nachweis zu haben, wer den Ladendienst durchgeführt hat<br/><em>Anmerkungen:</em><br/>Abbrechen auch nötig? Oder unerlaubt? Theoretisch ist Ladendienst auch anonym möglich, man könnte auf Papier festhalten, wer Ladendienst gemacht hat Ladendienstsession = Eine Menge von Einkäufen

<b>Ladendienstsession weitere Personen</b><br/>Als Ladendienst möchte ich dieser Ladendienstsession einen zweiten (und dritten, usw.) Namen zuordnen können, um Nachweis für den Fall, dass 2 Mitglieder zusammen, 2 Mitglieder nacheinander oder ein PM mitgemacht hat<br/><em>Anmerkungen:</em><br/>Die Zuordnung von Namen zur Session sollte auch noch nachträglich möglich sein, z.B. ggf. nur am Ende oder jederzeit. Ist aber keine "Muss"-Anforderung. Die weiteren Personen können auch auf Papier dokumentiert sein, oder im Kalender, s. auch "Einkauf Terminkalender"

<b>Anzeige Kassensoll</b><br/>Als Ladendienst möchte ich entweder beim Starten und Beenden der Session das Kassen-Soll automatisch angezeigt bekommen oder es aufrufen können, um Kassen-Ist und Kassen-Soll vergleichen zu können<br/><em>Anmerkungen:</em><br/>Kasse = der Geldbetrag, der in der Metallkasette ist Mindestens beim Starten und beim Beenden

<b>Kassenstand korrigieren</b><br/>Als Ladendienst möchte ich bei Differenzen von Kassen-Ist und Kassen-Soll das von mir ermittelte Ist eingeben können, um damit die Differenz einer Person /Ladendienstsession / einem Zeitraum zugeordnet werden kann<br/><em>Anmerkungen:</em><br/>Schön wäre bei festgestellten Differenzen, wenn ein Hinweis erscheint, dass dies als Info an die Buchhaltung zu geben ist 

<b>Kassen-Entnahme für Bank</b><br/>Als Ladendienst möchte ich eingeben können, wie viel Geld ich aus der Kassen nehme, um es aufs Konto einzuzahlen, um damit der nächste Ladendienst weiß, wie viel Geld in der Kasse sein müsste

<b>Einkauf</b><br/>Als Ladendienst möchte ich Einen Einkauf starten, abbrechen und beenden können, um <br/><em>Anmerkungen:</em><br/>Einkauf = Vorgang, bei dem Artikel mit Preis einer Liste zugeordnet werden; die Liste ist optimalerweise einem Mitglied zugeordnet; die Preise werden addiert; der Vorgang endet mit dem Bezahlen

<b>Einkauf für jemand anderen</b><br/>Als Ladendienst möchte ich Einen Einkauf einem Mitglied zuordnen können, um damit der Betrag vom Mitgliedskonto abgezogen werden kann<br/><em>Anmerkungen:</em><br/>Ist es rechtlich so, dass nur Mitglieder in einer Genossenschaft einkaufen dürfen? Wenn nicht, wäre es ggf. auch bedenkenswert, einen Einkauf ohne Mitgliedszuordnung zu ermöglichen …?

<b>Einkauf Barcodescanner</b><br/>Als Ladendienst möchte ich Artikel aus der Artikelliste mit dem zugehörigen Preis einem Einkauf zuordnen können (Barcode scannen), um <br/><em>Anmerkungen:</em><br/>bei mehreren gleichartigen Artikeln möglichst mit Anzahl

<b>Einkauf nach Gewicht</b><br/>Als Ladendienst möchte ich einem Artikel aus der Artikelliste eine Mengenangabe (Gewicht) zuordnen können und den entsprechenden Preis erhalten, um <br/><em>Anmerkungen:</em><br/>z. B. Käse

<b>Einkauf automatischer Pfand</b><br/>Als Ladendienst möchte ich dass Pfand automatisch eingerechnet wird, um 

<b>Einkauf Pfandrückgabe</b><br/>Als Ladendienst möchte ich dass Pfand-Geld zurückgegeben werden kann, also der Betrag vom Gesamtpreis abgezogen wird, um 

<b>Artikelrabatt</b><br/>Als Ladendienst möchte ich für einen Artikel einen Rabat festlegen können, um 

<b>Einkauf (Vorbestellung)</b><br/>Als Ladendienst möchte ich für einen Artikel (Gebinde) festlegen, dass es sich um eine Vorbestellung handelt und den entsprechend reduzierten Preis erhalten, um <br/><em>Anmerkungen:</em><br/>Ist das nicht im Prinzip eine Form des Rabats? … und könnte dann ähnlich behandelt werden?

<b>Einkauf Artikelrückgabe</b><br/>Als Ladendienst möchte ich Artikel zurückgegeben werden können und der Preis vom Gesamtbetrag abgezogen wird, um <br/><em>Anmerkungen:</em><br/>z. B. wegen Schimmel

<b>Einkauf freier Artikel</b><br/>Als Ladendienst möchte ich Einen Artikel erfassen können, der sich nicht in der Artikelliste befindet, um damit der Artikel gekauft werden kann<br/><em>Anmerkungen:</em><br/>Name, Nettopreis, Mehrwertsteuersatz >> Aktuell werden solche Artikel dadruch nicht in die Artikelliste aufgenommen, sondern irgendwie nur dem aktuellen Einkauf zugeordnet

<b>Einkauf Guthaben Bareinzahlung</b><br/>Als Ladendienst möchte ich beim Bezahlen einstellen können, ob bar bezahlt wird oder der Gesamtbetrag vom Guthaben abgezogen werden soll, um 

<b>Einkauf Bon</b><br/>Als Ladendienst möchte ich auswählen können, ob ein Bon gedruckt werden soll oder nicht, um <br/><em>Anmerkungen:</em><br/>A5 und A4 Papier auswählen 

<b>Mitgliederliste Probemitglied ohne Guthabenüberziehung</b><br/>Als Ladendienst möchte ich bei einem Mitglied sehen, ob es PM ist, um Guthabenüberziehung nicht zu erlauben<br/><em>Anmerkungen:</em><br/>oder Guthabenüberziehung technisch verhindern

<b>Mitgliederliste Probemitglied erfassen</b><br/>Als Ladendienst möchte ich Mitgliederdaten anlegen können, um neue Problemitglieder aufnehmen zu können<br/><em>Anmerkungen:</em><br/>Theoretisch auch denkbar, dass Mitgliederdaten "geheimer/ geschützter" sind und nicht von jedem Ladendienst bearbeitet werden können wenn Einkauf auch ohne Zuordnung möglich ist …?

<b>Mitgliederliste Datenänderung</b><br/>Als Ladendienst möchte ich Mitgliederdaten ändern können, um um z. B. Guthabeneinzahlungen von Mitgliedern erfassen zu können<br/><em>Anmerkungen:</em><br/>s. o. (Adressen, Telefon, Dienst, Soli, Guthaben)
<br/>=> Vermischung mehrerer Use Cases: Guthaben muss über entspr. Plugin geregelt werden. Soli geht vermutlich z.B. über entsprechende Rollen und Booster Plugin „Price based on User Role“: https://booster.io/features/woocommerce-price-by-user-role/?utm_source=module_documentation&utm_medium=dashboard_link&utm_campaign=booster_documentation
Adressen, Telefon, Dienst hat erstmal nix in der Kasse zu suchen, oder?

<b>Mitgliederliste Auszahlung von Auslagen</b><br/>Als Ladendienst möchte ich Sonderzahlungen an ein Mitglied auszahlen oder dem Konto gutschreiben, um extern getätigte Einkäufe abrechnen zu können<br/><em>Anmerkungen:</em><br/>z. B. Druckerpatrone

# Beschreibung erweiterter Funktionen

### Diese User Stories wurden als Soll-Anforderungen eingestuft.

<b>Einkauf Probemitglied</b><br/>Als Ladendienst möchte ich bei einer Zuordnung sehen, ob ein Mitglied PM ist, um 

<b>Einkauf rabattieren</b><br/>Als Ladendienst möchte ich nachträglich einen Rabat auf einen Artikel eingeben können, um <br/><em>Anmerkungen:</em><br/>z. B. wegen Alter, MhD

<b>Bon nachträglich drucken</b><br/>Als Ladendienst möchte ich für einen Einkäufer einen Bon ausdrucken können, nachdem der Einkauf abgeschlossen wurde, um 

### Diese User Stories wurden als Kann- oder Könnte-Anforderungen eingestuft.

<b>Ladendienstsession Anmerkungen</b><br/>Als Ladendienst möchte ich am Ende ein Anmerkungsfeld für den nächsten Ladendienst angeboten bekommen, um Anmerkungen, die bisher auf Papier geschrieben werden, digital zu haben<br/><em>Anmerkungen:</em><br/>?

<b>Ladendienstsession Checkliste</b><br/>Als Ladendienst möchte ich am Ende ein Checkliste für die Todos nach dem Ladendienst angezeigt bekommen, um nichts zu vergessen<br/><em>Anmerkungen:</em><br/>… hm

<b>Hinweis Kassenentnahme</b><br/>Als Ladendienst möchte ich einen Hinweis angezeigt bekommen, dass nicht unter 50 € aufs Konto eingezahlt werden sollen, um unnötige Kontogebühren zu sparen

<b>Einkauf Terminkalender</b><br/>Als Ladendienst möchte ich einen Erinnerungshinweis erhalten für Jour-Fix und Ladendienste, um einen vereinfachten Infofluss zu haben.
<br/><em>Anmerkungen:</em><br/>Es gibt Kalender-Erweiterungen für Wordpress z.B.: https://www.templatemonster.com/de/blog/die-10-besten-kostenlosen-kalender-wordpress-plugins/

<b>Einkauf Mengenplausi</b><br/>Als Ladendienst möchte ich dass eine Plausibilitätsprüfung bei den Mengeneingaben durchgeführt wird, um Fehler zu vermeiden<br/><em>Anmerkungen:</em><br/>hm …?

<b>Einkauf ohne Pfand</b><br/>Als Ladendienst möchte ich dass Pfand als Extraposten ausgewiesen wird, um damit ich ihn gleich herausnehmen kann<br/><em>Anmerkungen:</em><br/>wenn man z. B. eine Kiste gar nicht erst  mitnimmt; man kann diese Situation aber natürlich auch wie normalen Pfand lösen

<b>Einkauf Pfand separat</b><br/>Als Ladendienst möchte ich dass man eine Kiste gegen Pfand leihen kann und den Pfand eingeben, um 

<b>Einkauf Rückgeld berechnen</b><br/>Als Ladendienst möchte ich bei Barzahlung eine Rechenhilfe für das Rückgeld, um um mich nicht beim Rückgeld zu verrechnen<br/><em>Anmerkungen:</em><br/>… das ist gar nicht soo einfach

<b>Einkauf Erinnerung Guthaben Log</b><br/>Als Ladendienst möchte ich eine Erinnerung, den Einkauf in das Buch einzutragen (bei Guthabenzahlung), um <br/><em>Anmerkungen:</em><br/>wenn es das Buch weiterhin gibt

<b>Mitgliederliste neues Probemitglied Formular</b><br/>Als Ladendienst möchte ich beim Anlegen eines neuen PM daran erinnert werden, dass auch das Papierformular ausgefüllt werden muss, um das Papierformular nicht zu vergessen, das für die Betreuer der Neumitglieder wichtig ist

<b>Mitgliederliste Aktivitätsstatus</b><br/>Als Ladendienst möchte ich bei einem Mitglied sehen, ob es aktiv oder passiv ist, um ???

<b>Schwund</b><br/>Als Ladendienst möchte ich Schwund digital erfassen können, um <br/><em>Anmerkungen:</em><br/>??? Da es die Papierform vermutlich auch immer paralell braucht, macht es vielleicht keinen Sinn?

