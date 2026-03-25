# Datenspeicherung

UserApps bieten zwei Arten von persistentem Speicher: **App-Speicher** für globale Daten und **User-Speicher** für nutzerspezifische Daten. Beide überstehen App-Neustarts und Server-Reboots.

---

## AppPersistence – Globaler App-Speicher

Der App-Speicher ist für Daten, die app-weit gelten (z.B. Konfigurationen, Spielstände, Statistiken).

```javascript
var appPersistence = KnuddelsServer.getPersistence();
```

### Datentypen

Es gibt drei Datentypen: **Strings**, **Numbers** und **Objects**.

```javascript
// Strings speichern und laden
appPersistence.setString('welcomeMessage', 'Willkommen im Channel!');
var msg = appPersistence.getString('welcomeMessage', 'Standardwert');

// Zahlen speichern und laden
appPersistence.setNumber('totalGames', 42);
var games = appPersistence.getNumber('totalGames', 0);  // 0 ist der Standardwert

// Zahlen atomisch erhöhen
appPersistence.addNumber('totalGames', 1);  // Erhöht um 1

// Objekte speichern und laden (werden als JSON serialisiert)
appPersistence.setObject('config', { maxPlayers: 10, roundTime: 60 });
var config = appPersistence.getObject('config', {});
```

### Gespeicherte Keys auflisten

```javascript
var alleStringKeys = appPersistence.getStringKeys();
var alleNumberKeys = appPersistence.getNumberKeys();
var alleObjectKeys = appPersistence.getObjectKeys();

// Mit Pattern filtern
var punkteKeys = appPersistence.getNumberKeys('punkte_*');
```

### Daten löschen

```javascript
appPersistence.deleteString('welcomeMessage');
appPersistence.deleteNumber('totalGames');
appPersistence.deleteObject('config');
```

→ [AppPersistence-Dokumentation](https://developer.knuddels.de/docs/classes/AppPersistence.html)

---

## UserPersistence – Pro-Nutzer-Speicher

Jeder Nutzer hat einen eigenen Speicherbereich. Ideal für Punkte, Einstellungen, Spielfortschritt usw.

```javascript
// Innerhalb von var App = (new function() { ... }());
this.onUserJoined = function(user) {
    var userPersistence = user.getPersistence();

    // Zahlen
    userPersistence.setNumber('points', 300);
    var points = userPersistence.getNumber('points', 0);

    // Strings
    userPersistence.setString('favColor', 'blau');
    var color = userPersistence.getString('favColor', 'rot');

    // Objekte
    userPersistence.setObject('inventory', { sword: 1, shield: 2 });
    var inventory = userPersistence.getObject('inventory', {});

    // Zahlen atomisch erhöhen
    userPersistence.addNumber('points', 10);
};
```

→ [UserPersistence-Dokumentation](https://developer.knuddels.de/docs/classes/UserPersistence.html)

---

## UserPersistenceNumbers – Sortierte Abfragen

Für Ranglisten und Highscores kannst du die numerischen User-Persistence-Werte sortiert abfragen:

```javascript
// Top 10 Nutzer nach Punkten
var bestUsers = UserPersistenceNumbers.getSortedEntries('points', {
    ascending: false,  // Höchste zuerst
    count: 10
});

for (var i = 0; i < bestUsers.length; i++) {
    var entry = bestUsers[i];
    var user = entry.getUser();
    var position = entry.getPosition();  // 1-basiert
    var wert = entry.getValue();

    KnuddelsServer.getDefaultLogger().info(
        position + '. ' + user.getNick() + ': ' + wert + ' Punkte'
    );
}

// Rang eines bestimmten Nutzers
var rank = UserPersistenceNumbers.getRank('points', user, {
    ascending: false
});
```

→ [UserPersistenceNumbers-Dokumentation](https://developer.knuddels.de/docs/classes/UserPersistenceNumbers.html)

---

## Praxisbeispiel: Highscore-System

```javascript
// Servercode

// Punkte vergeben
function addPoints(user, amount) {
    user.getPersistence().addNumber('points', amount);
}

// Highscore an den Client senden
// Innerhalb von var App = (new function() { ... }());
this.onEventReceived = function(user, type, data, appContentSession) {
    if (type === "getHighscore") {
        var bestUsers = UserPersistenceNumbers.getSortedEntries('points', {
            ascending: false,
            count: 99
        });

        var highscore = [];
        for (var u = 0; u < bestUsers.length; u++) {
            var entry = bestUsers[u];
            highscore.push({
                uid: entry.getUser().getUserId(),
                name: entry.getUser().getNick(),
                pos: entry.getPosition(),
                val: entry.getValue()
            });
        }

        var yourRank = UserPersistenceNumbers.getRank('points', user, {
            ascending: false
        });

        if (appContentSession) {
            appContentSession.sendEvent('highscore', {
                yourRank: yourRank,
                highscore: highscore
            });
        }
    }
};
```

---

## Limits

- **Persistenzgröße:** maximal **102.400 Zeichen** pro Schlüssel
- Die Gesamtgröße der Datenbank ist begrenzt. Überprüfe mit `appPersistence.getDatabaseFileSize()` und `appPersistence.getDatabaseFileSizeLimit()`
- Speichere nur das Nötigste und räume alte Daten regelmäßig auf

---

## API-Referenz

- [Persistence](https://developer.knuddels.de/docs/classes/Persistence.html) – Basis-Klasse
- [AppPersistence](https://developer.knuddels.de/docs/classes/AppPersistence.html) – App-weiter Speicher
- [UserPersistence](https://developer.knuddels.de/docs/classes/UserPersistence.html) – Nutzer-Speicher
- [UserPersistenceNumbers](https://developer.knuddels.de/docs/classes/UserPersistenceNumbers.html) – Sortierte Zahlenabfragen
- [UserPersistenceStrings](https://developer.knuddels.de/docs/classes/UserPersistenceStrings.html) – String-Speicher
- [UserPersistenceObjects](https://developer.knuddels.de/docs/classes/UserPersistenceObjects.html) – Objekt-Speicher

---

[← Zurück zur Übersicht](Home)
