# Hallo, ich bin Stefanie

**Full-Stack Softwareentwicklerin | M.Sc. Wirtschaftsinformatik**

Java · Spring Boot · Angular · React · React Native · Agentic Engineering

📍 Remote / <!-- Ort ergänzen --> · 💼 Verfügbar für Freelance-Projekte ab <!-- Datum ergänzen -->

Ich entwickle Software von der ersten Idee über die Konzeption und Umsetzung bis zur Veröffentlichung und zum Betrieb.

Mein Schwerpunkt liegt auf Web- und Mobile-Anwendungen sowie den dazugehörigen Backends. Dabei beschäftige ich mich auch mit Softwarearchitektur, automatisierten Tests, Deployment und dem Einsatz von KI-Agenten in der Softwareentwicklung.

---

## Tech Stack

<!-- Nur aufnehmen, wozu du im Gespräch etwas erzählen kannst (GraphQL, Hibernate, Jenkins, Kibana, Postman prüfen) -->

| Bereich | Technologien |
| --- | --- |
| **Programmiersprachen** | Java, TypeScript, JavaScript, Python, SQL, PHP |
| **Frontend & Mobile** | Angular, React, React Native, Expo, React Native Skia, React Navigation, Vite, HTML, CSS |
| **Backend & APIs** | Spring Boot, Spring Data JPA, Hibernate, REST, WebSocket, GraphQL, Node.js, Fastify, Maven |
| **Testing** | JUnit, Jest, Vitest, Maestro, Postman |
| **DevOps & Infrastruktur** | Git, GitHub Actions, Jenkins, Docker, Docker Compose, Linux, nginx, EAS Build & Update |
| **Monitoring & Tools** | Kibana, Jira |
| **KI & Agentic Engineering** | Claude Code, Stable Diffusion, LoRA, Modal |
| **Weitere Kompetenzen** | Internationalisierung, RevenueCat, Privacy by Design, iOS Privacy Manifest |

---

## Projekte

### 🎨 Ausmalbilder und Spiele

Eigenständig konzipierte, entwickelte und veröffentlichte App für iOS und Android mit kreativen Ausmalfunktionen, 11 Lernspielen und einem Online-Mehrspielermodus für bis zu 8 Spieler.

<a href="https://apps.apple.com/app/id6756795786"><img src="https://tools.applemarketingtools.com/api/badges/download-on-the-app-store/black/de-de" alt="Laden im App Store" height="45"></a>
<a href="https://play.google.com/store/apps/details?id=com.coloringpictures.ausmalbilder"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/de_badge_web_generic.png" alt="Jetzt bei Google Play" height="66"></a>

#### Frontend & Funktionen

- Ausmalen auf Pixelebene mit React Native Skia und eigenem Scanline-Flood-Fill-Algorithmus
- Pinsel, Undo/Redo, Speichern und Drucken
- 11 Lernspiele mit eigenständigen, UI-unabhängigen Spiel-Engines
- Online-Multiplayer für bis zu 8 Spieler
- Freunde-Funktion ohne Benutzerkonten
- Unterstützung von 44 Sprachen
- Automatisierte Optimierung sprachabhängiger Schriftdateien
- Bild-Paging und Offline-Caching
- In-App-Käufe und Abonnements über RevenueCat

#### Backend & Infrastruktur

- Spring-Boot-Backend mit REST-API
- WebSocket-Kommunikation für Echtzeit-Multiplayer
- Verwaltung von Spielräumen, Ranglisten und Einladungen
- Serverseitige Validierung von Spielergebnissen
- Automatisches Wiederverbinden bei Verbindungsabbrüchen
- Hosting und Bereitstellung der Bildinhalte auf einem eigenen Linux-Server
- Betrieb hinter nginx
- Automatisiertes Deployment mit GitHub Actions

#### Qualität & Datenschutz

- Über 240 Jest-Testdateien mit definierten Coverage-Schwellen
- Automatisierte E2E-Tests mit Maestro
- EAS Build und Over-the-Air-Updates
- Keine Werbung, keine Tracking-SDKs und keine Benutzerkonten
- Parental Gates und Privacy by Design
- Datensparsame Umsetzung der Multiplayer- und Freunde-Funktionen

