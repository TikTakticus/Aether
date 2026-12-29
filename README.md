# AETHER — Dein lokaler Browser-Aufräumer & Datenschutz-Helfer

## 1. Was macht dieses Programm eigentlich?

Viele Websites laden im Hintergrund Dutzende Werbe-Skripte, Tracker (kleine Aufpasser, die dein Surfverhalten mitzählen) und nervige Cookie-Banner, die deinen Browser ausbremsen oder sogar das Scrollen blockieren.

**AETHER** zeigt dir übersichtlich, was auf einer Webseite wirklich bremst, hilft dir beim sicheren Aufräumen und blockiert Daten-Sammler – **komplett lokal auf deinem eigenen Rechner**, ohne Cloud, ohne Konto und ohne dass Daten an Dritte geschickt werden. Wenn eine Änderung doch einmal eine Seite stört, holst du mit einem Klick oder per Tastenkürzel sofort den alten Zustand zurück.

---

## 2. Die wichtigsten Funktionen (einfach erklärt)

Alle deine Einstellungen und der Verlauf werden automatisch im Browser gespeichert (`localStorage` – wie ein kleines Notizbuch direkt in deinem Browser), damit nach dem Schließen nichts verloren geht.

### Die 7 Bereiche im linken Menü

1. **Mission Control (Start-Übersicht)**
   - Zeigt dir den Gesamtzustand deiner Tabs als einfache Punktzahl von 0 bis 100, den geschätzten Daten- und Stromverbrauch sowie eine Liste aller offenen Tabs.
   - **Knopf „K3+K4 Safe-Clean“:** Räumt mit einem Klick nur offensichtlich überflüssige oder kaputte Elemente auf und lässt wichtige Seitenfunktionen sowie geschützte Domains (z. B. Online-Banking) komplett in Ruhe.
   - **Regler „Wiederkehrer“ & Schalter „Green Hosting“** *(standardmäßig AN)*: Rechnen dir realistisch aus, wie viel Datenvolumen und CO₂ durch das Aufräumen gespart wird.
   - **Knopf „Live-Audit starten“** *(oben rechts)*: Misst deinen aktuell geöffneten Browser-Tab sofort neu durch.

2. **Dependency Radar (Verbindungs-Karte)**
   - Zeigt wie ein U-Bahn-Plan, welche fremden Skripte und Dienste eine Webseite im Hintergrund nachlädt.
   - Du kannst zwischen **Radar-Ringen** und **Cluster-Ansicht** wechseln, Punkte anklicken und direkt prüfen, ob etwas sicher blockiert werden kann oder ob die Seite auf deine Schutzliste (**Whitelist**) soll.

3. **Audit & Deep-Clean (Aufräum-Liste)**
   - Sortiert alle Funde (langsame Skripte, Fehler-Schleifen, Tracker, überflüssige Cookies) in vier verständliche Gruppen: **Essentiell** (Finger weg!), **Mixed**, **Konditional** und **Redundant / Defekt**.
   - **Knopf „Dry-Run“ (Probelauf):** Bevor irgendetwas geändert wird, siehst du erst eine Vorschau mit Risikoeinschätzung. Erst wenn du bestätigst, wird die Änderung kurz getestet (**Canary-Test** – wie ein Sicherheits-Probelauf auf einer kleinen Teststrecke) und danach fest gespeichert.
   - **Schalter „CDP-Coverage“** *(standardmäßig **AUS**)*: Optionaler Profi-Schalter für eine tiefere Messung, wie viel Skript-Code tatsächlich genutzt wird. Im normalen Alltag kannst du ihn einfach aus lassen.

4. **DSGVO-Autopilot (Cookie-Banner & Sperren-Löser)**
   - **Schalter „DSGVO-Autopilot“** *(standardmäßig **AN**)*: Prüft Cookie-Banner, lehnt unnötiges Tracking automatisch ab und bewertet, wie fair oder aufdringlich ein Banner gestaltet ist.
   - **Schutz-Signale:** Sendet standardmäßig das Signal **GPC** *(„Global Privacy Control“ – ein digitales „Bitte nicht verfolgen“-Schild, standardmäßig **AN**)* und entfernt die Herkunfts-Adresse (**Referer**) nur bei Drittanbietern *(standardmäßig **AN**)*, damit normale Seitenwechsel nicht kaputtgehen. Das optionale Zusatz-Signal **ADPC** ist standardmäßig **AUS**.
   - **Schalter „Live-Takt“** *(standardmäßig **AUS**)*: Wiederholt den Prüflauf alle 6 Sekunden automatisch, wenn du ihn einschaltest.
   - **Sperren lösen ohne Paywall-Tricks:** Klemmende Scroll-Sperren oder liegengebliebene Cookie-Hintergründe werden gelöst, ohne Artikel-Texte zu entfernen. Bezahl-Schranken (*Pay-or-Okay* / Pur-Abo) werden ausdrücklich **nicht** umgangen – stattdessen markiert AETHER solche Tabs zum späteren Aufräumen beim Schließen.
   - **Art.-21-Bericht exportieren:** Speichert eine datensparsame Markdown-Zusammenfassung (ohne persönliche Daten) zu einer geprüften Webseite.

