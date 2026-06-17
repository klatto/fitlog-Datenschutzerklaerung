# Datenschutz-Pruefung fuer FitLog

Stand: 17.06.2026

## Gepruefte Quellen

- `pubspec.yaml`
- `pubspec.lock`
- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/main/kotlin/de/kosoftware/fitlog/MainActivity.kt`
- `android/app/src/main/kotlin/de/kosoftware/fitlog/KoSportsWidgetProvider.kt`
- `lib/task_repository.dart`
- `lib/task_json_file_io.dart`
- `lib/task_json_file_io_android.dart`
- `lib/task_json_file_io_web.dart`
- `lib/task.dart`
- `README.md`

## Gefundene Datenverarbeitungen im Code

- Lokale Speicherung von Aufgaben und Trainingsdaten ueber `SharedPreferences`
  in `lib/task_repository.dart:23-35`, `lib/task_repository.dart:38-66`,
  `lib/task_repository.dart:76-100`.
- Speicherung des Trainingsverlaufs lokal ueber `history_json`
  in `lib/task_repository.dart:51-73`.
- Speicherung des Gewichtsschritts und des Tracking-Modus lokal
  in `lib/task_repository.dart:76-100`.
- JSON-Export und -Import auf Nutzeranfrage in
  `lib/task_json_file_io_android.dart:11-27`,
  `lib/task_json_file_io_web.dart:11-56`,
  `android/app/src/main/kotlin/de/kosoftware/fitlog/MainActivity.kt:38-127`.
- Android-Widget liest und schreibt dieselben lokal gespeicherten Daten
  in `android/app/src/main/kotlin/de/kosoftware/fitlog/KoSportsWidgetProvider.kt:64-223`.
- Verarbeitete Trainingsdaten laut Modell:
  Gewicht, Wiederholungen, Saetze, Zeitdauer, Tags, Satzdetails,
  Trainingshistorie, Zeitstempel und lokale Einstellungen
  in `lib/task.dart:29-336`.

## Gefundene Drittanbieter-Dienste

- Keine externen Analyse-, Diagnose-, Werbe- oder Cloud-Dienste gefunden.
- Keine Firebase-, Google-Analytics-, Crashlytics- oder AdMob-Konfigurationen gefunden.
- Kein Login-, Konten- oder Synchronisationsdienst gefunden.
- Verwendete Paketabhängigkeit: `shared_preferences`
  in `pubspec.yaml:9-20`.

## Gefundene Berechtigungen und technische Hinweise

- In `android/app/src/main/AndroidManifest.xml` sind keine
  `uses-permission`-Eintraege vorhanden.
- Gefunden wurden nur App-Start, Widget-Receiver, `allowBackup="true"`
  und `usesCleartextTraffic="false"`
  in `android/app/src/main/AndroidManifest.xml:2-40`.
- Keine iOS-Datei `ios/Runner/Info.plist` im Repository vorhanden.
- Keine Kamera-, Mikrofon-, Standort-, Kontakt- oder Speicherberechtigung
  im Quellcode gefunden.
- Keine Netzwerk-APIs, HTTP-Clients, WebSockets oder Cloud-SDKs im Code
  gefunden.

## Punkte, die nicht eindeutig bestimmt werden konnten

- Eine postalische Anschrift des Verantwortlichen war im Auftrag nicht
  enthalten. In den HTML-Seiten ist deshalb ein Platzhalter gesetzt.
- Das Ausmass einer moeglichen Betriebssystem-Sicherung ist aus dem Code
  nicht vollstaendig ableitbar. Im Manifest steht zwar `allowBackup=true`,
  die konkrete Ausgestaltung haengt jedoch vom jeweiligen Endgeraet und
  Betriebssystem ab.
- Eine spaetere Erweiterung um iOS wurde nicht geprueft, weil keine
  iOS-Konfiguration im Repository vorhanden ist.

## Angaben, die vor der Veroeffentlichung manuell geprueft werden muessen

- Postanschrift von Ko Software beziehungsweise des Verantwortlichen.
- Ob die Datenschutzseite und das Impressum inhaltlich und rechtlich zu den
  Anforderungen des Google Play Store und des jeweiligen Landesrechts passen.
- Ob das App-Listing in der Google Play Console dieselben Angaben zum
  Datenschutz macht wie diese Website.
- Ob kuenftige App-Versionen neue Dienste, Berechtigungen oder externe
  Datenuebertragungen hinzufuegen.
- Ob eine spaetere iOS-Version eigene Datenschutzhinweise benoetigt.

## Zusammenfassung fuer die Datenschutzerklaerung

- Die App speichert die gefundenen Daten nach dem Code lokal auf dem Geraet
  beziehungsweise im Browser.
- Es wurden keine externen Server-, Cloud-, Analyse-, Diagnose- oder
  Werbedienste gefunden.
- Externe Datenweitergabe ist im Code nicht vorgesehen; nur der
  manuelle Import oder Export von JSON-Dateien ist implementiert.
