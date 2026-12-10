# Hallo, ich bin Stefanie 

Full-Stack Softwareentwicklerin | M.Sc. Wirtschaftsinformatik

Java · Spring Boot · Angular · React · React Native · Agentic Engineering

Ich entwickle gerne eigene Softwarelösungen – von der Idee über die Konzeption und Umsetzung bis zur Veröffentlichung und zum Betrieb.

Mein Schwerpunkt liegt auf der Entwicklung von Web- und Mobile-Anwendungen sowie den dazugehörigen Backends. Dabei beschäftige ich mich auch mit Softwarearchitektur, automatisierten Tests, Deployment und dem Einsatz von KI-Agenten in der Softwareentwicklung.

Mir ist es wichtig, Software nicht nur zu entwickeln, sondern auch zu verstehen, wie sie im laufenden Betrieb funktioniert und weiter verbessert werden kann.

---

## Tech Stack

| Bereich | Technologien |
|---|---|
| **Mobile & Frontend** | React Native, Expo, JavaScript, TypeScript, React Navigation, React Native Skia, Angular, HTML, CSS |
| **Web** | React, Vite, Recharts |
| **Backend** | Java, Spring Boot, REST, WebSocket, Maven, Node.js, Fastify, PHP |
| **Testing** | Jest (mit Coverage-Schwellen), Vitest, Maestro (E2E) |
| **DevOps** | Git, GitHub Actions, EAS Build & Update (OTA), Docker, nginx |
| **KI / ML** | Python, Modal (Serverless GPU) |
| **Sonstiges** | i18n/Lokalisierung, RevenueCat (In-App-Käufe), Datenschutz & Privacy Manifest |

---

## Projekte

### 🎨 Coloring Pictures – Ausmalbilder & Kinderspiele

**Kinder-App für iOS & Android** – Ausmalen, Lernspiele und gemeinsames Spielen mit Freunden.

<a href="https://apps.apple.com/app/id6756795786"><img src="https://tools.applemarketingtools.com/api/badges/download-on-the-app-store/black/de-de" alt="Laden im App Store" height="45"></a>
<a href="https://play.google.com/store/apps/details?id=com.coloringpictures.ausmalbilder"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/de_badge_web_generic.png" alt="Jetzt bei Google Play" height="66"></a>

<!-- Screenshots: Bilder in ein Repo hochladen und hier einbinden, z. B.
<p>
  <img src="screenshots/start.png" width="200">
  <img src="screenshots/ausmalen.png" width="200">
  <img src="screenshots/spiele.png" width="200">
</p>
-->

**Highlights:**

- **Ausmalen auf Pixelebene:** Skia-Canvas mit eigenem Flood-Fill-Algorithmus (Scanline), Pinselstrichen, Undo/Redo, Speichern und Drucken
- **11 Lernspiele** (u. a. Puzzle, Paare finden, Schatten zuordnen, Tier-Blöcke) – jede Spiellogik als eigene, testbare Engine ohne UI-Abhängigkeit
- **44 Sprachen**, inklusive Japanisch, Koreanisch, Chinesisch, Thai, Hindi und kyrillischer Sprachen – mit eigener Pipeline, die Schriften automatisch auf die benötigten Zeichen verkleinert
- **Datenschutz für Kinder-Apps:** keine Werbung, keine Tracking- oder Analyse-SDKs, keine Nutzerkonten; Parental Gates,
  Datensparsamkeit, iOS Privacy Manifest; der Kauf-Dienst (RevenueCat) wird erst gestartet, wenn Eltern einen Kauf ansehen oder auslösen
- **In-App-Käufe und Abos** über RevenueCat
- **Bild-Paging mit Offline-Cache:** Vorab mitgelieferte Bilder plus Nachladen vom Server, robust gegen Netz- und Serverfehler
- **Qualität:** über 240 Jest-Testdateien mit Coverage-Schwellen, E2E-Tests mit Maestro
- **CI/CD:** GitHub Actions, EAS Build und Over-the-Air-Updates
- **Mehrspieler „Mit Freunden spielen“:** Echtzeit-Spiele für bis zu 8 Kinder über WebSocket, mit automatischem Wiederverbinden und serverseitiger Prüfung der Ergebnisse
- **Freunde-Funktion ohne Konten und Namen:** Freundschaften aus privaten Gruppen, Online-Status (nur unter gegenseitigen
  Freunden) und Einladungen zum gemeinsamen Spielen; die Freundesliste liegt nur auf dem Gerät, Kinder erscheinen mit zufälligen Fantasienamen,
  standardmäßig aus und nur von Eltern einschaltbar (Privacy by Default)

**Tech:** React Native · Expo · React Native Skia · React Navigation · i18next · RevenueCat · Jest · Maestro

---

### ⚙️ Backend für Coloring Pictures

**Spring-Boot-Backend für Bilder, Mehrspieler und Freunde-Funktion**

