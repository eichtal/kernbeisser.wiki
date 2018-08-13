# Beschreibung der Basisfunktionalitäten (für Kokkos)

### Diese User Stories wurden als Muss-Anforderungen eingestuft.

<b>Bonrolle</b><br/>Als Buchhaltung möchte ich eine Bonrolle, um für KB die GOBD zu erfüllen

<b>Buchhaltung / Storno</b><br/>Als Buchhaltung möchte ich Einkäufe (einzelne Artikel) stornieren können, um Fehler zu korrigieren

<b>Endabrechung</b><br/>Als Buchhaltung möchte ich regelmäßig eine Endabrechnung bekommen, um Verkäufe in das Steuer/Buchhaltungsprogramm verbuchen zu können.<br/><em>Anmerkungen:</em><br/>- MWSt-Sätze - Pfand - Soli - Guthabenänderungen/Saldo - siehe bestehendes Dokument plus ggf. Änderungen mit Sabine abstimmen

<b>Datenpflege</b><br/>Als Datenpfleger möchte ich die Berechnung des Ladenaufschlags einstellen, um die Preise der Artikel korrekt berechnen zu lassen

<b>Datenpflege / Pfand</b><br/>Als Datenpfleger möchte ich bei den Artikeln (in der der Artikelliste) den Pfand einstellen können, um den Pfand abrechnen zu können

<b>Einkaufen/ Guthaben</b><br/>Als Einkäufer (S) möchte ich bargeldlos einkaufen können, um außerhalb der Ladenöffnungszeiten einkaufen zu können und größere Einkäufe nicht bar bezahlen zu müssen
<b>Guthaben</b><br/>Als Einkäufer (S) möchte ich meinen Guthabenstand einsehen können (unabhängig von einem Einkauf), um zu sehen, ob ich neues Guthaben einzahlen muss

<b>Guthaben/ Einkauf/ Selbsteingabe</b><br/>Als Einkäufer (S) möchte ich am Ende des Einkaufs sehen, ob mein Guthaben für den Einkauf ausreicht, um zu sehen, ob ich neues Guthaben einzahlen muss

<b>Selbsteingabe</b><br/>Als Einkäufer (S) möchte ich den Netto-Gebindepreis beim Einkauf von vorbestellten Gebinden ändern können, um ggf. erhöhte / erniedriegte Preise gegenüber dem Standardpreis korrigieren zu können

<b>Inventur</b><br/>Als Inventurdurchführer möchte ich eine digitale Liste mit allen Artikeln und Nettopreisen haben, um die Inventur durchführen zu können

<b>Guthaben / Kontodienst</b><br/>Als Kontodienst möchte ich Guthaben eines Mitglieds ändern können , um Ein- und Auszahlungen verbuchen zu können oder Ausgaben des Mitglieds für Kernbeißer erstatten zu können

<b>Endabrechnung</b><br/>Als Ladendienst möchte ich eine Endabrechnung nach Ende jeden Ladendienstes, um Barbestand abzugleichen<br/><em>Anmerkungen:</em><br/>- Erfassung der Barkasse vor und nach Ladendienst - Entnahme von Bargeld für Bank - ggf. Kassendifferenz 

<b>Guthaben / CD</b><br/>Als Ladendienst möchte ich Guthaben eines Einkäufers ändern können, um Ein- oder Auszahlungen verbuchen zu können

<b>Guthaben/ Verkauf LD</b><br/>Als Ladendienst möchte ich am Ende des Verkaufsvorgangs sehen, ob das Guthaben des Einkäufers für den Einkauf ausreicht, um nach ggf. Barzahlung oder Guthabeneinzahlung zu fragen

<b>Ladendienst/ Storno</b><br/>Als Ladendienst möchte ich Artikel stornieren können, um um Änderungen beim Kassieren vornehmen zu können

<b>Guthaben/ Vorstand</b><br/>Als Vorstand möchte ich dass Guthabenänderungen von jedem Mitglied in Form von Kontoauszügen dokumentiert werden, um rechtliche Vorgaben zu erfüllen

<b>Guthaben/ Vorstand</b><br/>Als Vorstand möchte ich die Guthabenstände jedes Mitgliedes einsehen können, um Schuldner mahnen zu können

