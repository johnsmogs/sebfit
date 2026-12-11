SEBFIT v2.2.0

NEU: Zu jeder Uebung zeigt die App die zuletzt abgeschlossenen Satzwerte fuer Last (kg) und Wiederholungen. Beim Start einer neuen Einheit werden beide Werte fuer jeden Satz automatisch vorbefuellt. Nur abgehakte Saetze aus abgeschlossenen Trainings werden beruecksichtigt. Wenn der letzte entsprechende Satz nicht abgeschlossen war, wird ein aelterer abgeschlossener Satz gesucht. Ein geaenderter Uebungsname gilt als neue Uebung fuer den historischen Abgleich. Daten aus SEBFIT v2.1 werden anhand des Uebungsnamens wiederverwendet.

UPDATE UEBER GITHUB PAGES
1. Vor dem Update unter Daten > JSON Backup eine Sicherung anlegen.
2. ZIP entpacken und alle Dateien im Root des Repositories ersetzen (einschliesslich app.js, sw.js und version.json).
3. Auf main committen; GitHub Pages Deployment abwarten.
4. SEBFIT auf dem iPhone online oeffnen und Update installieren. Falls noetig App erneut starten.
5. Fuer kuenftige Releases die Versionsnummer in app.js, sw.js und version.json identisch erhoehen.

Bestehende lokale Speicher-Keys bleiben unveraendert: sebfit_v1 und sebfit_custom_plans_v1. Daten bleiben nur innerhalb derselben Browser-/App-Installation erhalten; Backups regelmaessig exportieren. Keine Server-Synchronisierung.
Garmin TCX ist ein Best-Effort-Aktivitaetsexport; native Krafttrainingssaetze werden nicht garantiert importiert.
Die Illustrationen sind generierte schematische Fitnessgeraete, keine verifizierten Original-McFit-Fotos.
Visual in this file was generated with Microsoft Copilot.
