# google-Übersetzen-Anschluss

Connect Google Cloud Translation API to Axon Ivy workflows. The connector
provides a process for translating text and a demo UI.

This connector:

- Calls Google Cloud Translation API v2 through its REST API.
- Translates text passed to the connector process.

## Demo

The demo lets users enter text, select source and target languages, and
translate it:

![googletranslateUIinaxonivy](images/googletranslationdemo.png)

## Setup

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Select or create a Google Cloud project, enable the Cloud Translation API,
   and enable billing for the project.
3. Create an API key for the project.
4. Configure the application variable `googleTranslateConnector.apiKey` in
   `config/variables.yaml`, under `Variables.googleTranslateConnector.apiKey`.

Keep the API key in secure, environment-specific configuration. Do not commit a
real key to source control.

The variable configuration is:

```
@variables.yaml@
```