<b>Wareneingang</b><br/>Als Warenannahme möchte ich die vom Lieferanten geschickten Produkte mit dem Warenbestand (>> ist hier gemeint, die bestellten Artikel?) abgleichen können, um um Artikeldaten ändern (z. B. Preis) und neue Artikel aufnehmen zu können

# Beschreibung erweiterter Funktionen

### Diese User Stories wurden als Soll-Anforderungen eingestuft.

<b>Einkauf / Etiketten</b><br/>Als Einkäufer möchte ich an den Regalen Etiketten mit dem Preis sehen, um zu wissen, was der Artikel kostet<br/><em>Anmerkungen:</em><br/>Etikett enthält die folgenden Infos:  Preis, Einheit, Lieferant, letztes Lieferdatum, Artikel ID für Kasse, (Aufschlag bei Vorbestellungen)

<b>Einkaufsbon</b><br/>Als Einkäufer möchte ich einen Bon haben, um einen Überblick über meine gekauften Artikel samt Preis und Solizuschlag zu haben<br/><em>Anmerkungen:</em><br/>- KANN: mit Mwst. für Selbstständigen (offizieller Bon)

<b>Guthaben/ Selbsteingabe</b><br/>Als Mitglied möchte ich eine Übersicht über Veränderungen meines Guthabens einsehen können, um mein Guthaben kontrollieren zu können

<b>Schwund/ Analyse</b><br/>Als Vorstand möchte ich den Schwund einzelner Artikel sehen können, um den Schwund analysieren zu können

<b>Vorstand / Info</b><br/>Als Vorstand möchte ich bestimmte Kennzahlen abrufen können, um die Finanzlage / Geschäftsentwicklung beurteilen zu können

<b>Vorbestellungen</b><br/>Als Warenannahme möchte ich einen Abhakplan mit den gelieferten Artikeln sortiert nach Kunden (Besteller) drucken können, um die gelieferten Artikel für die Besteller zum Abholen sortieren zu können<br/><em>Anmerkungen:</em><br/>Es gibt keinen Bedarf für eine komplette Liste der bestellten Waren (um abzugleichen ob alles bestellte auch geliefert wurde), das macht Reante mit den roten Zettelchen die man manchmal an den Regalen stecken sieht

<b>Warenannahme/ Preisaufschlag</b><br/>Als Warenannahme möchte ich bei der Eingabe neuer Artikel angezeigt bekommen, wie hoch der Ladenaufschlag sein  muss, um den Ladenaufschlag übernehmen zu können - WOHIN?

<b>Wareneingang Etiketten</b><br/>Als Warenannahme möchte ich gezielt einzelne Regal-Etiketten (bzw. alle Etiketten der aktuell gelieferten Artikel) drucken können, um - fehlende Etiketten zu ergänzen<br/><em>Anmerkungen:</em><br/>siehe verwandten Punkt

<b>Wareneingang Etiketten</b><br/>Als Warenannahme möchte ich für die neu angelieferte Ware Etiketten drucken können, um - einen Überblick über der Abverkauf zu behalten - fehlende Etiketten zu ergänzen,  - nicht aktuelle Etiketten (Preis) auszutauschen  <br/><em>Anmerkungen:</em><br/>Die Regal-Etiketten enthalten (im Moment) auch das Lieferdatum und Renate prüft so, wie schnell sich Artikel verkaufen und wie dringend nachbestellt werden muss

<b>Wareneingang Etiketten Preislisten</b><br/>Als Warenannahme möchte ich nach einer neuen Lieferung neue Preislisten für einzelne Warengruppen (z. B. für Käse) erzeugen können, um die Waren z. B. in den Kühlschränken aktuell auszeichnen zu können<br/><em>Anmerkungen:</em><br/>Alternative prüfen, die Artikel vernünftig / aktuell auszeichnen zu können

<b>Bestellliste Vorbestellungen</b><br/>Als Warenbesteller möchte ich die Vorbestellungen einzelner Mitglieder erfassen können, um eine gebündelte Bestellung für die Lieferanten zu erzeugen<br/><em>Anmerkungen:</em><br/>Das funktioniert ja eigentlich nicht anders als die Bestellungen für den Laden …?
