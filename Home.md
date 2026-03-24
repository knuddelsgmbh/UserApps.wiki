# Knuddels UserApps – Entwickler-Wiki

Willkommen im offiziellen Entwickler-Wiki für **Knuddels UserApps**! Hier findest du alles, was du brauchst, um eigene Apps für die Knuddels-Plattform zu entwickeln.

---

## Was sind UserApps?

UserApps sind in Channels integrierte Anwendungen auf Knuddels. Sie reichen von einfachen Spielen bis hin zu komplexen, KI-gesteuerten Assistenten. UserApps bestehen aus zwei Teilen:

- **Server-Code** (JavaScript, läuft auf dem Knuddels AppServer)
- **Client-Code** (HTML/CSS/JavaScript, läuft im Knuddels-Client als eingebettetes UI)

Der Server-Code reagiert auf Events wie Nachrichten, Nutzer-Beitritte oder Zahlungen. Der Client-Code stellt die Benutzeroberfläche dar und kommuniziert über ein Event-System mit dem Server.

---

## Inhaltsverzeichnis

### Einstieg
- **[Erste Schritte](Erste-Schritte)** – Voraussetzungen, Einrichtung, deine erste App
- **[Projektstruktur](Projektstruktur)** – Dateien, Ordner und `app.config`
- **[Dev-Server](Dev-Server)** – Entwicklungsumgebung und Testen

### Kernkonzepte
- **[App-Lifecycle und Hooks](App-Lifecycle)** – `onInitApp`, `onUserJoined` und Co.
- **[Server-API Grundlagen](Server-API)** – `KnuddelsServer`, `Channel`, `Logger`
- **[Client-Server-Kommunikation](Client-Server-Kommunikation)** – Events zwischen Frontend und Backend

### Features
- **[Benutzer und Nachrichten](Benutzer-und-Nachrichten)** – `User`, `BotUser`, Nachrichten senden
- **[HTML-UI und AppContent](HTML-UI)** – Popups, Overlays, Globale Apps-UI
- **[Datenspeicherung](Datenspeicherung)** – `AppPersistence`, `UserPersistence`
- **[Knuddel und Zahlungen](Knuddel-und-Zahlungen)** – Transfers, Käufe, `KnuddelAccount`
- **[Toplisten](Toplisten)** – Ranglisten und Highscores
- **[Globale Apps](Globale-Apps)** – Apps im "Apps & Spiele"-Menü
- **[Externe Server-Kommunikation](Externe-Server)** – HTTP-Requests an externe APIs

### Referenz & Hilfe
- **[Best Practices](Best-Practices)** – Tipps, Limits und häufige Fehler
- **[FAQ](FAQ)** – Häufig gestellte Fragen
- **[KCode-Formatierung](KCode)** – Nachrichten-Formatierung mit KCode

---

## Wichtige Links

| Ressource | Link |
|---|---|
| API-Dokumentation | [developer.knuddels.de/docs](https://developer.knuddels.de/docs/) |
| Knuddels Desktop App | [knuddels.de/download](https://www.knuddels.de/download) |
| Discord für Entwickler | [discord.gg/cenUwBypuT](https://discord.gg/cenUwBypuT) |
| Hilfe & Support | [hilfe.knuddels.de](https://hilfe.knuddels.de) |

---

## Schnellstart

```
# 1. Projektordner anlegen
mkdir meine-app
cd meine-app

# 2. Dateien erstellen
touch main.js app.config
mkdir www
touch www/index.html

# 3. Per FTP auf den Dev-Server hochladen

# 4. Im Channel /apps eingeben und App installieren
```

Weiter geht's: **[Erste Schritte →](Erste-Schritte)**
