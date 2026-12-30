# NutriOne – Drittanbieterhinweise

Laufzeitabhängigkeiten und Prüfsummen: runtime-dependencies.json. Keine personenbezogenen Tagebuch-, Gesundheits-, Barcode- oder Trainingsdaten des Nutzers sind in der APK enthalten. Diese Hinweise vergeben keine Lizenz für den eigenen App-Code.

AndroidX/Compose, Gson, ZXing, JourneyApps ZXing Android Embedded, MPAndroidChart, Guava ListenableFuture, Kotlin und Coroutines sowie JetBrains Annotations: Apache License 2.0, siehe Apache-2.0.txt. MPAndroidChart v3.1.0: Original MPAndroidChart-LICENSE.txt.

## Lebensmittel-Datenbank

Max Rubner-Institut (2025): Bundeslebensmittelschlüssel (BLS), Version 4.0 – Deutsche Nährstoffdatenbank. Quelle: https://blsdb.de/ und https://blsdb.de/assets/uploads/BLS_4_0_2025_DE.zip . Lizenz: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Die App enthält die in JSON konvertierten und komprimierten Daten mit 7.140 Lebensmitteln und 138 Komponenten, einschließlich Originalstatus, Herkunft und Referenz je Komponente. Wiederkehrende Texte sind dedupliziert. Positive Werte sowie echte numerische Nullen sind unverändert, andere Statusarten bleiben ohne Zahlenwert. Keine Rundung, Interpolation oder Änderung der ursprünglichen Einheiten. Die App rechnet nur Vitamin B6 zur Anzeige und Berechnung einheitlich von µg in mg um; historische Snapshots bleiben unverändert. Keine amtliche App, keine medizinische Diagnose. App-Informationen sind fachliche eigene Aufbereitung und nicht Teil des originalen BLS.

Historischer Vorabtest 79: ausgewählte JSON-Teilrepräsentation; fehlende Werte und Null noch nicht vollständig getrennt. Ab 80 gilt die oben beschriebene vollständige Statusrepräsentation.

Mitgelieferte Hinweise aus Laufzeitartefakten:

