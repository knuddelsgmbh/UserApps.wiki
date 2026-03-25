# Benutzer und Nachrichten

Dieses Kapitel erklärt, wie du mit Nutzern interagierst und verschiedene Nachrichtentypen versendest.

---

## Das User-Objekt

Jeder Nutzer im Channel wird durch ein `User`-Objekt repräsentiert. Du erhältst es über Hooks, Chat-Befehle oder Lookup-Methoden.

### Grundlegende Eigenschaften

```javascript
// Innerhalb von var App = (new function() { ... }());
this.onUserJoined = function(user) {
    var nick      = user.getNick();           // Nickname
    var userId    = user.getUserId();         // Numerische ID
    var alter     = user.getAge();            // Alter
    var geschlecht = user.getGender();        // Gender.Male, Gender.Female, etc.
    var status    = user.getUserStatus();     // UserStatus.Newbie, .User, etc.
    var regDatum  = user.getRegDate();        // Registrierungsdatum
    var clientTyp = user.getClientType();     // ClientType.Browser, .Android, etc.
};
```

### Status-Abfragen

```javascript
var istOnline       = user.isOnlineInChannel();  // Gerade im Channel?
var istOwner        = user.isChannelOwner();      // Channel-Besitzer?
var istModerator    = user.isChannelModerator();  // Moderator?
var istAppManager   = user.isAppManager();        // App-Manager?
var istVerifiziert  = user.isAgeVerified();       // Alter verifiziert?
var istGesperrt     = user.isLocked();            // Gesperrt?
var istStumm        = user.isMuted();             // Gemutet?
var hatProfilbild   = user.hasProfilePhoto();     // Hat Profilbild?
```

### Profilinformationen

```javascript
// Profillink (zum Einbetten in Nachrichten)
var link = user.getProfileLink();
// Ergebnis: °>nick|nick<° (klickbar im Chat)

// Profillink mit eigenem Text
var linkMitText = user.getProfileLink('Hier klicken');

// Profilbild-URL
var foto = user.getProfilePhoto(100, 100);  // Breite, Höhe in Pixeln
```

→ [User-Dokumentation](https://developer.knuddels.de/docs/classes/User.html)

---

## Nutzer nachschlagen

Um einen Nutzer anhand seines Nicknamens zu finden:

```javascript
var nick = 'SomeAwesomeNick';
var userAccess = KnuddelsServer.getUserAccess();

if (userAccess.exists(nick)) {
    var userId = userAccess.getUserId(nick);
    if (userAccess.mayAccess(userId)) {
        var user = userAccess.getUserById(userId);
        // user-Objekt verwenden...
    }
}
```

### Alle Online-Nutzer im Channel

```javascript
// Nur menschliche Nutzer
var menschen = KnuddelsServer.getChannel().getOnlineUsers(UserType.Human);

// Alle Nutzer (inkl. Bots)
var alle = KnuddelsServer.getChannel().getOnlineUsers(UserType.Human, UserType.AppBot);
```

---

## BotUser – Der App-Bot

Jede App hat einen **BotUser**, der öffentlich Nachrichten senden kann. Er wird bei der Installation der App erstellt.

```javascript
var bot = KnuddelsServer.getDefaultBotUser();
```

### Öffentliche Nachrichten

```javascript
// Öffentliche Nachricht im Channel
bot.sendPublicMessage('Hallo zusammen!');

// Öffentliche Action-Nachricht ("Bot tanzt")
bot.sendPublicActionMessage('tanzt fröhlich durch den Channel');
```

### Private Nachrichten

```javascript
// Private Nachricht an einen Nutzer
bot.sendPrivateMessage('Hallo!', user);

// Private Nachricht an mehrere Nutzer
bot.sendPrivateMessage('Wichtige Ankündigung!', user1, user2, user3);
```

### Nachrichten direkt über User senden

```javascript
// Private Nachricht vom System (nicht vom Bot)
user.sendPrivateMessage('Dies ist eine Systemnachricht.');

// Post-Nachricht (Messenger, funktioniert auch offline)
user.sendPostMessage('Betreff', 'Nachrichtentext');
```

→ [BotUser-Dokumentation](https://developer.knuddels.de/docs/classes/BotUser.html)

---

## Nachrichtentypen

### PublicMessage – Öffentliche Channel-Nachricht

```javascript
// Innerhalb von var App = (new function() { ... }());
this.onPublicMessage = function(publicMessage) {
    var autor = publicMessage.getAuthor();    // User-Objekt
    var text = publicMessage.getText();       // Verarbeiteter Text
    var rawText = publicMessage.getRawText(); // Original-Text
    var datum = publicMessage.getCreationDate();
};
```

### PrivateMessage – Private Nachricht

```javascript
// Innerhalb von var App = (new function() { ... }());
this.onPrivateMessage = function(privateMessage) {
    var autor = privateMessage.getAuthor();
    var text = privateMessage.getText();
    autor.sendPrivateMessage('Danke für deine Nachricht!');
};
```

### PublicActionMessage – Action-Nachricht

Wird ausgelöst durch `/me`-Nachrichten:

```javascript
// Innerhalb von var App = (new function() { ... }());
this.onPublicActionMessage = function(publicActionMessage) {
    var autor = publicActionMessage.getAuthor();
    var text = publicActionMessage.getText();
};
```

→ [Message-Dokumentation](https://developer.knuddels.de/docs/classes/Message.html)

---

## KCode – Nachrichten formatieren

In Nachrichten kannst du KCode verwenden, um Links, Formatierungen und Befehle einzubetten:

```javascript
// Klickbarer Link der einen Befehl ausführt
bot.sendPublicMessage('Klicke °>/meinBefehl|hier<° um zu starten!');

// Fettgedruckt
bot.sendPublicMessage('_Das ist fett_');

// Profil-Link
bot.sendPublicMessage('Willkommen, ' + user.getProfileLink() + '!');
```

Mehr dazu unter [KCode-Formatierung](KCode).

---

## Praxisbeispiel: Begrüßungs-Bot

```javascript
var App = (new function() {

    this.onAppStart = function() {
        KnuddelsServer.getDefaultLogger().info('Begrüßungs-Bot gestartet');
    };

    this.onUserJoined = function(user) {
    var bot = KnuddelsServer.getDefaultBotUser();
    var stunde = new Date().getHours();
    var gruss;

    if (stunde < 12) {
        gruss = 'Guten Morgen';
    } else if (stunde < 18) {
        gruss = 'Guten Tag';
    } else {
        gruss = 'Guten Abend';
    }

    bot.sendPublicMessage(gruss + ', ' + user.getProfileLink() + '! Willkommen im Channel.');

    // Private Nachricht mit Hilfe
    user.sendPrivateMessage(
        'Verfügbare Befehle: °>/hilfe|/hilfe<° und °>/regeln|/regeln<°'
    );
    };

}());
```

---

## API-Referenz

- [User](https://developer.knuddels.de/docs/classes/User.html)
- [BotUser](https://developer.knuddels.de/docs/classes/BotUser.html)
- [UserAccess](https://developer.knuddels.de/docs/classes/UserAccess.html)
- [Message](https://developer.knuddels.de/docs/classes/Message.html)
- [UserType](https://developer.knuddels.de/docs/classes/UserType.html)
- [Gender](https://developer.knuddels.de/docs/classes/Gender.html)
- [UserStatus](https://developer.knuddels.de/docs/classes/UserStatus.html)

---

[← Zurück zur Übersicht](Home)
