Welcome to the fleet-calculation-dashboard wiki!

## Wie sieht die generelle Stuktur aus? 

![Schritte_Code](https://github.com/Nici-L/plotly_uebung/assets/97396506/8079bef8-b204-46e5-a504-ec165546d8c1)

## Den Code zum ersten Mal ausführen
* Lese die README.md
* `requirements` installieren (siehe: README.md -- Erinnerung: Python Version muss übereinstimmen; Tipp: Anaconda kann hilfreich sein um virtuelle Umgebungen aufzusetzen) 

## Beim ersten Ausführen bekomme ich Fehlermeldungen 
* Achte darauf, dass die importierten CSV-Dateien keine Leerzeichen haben 
  * ein auskommentierter Part im Code am Beginn der `app.py` Datei kann dabei helfen sie zu entfernen, ansonsten in Excel bearbeiten
* Achte darauf, dass die CSV-Dateien gleichviele Spalten und Zeilen haben (Beispiel Fehlercode: Fehlermeldung: pandas.errors.ParserError: Error tokenizing data. C error: Expected 63 fields in line 53, saw 64 in Dashboard)
* Überprüfe die Ordnerpfade, besonders in der `config.py` Datei

## Ich möchte Daten in der Excel Datei ändern 
1. In der Excel Datei entsprechende Zelle ändern (! keine Zelle leer lassen, NaN ist nicht zulässig; Erinnerung: Index darf nicht verändert werden) 
2. Excel-Datei in CSV-Format exportieren
3. CSV-Datei in Code importieren 
4. Fertig 

## Ich möchte ein zusätzliches Szenario erstellen 
1. Kopiere die Vorlage einer vorhandenen Excel-Datei 
2. Zellen zu den gewünschten Werten ändern 
3. Excel-Datei in CSV-Format exportieren
4. CSV-Datei in Code importieren
5. Fertig 

## Die Bilder des header werden nicht mehr angezeigt 
* Überprüfe deine Bildpfade 
* Falls das Dashboard angezeigt wird, nutze die Dev-Tools (Rechts-Klick auf Bild öffnet automatisch die richtige Stelle), überprüfe hier den Pfad der Bilder und passe ihn im Code an 
* Sonst in `config.py` und `init_app.py` die Pfade anpassen 

## Ich brauche eine zusätzliche `calculations `Methode für eine Grafik 
1. Erstelle die Methode im `calculations.py` file
2. Füge die Methode an allen notwendigen Stellen in der `figures.py` Datei hinzu
* Variable type-hinten für einfacheres programmieren
* Variable mit Methodenaufruf in Funktion `calculate_variables_based_on_scenario` definieren
* In gleicher Methode Variable in dictionary ergänzen
* In Methode `init_global_variables` die Variable als global definieren und durch dictionary aufrufen und speichern 
* Neue calculations variable kann jetzt benutzt werden 