**Tech:** React Native · JavaScript · Expo · React Native Skia · Java · Spring Boot · REST · WebSocket · nginx · GitHub Actions · RevenueCat · Jest · Maestro

---

### 📊 Server-Monitoring

Internes Werkzeug für den technischen Betrieb: Auslastung des Servers im Blick behalten und bei Engpässen rechtzeitig reagieren. Erfasst werden ausschließlich technische Kennzahlen und Gesamtzahlen – keine personenbezogenen Daten.

- Spring-Boot-Modul zur Erfassung von CPU, RAM, Festplattenauslastung und Uptime
- Anzahl offener Spielräume und gleichzeitiger Verbindungen zur Kapazitätsplanung
- Konfigurierbare Warn- und Kritisch-Schwellen
- Automatische Push-Benachrichtigungen bei Engpässen
- Gesicherte REST-API mit Rate Limiting
- Interne Mobile-App mit Dashboard und Verlauf der Serverauslastung
- Sichere lokale Speicherung der Zugangsdaten

**Tech:** Java · Spring Boot · React Native · Expo · TypeScript · Expo Notifications · SecureStore · Jest · nginx

---

### 📈 Store-Statistik

Lokale Webanwendung zur gemeinsamen Auswertung der Downloadzahlen aus dem Apple App Store und Google Play Store. Grundlage sind ausschließlich die zusammengefassten Berichte, die Apple und Google Entwicklern bereitstellen – kein Tracking, keine Daten einzelner Nutzer.

- Anbindung der App Store Connect API mit JWT-Authentifizierung
- Anbindung der Google-Play-Berichte über Google Cloud Storage
- Automatisierter täglicher Datenabruf
- Vergleich und Visualisierung der Downloadzahlen
- Lokale Datenspeicherung und CSV-Export
- TypeScript-Monorepo mit gemeinsamem Datenmodell
- Datenvalidierung mit Zod
- Demo-Modus mit synthetischen Daten

**Tech:** TypeScript · Node.js · Fastify · React · Vite · Recharts · Zod · Vitest

---

### 🤖 KI-Bildgenerierung

Entwicklung und Erprobung einer KI-basierten Pipeline zur Generierung von Ausmalbildern.

- GPU-basierte Bildgenerierung mit Stable Diffusion
- Einsatz angepasster LoRA-Modelle
- Python-basierte Bildverarbeitung
- Containerisierte Generierungsumgebung mit Docker
- Automatisierte Batch-Generierung
- Nutzung serverloser GPU-Infrastruktur über Modal

Die Bildbereitstellung erfolgte ursprünglich über Modal und wurde inzwischen auf einen eigenen Server umgestellt.

**Tech:** Python · Stable Diffusion · LoRA · Docker · Modal

---

### 🌐 Full-Stack-Webprojekt

Entwicklung einer Webanwendung mit React und Spring Boot.

- Komponentenbasiertes React-Frontend
- REST-Schnittstellen mit Spring Boot
- Containerisierung mit Docker und Docker Compose
- Build-Management mit Maven

**Tech:** Java · Spring Boot · React · REST · Docker · Maven

---

## KI & Agentic Engineering

Ich nutze Claude Code und KI-Agenten als Werkzeuge in meinem Entwicklungsalltag:

- Konzeption und technische Spezifikation
- Implementierung und Refactoring
- Erstellung und Erweiterung automatisierter Tests
- Fehleranalyse und Code-Reviews
- Technische Dokumentation

Die Architekturentscheidungen sowie die Prüfung der Ergebnisse bleiben dabei in meiner Verantwortung.

---

## Code-Einblick

Meine Repositories sind privat. Im Rahmen eines Bewerbungsprozesses schalte ich Ihnen gern zeitnah einen Lesezugang zu ausgewählten Projekten frei.

---

## Kontakt

<!-- Tipp: eine eigene, berufliche E-Mail-Adresse statt der Support-Adresse der App -->

📧 [E-Mail](mailto:coloringpicturesforkids@gmail.com)

💼 [LinkedIn](https://linkedin.com/in/stefanie-b-90113a217/)