- **REST-API** für Bilder und Kategorien
- **WebSocket-Server** für Echtzeit-Mehrspieler: Spielräume, Ranglisten, Wiederverbinden
- **Freunde-Server:** Anwesenheit und Einladungen nur im Arbeitsspeicher, offene Freundschaftsanfragen höchstens 30 Tage gespeichert
- **Datenschutz von Anfang an:** keine Konten, keine Namen; die Anwendung protokolliert keine IP-Adressen, Spielcodes oder Tokens
- Betrieb hinter **nginx**, Build mit **Maven**

**Tech:** Java · Spring Boot · WebSocket · Maven · nginx · Docker

---

### 📊 Server-Monitoring – App & Backend-Modul

**Internes Werkzeug für den technischen Betrieb: Server-Auslastung im Blick, Alarm bei Engpässen**

Ausgewertet werden ausschließlich technische Kennzahlen und Gesamtzahlen (z. B. „24 offene Räume“) –
keine personenbezogenen Daten, keine Auswertung einzelner Nutzer.

- **Spring-Boot-Modul**, sauber vom Fachcode getrennt: erfasst alle 15 Sekunden CPU, RAM, Festplatte und Uptime (aus `/proc`)
  sowie die Anzahl offener Spielräume und gleichzeitiger Verbindungen
- **Alarme auf dem Server:** Warn- und Kritisch-Schwellen mit Mindestdauer, Push-Benachrichtigungen an das Gerät der Entwicklerin
  über den Expo Push Service (APNs/FCM) – auch bei geschlossener App
- **Gesicherte REST-API** mit Bearer-Schlüssel (nur der Hash liegt auf dem Server), Rate Limiting und versioniertem Schema
- **Expo-App** (nicht öffentlich) mit Dashboard, Update-Ampel und Verlauf der Serverauslastung (Tag, Woche, Monat, Jahr)
  für die Kapazitätsplanung; Polling nur im Vordergrund mit Backoff, Zugangsdaten im iOS-Schlüsselbund
- **Datenschutz:** keine Raumcodes, Tokens, Geräte- oder Spieler-IDs, IP-Adressen oder Namen in Antworten oder Logs

**Tech:** Java · Spring Boot · React Native · Expo · TypeScript · Expo Notifications · SecureStore · Jest · nginx

---

### 📈 Store-Statistik – Downloadzahlen der eigenen App

**Lokales Werkzeug, das die Download-Statistiken von App Store und Google Play zusammenführt**

Grundlage sind nur die zusammengefassten Berichte, die Apple und Google jedem Entwickler bereitstellen
(z. B. „Downloads pro Tag“). Die App selbst erhebt dafür nichts – kein Tracking, keine Daten einzelner Nutzer.

- Anbindung der **App Store Connect API** (JWT-Authentifizierung, Analytics Reports) und der **Google Play**-Berichte
  über Google Cloud Storage
- Speicherung nur lokal auf dem eigenen Rechner, Vergleich beider Stores, Diagramme und **CSV-Export**
- Automatischer Abruf alle 24 Stunden – Apple hält Berichte nur 35 Tage vor, so geht nichts verloren
- **TypeScript-Monorepo** mit gemeinsamem, per Zod validiertem Datenmodell für Server und Oberfläche
- Demo-Modus mit synthetischen Daten

**Tech:** TypeScript · Node.js · Fastify · React · Vite · Recharts · Zod · Vitest

---

### 🤖 KI-Bildgenerierung

**Pipeline, die neue Ausmalbilder erzeugt**

- Serverless-GPU-Infrastruktur auf **Modal** (ca. 9 Sekunden pro Bild)
- Funktionen wie `get_image` und `random_image_url`
- Automatisierte Batch-Generierung neuer Motive
- Aufbereitung der Bilder als saubere Ausmalvorlagen für die App

**Tech:** Python · Modal · Serverless GPU

---

### 🌐 Webprojekt

<!-- Titel und Frontend (React oder Angular?) prüfen und angleichen -->
**Fullstack-Webprojekt mit React und Spring Boot**

- RESTful API mit **Spring Boot**
- Containerisierung mit **Docker** und **Docker Compose**
- Build-Management mit Maven

**Tech:** Java · Spring Boot · React · Docker · Maven

---

## Code-Einblick

Meine Repositories sind privat. Für Einblick in den Quellcode im Rahmen eines Bewerbungsprozesses
schalte ich Ihnen gern zeitnah einen Lesezugang frei.

📧 [E-Mail](mailto:coloringpicturesforkids@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/stefanie-b-90113a217/)

---

<details>
<summary>🇬🇧 English summary</summary>

Freelance full-stack developer (React Native/Expo, Java/Spring Boot). I built and published **Coloring Pictures**,
a kids' app for iOS and Android: pixel-level coloring with React Native Skia, 11 learning games, 44 languages,
in-app purchases via RevenueCat, privacy by design for children (no ads, no tracking or analytics SDKs, no accounts; GDPR, COPPA) and over 240 Jest test files.
It includes a real-time multiplayer mode with a Spring Boot WebSocket backend and a privacy-first friends feature
(no accounts, no names, off by default).
I also built two internal tools: a server monitoring app (Expo + Spring Boot module, push alerts; technical metrics
and aggregate counts only, no personal data) and a local web app (TypeScript, Fastify, React) that combines the
aggregated download reports Apple and Google provide to developers.
My repositories are private – contact me for read access.

</details>

