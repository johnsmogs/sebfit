SEBFIT v2.1.0 - GitHub Pages

INSTALLATION
1. Alle entpackten Dateien direkt in den Root deines GitHub-Repositories hochladen, inklusive der NEUEN app.js und version.json.
2. GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
3. GitHub Pages URL in Safari auf iPhone oeffnen und ueber Teilen > Zum Home-Bildschirm hinzufuegen installieren.
4. Einmal online oeffnen, dann offline nutzbar.

SPAETERE UPDATES
1. Aendere Code/Assets.
2. Erhoehe die gleiche Versionsnummer im Format MAJOR.MINOR.PATCH an DREI Stellen:
   - app.js: const VERSION='2.1.0'
   - sw.js: const RELEASE='2.1.0'
   - version.json: "version":"2.1.0"
   Beispiel: 2.1.0 -> 2.0.1 fuer Fehlerkorrekturen, 2.1.0 fuer neue Funktionen.
3. Alle geaenderten Dateien in GitHub auf main hochladen und committen. Warten bis GitHub Pages das Deployment abgeschlossen hat.
4. SEBFIT online oeffnen. Die App prueft bei Start und bei Rueckkehr in die App sowie unter Daten > Jetzt nach Updates suchen.
5. Wenn ein Update angezeigt wird, auf Jetzt aktualisieren tippen. Der neue Service Worker aktiviert sich und laedt die App neu.
6. Vor groesseren Updates: Daten > JSON Backup.

WICHTIG
- Nicht nur version.json aendern! Sonst stimmen Versionsanzeige, App-Code und Offline-Cache nicht ueberein.
- Offline keine Update-Pruefung moeglich.
- Service Worker benoetigt HTTPS (GitHub Pages) oder localhost.
- Daten liegen lokal unter dem unveraenderten Schluessel sebfit_v1. Das erhaelt bestehende Trainingsdaten im selben Browser/Website-Kontext, sofern Browserdaten nicht geloescht werden.
- Falls du die alte v1-App schon installiert hast, ersetzt dieses Release ihre Dateien und nutzt denselben localStorage-Key. Beim Wechsel zu einer eigenstaendigen Home-Screen-Web-App koennen Safari und Web-App jedoch getrennte Datenspeicher haben; JSON-Backup vor dem Wechsel.
- Geraeteillustrationen sind schematisch und nicht als Original-McFit-Fotos verifiziert.
- Garmin TCX ist ein Best-Effort-Aktivitaetsexport und kein Import nativer Krafttrainingssaetze.
- Nicht offizielles McFit-Produkt.
Visual in this file was generated with Microsoft Copilot.

TRAININGSPLAN-EDITOR
Training > Trainingsplan bearbeiten: Tag auswaehlen, Uebungen/Gruppen hinzufuegen, entfernen, umbenennen und umsortieren. Satzanzahl, Wiederholungsbereich und Bildindex aendern. Automatische lokale Speicherung. JSON Backup enthaelt nun auch customPlans. Bestehende Trainingseintraege werden nicht veraendert.
