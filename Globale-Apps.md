# Globale Apps

Globale Apps erscheinen im **"Apps & Spiele"-Menü** des Knuddels-Clients und können von Nutzern kanalübergreifend geöffnet werden.

---

## Konzept

Eine normale UserApp ist an einen Channel gebunden. Eine **Globale App** registriert sich zusätzlich im System-Menü, sodass Nutzer sie von überall aus starten können – ohne den Channel wechseln zu müssen.

> **Hinweis:** Ein normales Mitglied kann nur **eine** Globale App registrieren. Wenn du weitere Globale Apps benötigst, wende dich an den Support unter [hilfe.knuddels.de](https://hilfe.knuddels.de).

---

## Globale App registrieren

```javascript
// Servercode
var globalAppInstance;

function startGApp() {
    var pageData = {};
    var gAppHtmlFile = new HTMLFile("index.html", pageData);
    var globalView = AppContent.globalContent(gAppHtmlFile, 480, 720);
    globalView.setResponsive(true);

    // Konfiguration erstellen
    var globalAppConfig = new GlobalAppConfig(
        "yourUniqueID",    // ID: 1-25 Zeichen, nur Buchstaben und Zahlen
        "Meine App",       // Anzeigename im Menü
        function(user, globalAppInstance) {
            // Wird aufgerufen wenn ein Nutzer die App öffnet
            return globalView;
        }
    );

    // Optionale Einstellungen
    globalAppConfig.setShowDeveloper(true);
    globalAppConfig.setCategories(GlobalAppCategory.Quiz);
    globalAppConfig.setImagePath('gapp_icon.png');  // 140x114 px, relativ zum www/-Ordner

    // Registrieren
    globalAppInstance = KnuddelsServer.getAppAccess().registerGlobalApp(globalAppConfig);
}

// Innerhalb von var App = { ... };
onAppStart: function() {
    startGApp();
},
```

---

## Konfigurationsoptionen

### Kategorien

Jede Globale App kann einer Kategorie zugeordnet werden:

```javascript
GlobalAppCategory.Adventure
GlobalAppCategory.BoardGame
GlobalAppCategory.CardGame
GlobalAppCategory.Flirt
GlobalAppCategory.Puzzle
GlobalAppCategory.Quiz
GlobalAppCategory.RolePlaying
GlobalAppCategory.Simulation
GlobalAppCategory.SocialGambling
GlobalAppCategory.Sport
GlobalAppCategory.Strategy
GlobalAppCategory.Useful
```

### Zugriffsbeschränkungen

```javascript
globalAppConfig.setMinAge(16);                    // Mindestalter
globalAppConfig.setMaxAge(99);                    // Höchstalter
globalAppConfig.setMinRegDays(30);                // Mindest-Registrierungstage
globalAppConfig.setMinStatus(UserStatus.User);    // Mindeststatus
globalAppConfig.setAllowedGenders([Gender.Male, Gender.Female]); // Erlaubte Geschlechter
```

### Bilder

```javascript
// Icon für die App-Übersicht (140 x 114 px)
globalAppConfig.setImagePath('icon.png');

// Featured-Bild (366 x 145 px) – wird aktuell nicht verwendet
globalAppConfig.setFeaturedImagePath('featured.png');
```

---

## Globale App aktualisieren

Du kannst die Konfiguration auch nachträglich ändern:

```javascript
var newConfig = new GlobalAppConfig(
    "yourUniqueID",
    "Neuer Name",
    function(user, instance) { return globalView; }
);
newConfig.setCategories(GlobalAppCategory.Puzzle);

globalAppInstance.setAppConfig(newConfig);
```

---

## Globale App entfernen

```javascript
KnuddelsServer.getAppAccess().unregisterGlobalApp("yourUniqueID");
```

---

## Sessions verwalten

```javascript
// Alle aktiven Sessions der globalen App
var sessions = globalAppInstance.getActiveSessions();

// App programmatisch für einen Nutzer öffnen
globalAppInstance.openGlobalApp(user);

// Prüfen ob ein Nutzer die App als Favorit hat
var isFavorit = globalAppInstance.hasAsFavorite(user);

// Chat-Befehle für Nutzer
var openCommand = globalAppInstance.getOpenSlashCommand();
var favCommand = globalAppInstance.getAddAsFavoriteChatCommand();
```

---

## API-Referenz

- [GlobalAppConfig](https://developer.knuddels.de/docs/classes/GlobalAppConfig.html) – Konfiguration
- [GlobalAppInstance](https://developer.knuddels.de/docs/classes/GlobalAppInstance.html) – Laufende Instanz
- [GlobalAppCategory](https://developer.knuddels.de/docs/classes/GlobalAppCategory.html) – Kategorien

---

[← Zurück zur Übersicht](Home)
