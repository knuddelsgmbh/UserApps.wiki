# Externe Server-Kommunikation

Mit `ExternalServerAccess` kann deine UserApp HTTP-Requests an externe APIs senden – zum Beispiel für Wetterdaten, KI-Dienste, Datenbanken oder Webhooks.

---

## ExternalServerAccess

```javascript
var extServer = KnuddelsServer.getExternalServerAccess();
```

### GET-Request

```javascript
extServer.getAllAccessibleDomains();  // Verfügbare Domains abrufen

extServer.getURL('https://api.example.com/data', {
    onSuccess: function(responseData, externalServerResponse) {
        var statusCode = externalServerResponse.getResponseCode();
        KnuddelsServer.getDefaultLogger().info('Antwort: ' + responseData);
    },
    onFailure: function(responseData, externalServerResponse) {
        KnuddelsServer.getDefaultLogger().error('Fehler: ' + responseData);
    }
});
```

### POST-Request

```javascript
extServer.postURL('https://api.example.com/submit', {
    data: JSON.stringify({ name: 'Test', value: 42 }),
    onSuccess: function(responseData, externalServerResponse) {
        var result = JSON.parse(responseData);
        // Ergebnis verarbeiten...
    },
    onFailure: function(responseData, externalServerResponse) {
        KnuddelsServer.getDefaultLogger().error('POST fehlgeschlagen');
    }
});
```

### POST mit Daten

```javascript
extServer.postURL('https://api.example.com/data', {
    data: 'query=test&format=json',
    onSuccess: function(responseData) {
        // ...
    },
    onFailure: function(responseData) {
        // ...
    }
});
```

> **Hinweis:** Die `postURL`-Methode unterstützt keinen `headers`-Parameter. Daten werden als `application/x-www-form-urlencoded` gesendet. Für JSON-Daten kannst du den JSON-String als `data` übergeben.

---

## Domain-Freigabe

Externe Requests sind nur an **freigegebene Domains** möglich. Welche Domains für deine App freigeschaltet sind, kannst du programmatisch abfragen. Für eigene Domains muss eine Freigabe beantragt werden.

```javascript
// Alle freigegebenen Domains auflisten
var domains = extServer.getAllAccessibleDomains();
```

---

## Praxisbeispiel: Wetter-App

```javascript
// Innerhalb von var App = (new function() { ... }());
this.chatCommands = {
    wetter: function(user, params, command) {
        if (!params || params.trim().length === 0) {
            user.sendPrivateMessage('Bitte gib eine Stadt an: /wetter Berlin');
            return;
        }

        var stadt = params.trim();
        var extServer = KnuddelsServer.getExternalServerAccess();

        extServer.getURL('https://api.example.com/weather?city=' + encodeURIComponent(stadt), {
            onSuccess: function(responseData) {
                var daten = JSON.parse(responseData);
                user.sendPrivateMessage(
                    'Wetter in ' + stadt + ': ' + daten.temp + '°C, ' + daten.description
                );
            },
            onFailure: function() {
                user.sendPrivateMessage('Konnte Wetterdaten für ' + stadt + ' nicht abrufen.');
            }
        });
    }
};
```

---

## API-Referenz

- [ExternalServerAccess](https://developer.knuddels.de/docs/classes/ExternalServerAccess.html) – HTTP-Zugriff
- [ExternalServerResponse](https://developer.knuddels.de/docs/classes/ExternalServerResponse.html) – Response-Objekt
- [Domain](https://developer.knuddels.de/docs/classes/Domain.html) – Domain-Informationen
- [WebHookAccess](https://developer.knuddels.de/docs/classes/WebHookAccess.html) – WebHook-Verwaltung (Beta)

---

[← Zurück zur Übersicht](Home)
