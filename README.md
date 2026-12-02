# Beobachtungsprojekt Alicia

Digitaler Beobachtungsbogen für Wartezeiten zwischen Lehrerfragen und Schülerantworten.

## Funktionen

- Angaben zur Unterrichtsstunde, Erhebungsphase und Beobachtungsdauer
- 30 Positionen je Blatt; weitere Blätter können ergänzt werden
- Stoppuhr, manuelle Zeiteingabe, Status und Notiz pro Position
- Status A (auswertbar), L (Lehrkraft spricht erneut), K (keine Antwort), U (unklar)
- Zeitwerte ausschließlich bei Status A
- Automatische Speicherung im lokalen Browser
- Excel-Export als `.xlsx` mit Übersicht und allen Beobachtungen
- Sicherung und Wiederherstellung über JSON-Dateien
- Bedienung am Computer und auf dem Smartphone

## Verwendung

`index.html` im Browser öffnen oder die veröffentlichte GitHub-Pages-Seite aufrufen. Die HTML-Datei enthält alle benötigten Skripte und kann nach dem Herunterladen offline verwendet werden. Es sind weder Installation noch Build-Schritt erforderlich.

Am Ende der fachbezogenen Frage die Messung starten und beim Beginn der direkt folgenden Schülerantwort stoppen. Stoppen setzt den Status auf A. Bei L, K oder U bleibt das Zeitfeld leer. Keine Namen notieren.

Eingaben bleiben im Browser auf dem jeweiligen Gerät und unter der jeweiligen Webadresse gespeichert. Zwischen der lokalen Datei und der Online-Seite werden keine Daten automatisch übertragen. Zum Übertragen eine Sicherung speichern und am anderen Ort laden. Vor einer neuen Beobachtung die bisherigen Ergebnisse exportieren oder sichern.

## GitHub Pages

Unter **Settings → Pages** die Quelle **Deploy from a branch**, den Branch **main** und den Ordner **/(root)** auswählen. Die Datei `.nojekyll` ermöglicht die direkte Bereitstellung der statischen Dateien.

## Aufbau

- `index.html`: vollständige Anwendung einschließlich CSS, JavaScript und Excel-Export
- `.nojekyll`: Kennzeichnung für die statische Veröffentlichung

Der Excel-Export verwendet die eingebundene Bibliothek JSZip. Deren Lizenzhinweis ist in `index.html` enthalten. Es werden keine ausgefüllten Beobachtungsbögen im Repository gespeichert.
