# Knuddel und Zahlungen

Knuddel ist die Premiumwährung auf Knuddels. UserApps können Knuddel empfangen, verwalten und an Nutzer auszahlen.

---

## Grundkonzept

Jede App hat ein eigenes **Knuddel-Konto** (über den BotUser). Nutzer können Knuddel an die App senden, und die App kann Knuddel an Nutzer auszahlen. Dies ermöglicht In-App-Käufe, Belohnungssysteme und Spiele mit Einsätzen.

---

## Knuddel empfangen (Nutzer → App)

Ein Nutzer kann freiwillig Knuddel an die App transferieren:

```javascript
// Servercode – Nutzer sendet Knuddel an die App
// "Spende" ist der Anzeigetext für den Transfer
var knuddelAmount = new KnuddelAmount(2);
user.transferKnuddelToApp(knuddelAmount, 'Spende', {
    onError: function(message) {
        user.sendPrivateMessage("Bezahlung fehlgeschlagen. " + message);
    },
    onSuccess: function() {
        user.sendPrivateMessage("Vielen Dank für die Spende!");
    }
});
```

### Hooks für Knuddel-Empfang

```javascript
// Bevor der Transfer durchgeführt wird (optional: ablehnen)
// Innerhalb von var App = (new function() { ... }());
this.onBeforeKnuddelReceived = function(knuddelTransfer) {
    // Transfer akzeptieren oder ablehnen
    knuddelTransfer.accept();
    // Oder: knuddelTransfer.reject('Grund für Ablehnung');
};

// Nach erfolgreichem Transfer
// Innerhalb von var App = (new function() { ... }());
this.onKnuddelReceived = function(sender, receiver, knuddelAmount, transferReason) {
    KnuddelsServer.getDefaultLogger().info(
        sender.getNick() + ' hat ' + knuddelAmount.asNumber() + ' Knuddel gesendet'
    );
};
```

---

## Knuddel auszahlen (App → Nutzer)

Die App kann Knuddel aus ihrem Konto an Nutzer senden:

```javascript
function sendKnuddel(receiver, amount, reason) {
    var bot = KnuddelsServer.getDefaultBotUser();
    var logger = KnuddelsServer.getDefaultLogger();

    // Prüfen ob genug Knuddel vorhanden
    var botKnuddel = bot.getKnuddelAmount().asNumber();
    if (botKnuddel < amount) {
        logger.warn('Nicht genug Knuddel (' + amount + ') für ' + receiver.getNick());
        return;
    }
    if (amount <= 0) {
        return;
    }

    var knuddelAmount = new KnuddelAmount(amount);
    var transferOptions = {
        displayReasonText: reason,
        transferDisplayType: KnuddelTransferDisplayType.Private,
        onSuccess: function() {
            // Transfer erfolgreich
        },
        onError: function(logMsg) {
            logger.warn('Knuddeltransfer fehlgeschlagen (' + amount + '): '
                + receiver.getNick() + ' : ' + logMsg);
        }
    };

    bot.transferKnuddel(receiver, knuddelAmount, transferOptions);
}

// Aufruf: receiver ist ein User-Objekt, kein Nickname!
sendKnuddel(user, 1.25, "Gewinn aus dem Quiz");
```

> **Hinweis:** `KnuddelAmount` erlaubt maximal **2 Dezimalstellen**.

### Transfer-Anzeigetypen

```javascript
KnuddelTransferDisplayType.Private  // Empfänger erhält eine private Nachricht (/p) mit Transfer-Info
KnuddelTransferDisplayType.Post     // Empfänger erhält eine Post-Nachricht (/m) mit Transfer-Info
KnuddelTransferDisplayType.Public   // Transfer wird öffentlich im Channel angezeigt
KnuddelTransferDisplayType.Silent   // Keine Benachrichtigung – der Transfer erfolgt still
```

---

## Kontostand abfragen

```javascript
var bot = KnuddelsServer.getDefaultBotUser();

// Knuddel-Betrag des Bots
var botKnuddel = bot.getKnuddelAmount().asNumber();

// Knuddel-Konto eines Nutzers (bei der App)
var userAccount = user.getKnuddelAccount();
var kontostand = userAccount.getKnuddelAmount().asNumber();
```

---

## KnuddelAccount (Legacy)

> **Hinweis:** Die `KnuddelAccount`-Klasse und das zugehörige Steuersystem sind **deprecated**. `getTaxRate()` gibt inzwischen immer 0 zurück — Steuern werden bei Knuddel-Transfers nicht mehr erhoben. Neue Apps müssen sich darum nicht mehr kümmern.

Für **neue Apps** reicht der einfache Workflow mit `transferKnuddelToApp` und `BotUser.transferKnuddel`:

```javascript
// Nutzer zahlt ein
// Innerhalb von var App = (new function() { ... }());
this.onKnuddelReceived = function(sender, receiver, knuddelAmount, transferReason) {
    sender.sendPrivateMessage('Danke für ' + knuddelAmount.asNumber() + ' Knuddel!');
};

// App zahlt aus
KnuddelsServer.getDefaultBotUser().transferKnuddel(user, new KnuddelAmount(5), {
    displayReasonText: 'Dein Gewinn!'
});
```

Bestehende Apps, die noch `onAccountReceivedKnuddel` oder `KnuddelAccount.use()` nutzen, funktionieren weiterhin, sollten aber bei Gelegenheit auf den einfacheren Workflow migriert werden.

---

## PaymentAccess – Knuddel-Shop

Über `PaymentAccess` kannst du Nutzer zum Knuddel-Kauf auffordern oder den Shop öffnen:

```javascript
var paymentAccess = KnuddelsServer.getPaymentAccess();

// Knuddel-Shop für einen Nutzer öffnen
paymentAccess.openKnuddelShop(user, 'Für In-App-Käufe');

// Knuddel-Kauf mit konkretem Betrag initiieren
paymentAccess.startKnuddelPurchase(user, new KnuddelAmount(5), {
    displayReasonText: 'Premium-Feature freischalten'
});
```

→ [PaymentAccess-Dokumentation](https://developer.knuddels.de/docs/classes/PaymentAccess.html)

---

## API-Referenz

- [KnuddelAmount](https://developer.knuddels.de/docs/classes/KnuddelAmount.html) – Betrags-Wrapper
- [KnuddelAccount](https://developer.knuddels.de/docs/classes/KnuddelAccount.html) – Nutzerkonto
- [KnuddelTransfer](https://developer.knuddels.de/docs/classes/KnuddelTransfer.html) – Transfer-Objekt
- [KnuddelTransferDisplayType](https://developer.knuddels.de/docs/classes/KnuddelTransferDisplayType.html) – Anzeigetypen
- [PaymentAccess](https://developer.knuddels.de/docs/classes/PaymentAccess.html) – Zahlungs-API
- [KnuddelShop](https://developer.knuddels.de/docs/classes/KnuddelShop.html) – Shop-Produkte

---

[← Zurück zur Übersicht](Home)