5. **Fixes, Regeln & A/B (Profile, Schutzliste & Vorher/Nachher-Test)**
   - **3 Aufräum-Profile:**
     - **Konservativ:** Besonders vorsichtig – stoppt nur klare Fehler-Schleifen und entfernt Tracking-Anhänge aus Links (z. B. `utm_*` oder `fbclid`).
     - **Ausgewogen** *(Standard)*: Entfernt zusätzlich überflüssige Tracker und liegengebliebene Cookies.
     - **Strikt** *(Vorsicht!)*: Maximale Bereinigung – greift deutlich härter ein und kann bei empfindlichen Webseiten eher mal etwas stören. Nutze dieses Profil am besten nur, wenn du die Schutzliste pflegst.
   - **Schalter „Auto-Modus aktiv“** *(standardmäßig **AUS**)*: Automatische geplante Läufe (stündlich, täglich oder wöchentlich) starten erst, wenn du diesen Schalter bewusst einschaltest.
   - **Safe-Domain-Whitelist (Schutzliste):** Trage hier wichtige Seiten ein (z. B. `sparkasse.de` für Online-Banking). Alles auf dieser Liste fasst AETHER niemals an.
   - **Eigene Regeln & A/B-Test:** Du kannst eigene Blockier-Regeln anlegen und per Vorher/Nachher-Test prüfen, wie viel schneller eine Seite nach dem Aufräumen reagiert.

6. **Time-Machine (Zurück-Button & Sicherheits-Verlauf)**
   - Funktioniert wie ein Spielstand-Speicher für jede einzelne Änderung. Mit einem Klick auf **Rollback** (Zurücksetzen) springst du exakt auf den Zustand vor einer Änderung zurück.
   - **Knopf „Checkpoint erstellen“:** Legt jederzeit einen eigenen manuellen Sicherungspunkt an.
   - **Knopf „Hash-Kette prüfen“:** Prüft per **SHA-256** *(ein digitaler Fingerabdruck, der sich bei der kleinsten Veränderung sofort ändert)*, ob dein Verlauf vollständig und unverfälscht ist.
   - **Quarantäne-Liste:** Wenn eine neue Regel eine Webseite stört, nimmt AETHER sie automatisch zurück und setzt die betroffene Domain in Quarantäne.

7. **Self-Test & Export (Selbstprüfung, Sprache & Berichte)**
   - **Knopf „Alle Selbsttests starten“:** Führt 10 eingebaute Funktionsprüfungen durch, damit du sofort siehst, ob alle Sicherheits- und Rechenfunktionen sauber laufen.
   - **Sprache & Design:** Umschalten zwischen **Deutsch (DE)** / **Englisch (EN)** und **Hell** / **Dunkel** (geht auch direkt oben in der Leiste).
   - **Berichte exportieren:** Lädt deine Analyse-Ergebnisse als **JSON**, **CSV** (für Tabellenprogramme) oder **Markdown** herunter.
   - **Knöpfe „Onboarding-Assistent öffnen“ & „Lab-Zustand zurücksetzen“:** Starten den kurzen Einrichtungs-Assistenten erneut oder setzen alle lokal gespeicherten Daten sauber auf Anfang zurück.

### Wichtige Knöpfe & Tastenkürzel (überall nutzbar)

| Tastenkürzel | Was passiert? |
| :--- | :--- |
| **`Alt + Shift + S`** | Öffnet oder schließt das kompakte **Side Panel** rechts (Kurz-Status, Whitelist-Schalter, *Quick-Clean*, Autopilot an/aus). |
| **`Alt + Shift + R`** | **Not-Aus (Panic):** Pausiert sofort alle aktiven Regeln und merkt sich den aktuellen Zustand. Nochmal drücken (**Panic-Resume**) stellt alles wieder her. |
| **`Esc`** | Schließt offene Vorschau-Fenster oder das Side Panel. |

---

## 3. Download, Voraussetzungen & Schnellstart (Schritt 1, 2, 3)

