# Toplisten

Toplisten sind Ranglisten, die auf `UserPersistenceNumbers`-Werten basieren. Sie werden automatisch unter `/apptop` im Channel angezeigt.

---

## Toplist erstellen

```javascript
// Innerhalb von var App = { ... };
onAppStart: function() {
    var toplistAccess = KnuddelsServer.getToplistAccess();

    // Toplist basierend auf dem UserPersistence-Key "points"
    toplistAccess.createOrUpdateToplist('points', 'Highscore', {
        ascending: false                          // Höchster Wert zuerst
    });
},
```

### Mit Label-Mapping

Du kannst Punktebereichen Labels zuordnen:

```javascript
toplistAccess.createOrUpdateToplist('level', 'Erfahrungsstufe', {
    labelMapping: {
        0: 'Anfänger',
        100: 'Fortgeschrittener',
        500: 'Experte',
        1000: 'Meister',
        5000: 'Legende'
    }
});
```

---

## Toplisten verwalten

```javascript
var toplistAccess = KnuddelsServer.getToplistAccess();

// Alle Toplisten abrufen
var alleToplisten = toplistAccess.getAllToplists();

// Bestimmte Toplist abrufen
var highscore = toplistAccess.getToplist('points');

// Chat-Befehl für die Toplist
var chatCommand = highscore.getChatCommand();  // z.B. "/toplist-points"

// Toplist entfernen
toplistAccess.removeToplist(highscore);
```

---

## Werte aktualisieren

Die Toplist-Werte werden automatisch aus `UserPersistenceNumbers` bezogen. Du musst nur die Persistence-Werte aktualisieren:

```javascript
// Punkte vergeben → Toplist wird automatisch aktualisiert
user.getPersistence().addNumber('points', 50);
```

---

## Labels abfragen

```javascript
var toplist = KnuddelsServer.getToplistAccess().getToplist('level');

// Label eines bestimmten Nutzers (User-Objekt oder userId)
var label = toplist.getLabel(user);  // z.B. "Experte"
var labelById = toplist.getLabel(12345);  // Auch per userId möglich
```

---

## Toplisten im Profil anzeigen

Toplisten werden **nicht** automatisch im Nutzerprofil angezeigt. Dafür benötigst du `AppProfileEntryAccess`, mit dem du Einträge im Profil eines Nutzers erstellen kannst:

```javascript
var appProfileEntryAccess = KnuddelsServer.getAppProfileEntryAccess();

// Toplist-basierten Profileintrag erstellen
var toplist = KnuddelsServer.getToplistAccess().getToplist('points');
appProfileEntryAccess.createOrUpdateEntry(toplist);
```

→ [AppProfileEntryAccess-Dokumentation](https://developer.knuddels.de/docs/classes/AppProfileEntryAccess.html)

---

## API-Referenz

- [ToplistAccess](https://developer.knuddels.de/docs/classes/ToplistAccess.html) – Toplist-Verwaltung
- [Toplist](https://developer.knuddels.de/docs/classes/Toplist.html) – Einzelne Toplist
- [ToplistDisplayType](https://developer.knuddels.de/docs/classes/ToplistDisplayType.html) – Anzeigemodi
- [ToplistRankChangeEvent](https://developer.knuddels.de/docs/classes/ToplistRankChangeEvent.html)
- [ToplistLabelChangeEvent](https://developer.knuddels.de/docs/classes/ToplistLabelChangeEvent.html)
- [AppProfileEntryAccess](https://developer.knuddels.de/docs/classes/AppProfileEntryAccess.html) – Profileinträge

---

[← Zurück zur Übersicht](Home)
