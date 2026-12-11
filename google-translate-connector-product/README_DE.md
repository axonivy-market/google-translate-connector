# google-translate-connector

Verbinde die Google Cloud Translation API mit Axon-Ivy-Workflows. Der Konnektor stellt einen Prozess zur Übersetzung von Text sowie eine Demo-Oberfläche bereit.

Dieser Konnektor:

- Ruft Google Cloud Translation API v2 über die REST-API auf.
- Übersetzt Text, der an den Konnektor-Prozess übergeben wird.

## Demo

In der Demo können Benutzer Text eingeben, Quell- und Zielsprache auswählen und den Text übersetzen lassen:

![googletranslateUIinaxonivy](images/googletranslationdemo.png)

## Einrichtung

1. Öffne die [Google Cloud Console](https://console.cloud.google.com/).
2. Wähle ein Google-Cloud-Projekt aus oder erstelle eines. Aktiviere darin die Cloud Translation API und die Abrechnung.
3. Erstelle einen API-Schlüssel für das Projekt.
4. Hinterlege die Anwendungsvariable `googleTranslateConnector.apiKey` in `config/variables.yaml` unter `Variables.googleTranslateConnector.apiKey`.

Speichere den API-Schlüssel in einer sicheren, umgebungsspezifischen Konfiguration. Committe keinen echten Schlüssel in die Versionsverwaltung.

Die Variablenkonfiguration lautet:

```
@variables.yaml@
```

> Seit Version 13 lautet der Variablenpfad `googleTranslateConnector` (zuvor `google-translate-connector`).