### Was du brauchst
- **Betriebssystem:** Windows, macOS oder Linux
- **Admin-Rechte:** **Nicht** erforderlich
- **Voraussetzung:** **Node.js (Version 20 oder neuer)** – das ist die kostenlose Laufzeitumgebung, die das Programm lokal auf deinem Rechner startet (Download unter `nodejs.org`).

### In 3 Schritten starten

**Schritt 1 – Projekt-Ordner öffnen**
Lade dieses Projekt herunter (oder klone es mit Git), entpacke es bei Bedarf und öffne in diesem Ordner ein Terminal (unter Windows z. B. *PowerShell* oder *Eingabeaufforderung*).

**Schritt 2 – Einmalig die nötigen Bausteine laden**
```bash
npm install
```

**Schritt 3 – AETHER starten und im Browser öffnen**
```bash
npm run dev
```
Öffne danach in deinem Browser die Adresse:
```text
http://localhost:3000
```
*(Tipp: Wenn du den kurzen Einrichtungs-Assistenten beim ersten Öffnen überspringen willst, ruf direkt `http://localhost:3000/?autostart=1` auf.)*

### Optionale Befehle für zwischendurch
```bash
npm test                 # Führt alle eingebauten Prüfungen aus
npm run lint             # Prüft den Code auf Tipp- und Typfehler
npm run build            # Baut eine fertige Version in dist/ sowie eine offline nutzbare Einzeldatei (aether_hygiene_engine.html)
npm run verify:privacy   # Prüft, dass keine E-Mails, lokalen Benutzerpfade, Schlüssel oder fremde Server-Links im Projekt stecken
```

---

## 4. Tipps & „Wenn mal was klemmt“

- **Eine Webseite reagiert plötzlich komisch?**
  Drücke sofort **`Alt + Shift + R`** (oder klicke links unten auf **Not-Aus (Panic)**). Alle Regeln werden in Sekundenbruchteilen pausiert. Sobald wieder alles normal läuft, kannst du die Seite in die **Whitelist** aufnehmen und per erneutem **`Alt + Shift + R`** alle übrigen Regeln verlustfrei wieder einschalten.
- **Einzelne Änderung rückgängig machen statt alles zu pausieren:**
  Gehe links auf **Time-Machine**, wähle den Eintrag aus und klicke auf **Rollback**. AETHER stellt exakt den vorherigen Zustand wieder her.
- **Warum lädt eine blockierte Seite nicht endlos neu?**
  AETHER hat eine eingebaute Endlosschleifen-Bremse: Wenn eine Seite klemmt, wird pro Webseite höchstens **1× in 10 Minuten** automatisch neu geladen. Danach schaltet das Programm sicher auf einen schonenden Rückfall-Modus um, damit dein Browser nicht einfriert.
- **Du willst komplett frisch von vorn anfangen?**
  Gehe auf **Self-Test & Export** und klicke auf **„Lab-Zustand zurücksetzen“**. Damit wird das lokale Browser-Notizbuch (`localStorage`) sauber geleert und alles startet wieder mit den Standardwerten.
- **Fehlermeldung beim Start (`Port 3000` schon belegt)?**
  Dann läuft auf deinem Rechner bereits ein anderes Programm auf Port 3000 (ein Port ist wie eine Hausnummer auf deinem PC). Schließe das andere Fenster oder beende den alten `npm run dev`-Prozess und starte danach erneut.

---

## 5. Lizenz, Copyright & rechtlicher Hinweis

- **Copyright:** `Copyright © 2026 Tiktakticus`
- **Lizenz:** Veröffentlicht unter der **MIT-Lizenz** – den vollständigen Lizenztext findest du in [`LICENSE`](./LICENSE).
- **Kurz erklärt:** Du darfst dieses Programm kostenlos nutzen, kopieren und anpassen – solange der Copyright-Hinweis (`Tiktakticus`) erhalten bleibt.
- **Haftung & Drittanbieter:** Nutzung auf eigene Gefahr, ohne Gewährleistung. Falls externe Dienste, Datenquellen, Bibliotheken oder Marken Dritter genutzt werden, liegen deren Rechte bei den jeweiligen Eigentümern; es besteht keine offizielle Verbindung zu diesen Anbietern.
- **Weitere Projekthinweise:** AETHER ist ein technisches Werkzeug für Browser-Hygiene und Datenschutz-Analysen und ersetzt ausdrücklich **keine Rechtsberatung**. Infos zu Datenschutz und genutzten Open-Source-Bibliotheken findest du in [`PRIVACY.md`](./PRIVACY.md) und [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md).
