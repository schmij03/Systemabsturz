# Systemabsturz: Escape Game für Zyklus 3

Ein digitales Escape Game für die Sekundarstufe I (12 bis 15 Jahre) zu Kryptografie, Algorithmen und Netzwerken.

**Story:** Die fiktive Hackergruppe NULLBYTE hat das Schulnetz gesperrt. Vier Teams spielen parallel, jedes Team hat ein Tablet oder einen Laptop mit dem «Notfall-Terminal» der Schule (im Folgenden «Tablet» für beide Geräte). In 40 Minuten knacken die Teams drei Sicherheitsprotokolle und lösen den Override aus, bevor NULLBYTE alle Daten löscht.

Die App ist eine rein statische Webseite (HTML, CSS, JavaScript). Sie braucht keinen Server, keine Datenbank und keinen Build-Schritt und läuft direkt auf GitHub Pages.

## Lehrplanbezug und Lernziele

Grundlage ist der Lehrplan 21 Kanton Luzern, Modullehrplan Medien und Informatik (Stand 29.2.2016), vor allem der Kompetenzbereich MI.2 Informatik im Zyklus 3. «Z2» heisst: Aufbau aus Zyklus 2, im Spiel angewendet und vertieft.

| Teil | Kompetenzen |
|---|---|
| Protokoll 1, Kryptografie | MI.2.1c (Z2) Geheimschriften, MI.2.3n (Z3) Risiken unverschlüsselter Datenübermittlung |
| Protokoll 2, Algorithmen | MI.2.2c bis f (Z2) Abläufe lesen, darstellen, programmieren und testen, MI.2.2g und i (Z3) eigene Lösungswege programmieren und vergleichen, MI.2.1i (Z3) logische Operatoren |
| Protokoll 3, Netzwerke | MI.2.1f (Z3) Netzstrukturen, MI.2.2b (Z2) Lösungswege prüfen, MI.2.3m (Z3) Internet als Infrastruktur |
| Story und Override | MI.2.3h (Z2) Datenverlust und Schutzmassnahmen, MI.1.1e (Z3) Risiken erkennen und Konsequenzen für das eigene Verhalten ziehen |

**Lernziel Datensicherheit:** Die Schülerinnen und Schüler erkennen, wie schwache Passwörter, entsperrte Geräte und unvorsichtige Klicks Daten gefährden, und nennen Massnahmen, die Daten schützen. Die drei Protokolle zeigen dabei das Prinzip mehrerer Schutzschichten. Die ausführliche Tabelle mit dem Bezug zum Spiel steht in der Unterrichtsinfo (siehe unten) und im Leitfaden.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.html` | Startseite: Teamname eingeben, Spiel starten, unauffälliger Link «Gerät prüfen» (Technikcheck) |
| `terminal.html` | Spielansicht der Teams mit den drei Protokollen, Countdown, Help-Desk und Punkten |
| `spielleitung.html` | Beamer-Ansicht oben (grosser Countdown, Story-Texte, Botschaft von NULLBYTE, Schlussszene), darunter die Steuerung mit Kopfleiste und vier Reitern: «1 Vorbereiten», «2 Spiel durchführen», «3 Nach dem Spiel», «Lösungen und Extras» |
| `css/style.css` | Gestaltung im Terminal-Look |
| `js/app.js` | Hauptlogik, **alle Einstellungen oben in der Datei** (PIN, Spieldauer, Punkte, Hashes, Texte, Tipps) |
| `js/blocks.js` | Protokoll 2: Scratch-Blöcke mit Blockly und eigener Interpreter |
| `js/maze.js` | Protokoll 2: drei Labyrinthe (Schwierigkeitsstufen), Signaturen, Blocklimit, Energie und Darstellung von ANTI-V |
| `lib/blockly/` | Lokale Kopie von Blockly 13.3.0 (Apache 2.0) für den Offline-Betrieb |
| `sounds/` | Platzhalter für Töne (sonst synthetische Töne), siehe `sounds/README.md` |
| `audio/tts/` | Sprachaufnahmen (Stimme Thorsten, CC0) und `verzeichnis.json` |
| `werkzeuge/` | `tts_erzeugen.py` erzeugt die Sprachaufnahmen neu, `texte_exportieren.js` liest dafür die Texte aus `js/app.js` |
| `img/` | Maske von NULLBYTE (`maske.svg`, eigene Zeichnung) und Hintergrundbild der Spielanweisung (`hintergrund-anweisung.webp`). Hintergrundbild KI-generiert (Gemini) |
| `material/` | Teamsets pro Stufe als eigenständige HTML-Dateien (Vorrat zum direkten Verlinken) |
| `js/netzwerke.js` | Netzwerkpläne für Protokoll 3 pro Stufe mit Lösung |
| `js/technikcheck.js` | Technikcheck vor dem Spiel: lokaler Speicher, Ton, Sprachaufnahmen, Blockly, Startsignal (ntfy.sh) und Offline-Cache |
| `tests/` | Automatische Prüfungen mit Node.js (Spiellogik, Lösungsliste, Lehrplanstufen, Technikcheck, Offline-Cache) |
| `js/unterrichtsinfo.js` | Fenster «Einsatz im Unterricht» in der Spielleitung: Lehrplanbezüge, Einsatzideen, Differenzierung (Texte oben in der Datei) |
| `druck/` | Druckmaterial: komplettes Teamset (`teamset.html`) und Einzelblätter, Inhalt in `seiten.js`, Gestaltung in `druck.css` |
| `sw.js` | Service Worker: speichert alles für den Offline-Betrieb |
| `firebase.json`, `.github/workflows/` | Firebase Hosting und automatische Veröffentlichung mit GitHub Actions (siehe unten) |
| `TESTPLAN.md` | Kurzer Testplan vor dem Einsatz |

## Veröffentlichen über GitHub Pages

1. Dieses Repository auf GitHub öffnen (oder forken, wenn ihr eine eigene Version wollt).
2. Oben auf **Settings** klicken.
3. Links im Menü **Pages** wählen.
4. Unter «Build and deployment» bei **Source** «Deploy from a branch» wählen.
5. Bei **Branch** `main` und den Ordner **`/ (root)`** wählen, dann **Save**.
6. Nach ein bis zwei Minuten erscheint oben die Adresse, zum Beispiel `https://BENUTZERNAME.github.io/REPOSITORY/`.

Die Startseite für die Teams ist dann `https://BENUTZERNAME.github.io/REPOSITORY/index.html`, die Beamer-Ansicht `.../spielleitung.html`.

Hinweis: Damit die Seite auf GitHub Pages erscheint, muss der Spielstand im Branch `main` liegen. Wird auf einem anderen Branch entwickelt, diesen zuerst in `main` mergen.

## Veröffentlichen über Firebase Hosting (automatisch)

Zusätzlich zu GitHub Pages kann das Spiel automatisch auf Firebase Hosting erscheinen. Der Workflow `.github/workflows/firebase-hosting.yml` führt bei jedem Push und Pull Request die automatischen Prüfungen aus. Danach veröffentlicht er:

* bei einem Push auf `main` die **Live-Version** unter `https://PROJEKT-ID.web.app/`,
* bei einem Pull Request eine **Vorschau** mit eigener Adresse (7 Tage gültig). Die Adresse erscheint als Kommentar im Pull Request.

Hochgeladen werden nur die Dateien des Spiels. `tests/`, `werkzeuge/`, `README.md`, `TESTPLAN.md` und versteckte Dateien bleiben weg (Liste `ignore` in `firebase.json`). Seiten, Skripte und Stilvorlagen werden ohne Zwischenspeicher im Browser ausgeliefert, damit Änderungen sofort ankommen. Offline läuft das Spiel weiterhin über den Service Worker.

Einmalig einrichten:

1. In der [Firebase-Konsole](https://console.firebase.google.com/) ein Projekt anlegen (Google Analytics braucht es nicht) und links **Hosting** öffnen und die Einrichtung starten. Die Schritte zur Firebase-CLI können übersprungen werden.
2. Die **Projekt-ID** notieren (Zahnrad > **Projekteinstellungen**, zum Beispiel `systemabsturz-12345`).
3. Unter **Projekteinstellungen > Dienstkonten** auf **Neuen privaten Schlüssel generieren** klicken. Es wird eine JSON-Datei heruntergeladen. Sie ist ein Passwort für das ganze Firebase-Projekt: nie ins Repository legen und nach Schritt 4 löschen.
4. Im GitHub-Repository **Settings > Secrets and variables > Actions** öffnen:
   * im Reiter **Secrets** mit **New repository secret** das Secret `FIREBASE_SERVICE_ACCOUNT` anlegen und den ganzen Inhalt der JSON-Datei einfügen,
   * im Reiter **Variables** mit **New repository variable** die Variable `FIREBASE_PROJECT_ID` mit der Projekt-ID anlegen.
5. Unter **Actions** den Workflow «Firebase Hosting» mit **Run workflow** auf `main` starten oder einfach auf `main` pushen.

Solange die Variable `FIREBASE_PROJECT_ID` fehlt, laufen nur die Prüfungen, veröffentlicht wird nichts. Pull Requests aus Forks erhalten keine Secrets und bekommen deshalb keine Vorschau.

Von Hand veröffentlichen geht mit der [Firebase-CLI](https://firebase.google.com/docs/cli): `firebase deploy --only hosting --project PROJEKT-ID`.

Hinweis: Die vorbereiteten Teamsets in `material/` nennen als Adresse des Terminals GitHub Pages. Die Druckseiten unter `druck/` setzen dagegen die Adresse ein, unter der sie geöffnet werden. Wer nur Firebase nutzt, druckt das Teamset darum über die Spielleitung.

## Vor dem ersten Einsatz

* **Selbst ausprobieren:** Das Spiel einmal ganz durchspielen (ca. 45 Minuten), am besten im Schulzimmer mit dem WLAN der Schule: Spielleitung auf dem Laptop, ein zweites Fenster oder Tablet als Team. Anleitung in Schritten im Leitfaden, Seite 3 «Zuerst selbst ausprobieren».
* **Voraussetzungen der Klasse:** Auf Stufe leicht ohne Vorwissen spielbar. Für mittel helfen Scratch-Grundlagen (Schleife, «falls dann sonst»), für schwer zusätzlich «und» und «nicht». Die Cäsar-Verschlüsselung vorher nicht erklären, sie ist Teil des Rätsels. Details im Leitfaden, Seite 2 «Was die Klasse mitbringen sollte».
* **Material:** pro Team ein Dossier (7 Seiten, die Bastelvorlagen der Chiffrierscheibe auf festem Papier), eine Schere, eine Musterklammer, Stifte und ein geladenes Tablet oder Laptop. Für die Lehrperson der Leitfaden mit Lösungen. Weitere Gegenstände wie Kisten oder Schlösser braucht es nicht.
* **Technikcheck** auf der Spielleitung und auf einem Gerät der Teams (siehe unten).

## Ablauf in der Lektion

1. **Material drucken** (auf `spielleitung.html` im Reiter «1 Vorbereiten», Abschnitt «Material drucken»): pro Team ein **Teamset** der gewählten Stufe, 7 Seiten im Layout der Word-Vorlagen (rote Linie, Oberzeile, Titel mit Stufen-Abzeichen):
   * Seite 1 **Auftrag:** Lage, Teamname und Beitrittscode, Anmeldung mit Adresse des Terminals, die drei Protokolle, Regeln, Notizen.
   * Seiten 2 bis 4 **Protokoll 1:** «Die Nachricht von NULLBYTE» mit dem Geheimtext der gewählten Stufe (standardmässig eingedruckt, passend zum eingestellten Code, abschaltbar mit «Geheimtext eindrucken»), Feldern für Verschiebung, Klartext, Code und Bonusfrage, dann die grosse Scheibe (172 mm, Klartext) und die kleine Scheibe (142 mm, Geheimtext) mit Bauanleitung. Am besten auf festes Papier.
   * Seite 5 **Protokoll 2:** Vorgehen, verfügbare Blöcke nach Kategorie (Scratch-Farben), Regeln mit Blocklimit, Energie, Effizienzbonus und Hinweis auf die Bonusfrage, Planungsfeld und Signaturen.
   * Seiten 6 und 7 **Protokoll 3:** «Routing reparieren» mit Auftrag und Lösungsfeldern, dann der Netzwerkplan im Querformat mit Legende.
   * Kachel **«Gesamtes Dossier»** öffnet `druck/teamset.html`: Die Stufe der Spielleitung ist vorgewählt und lässt sich oben im Dossier umstellen, gleich wie bei den Einzelblättern. Das Dossier passt sich an den eingestellten Code an und hat den Knopf «Als HTML herunterladen» (eigenständige Datei ohne Skriptdateien, auch offline). Fertige Dateien liegen zusätzlich in `material/Systemabsturz_Teamset_<Stufe>.html`. Einzelblätter: `druck/auftrag.html`, `druck/protokoll1.html`, `druck/protokoll2.html`, `druck/protokoll3.html`.
   * Druckeinstellung A4, «Tatsächliche Grösse» (100 %), farbig. Der Netzwerkplan druckt automatisch quer.
   * **Leitfaden für die Spielleitung** (Kachel «Leitfaden Spielleitung», `druck/leitfaden.html`, 11 Seiten im gleichen Layout): Vorbereitung mit Checkliste, Voraussetzungen der Klasse (Vorwissen je Protokoll, passende Stufe, was tun bei fehlendem Vorwissen), Testlauf für die Lehrperson vor dem ersten Einsatz, Druckliste und Material, Ablauf der Lektion, Tastatur, Notfälle, Punkte, Lösungen der gewählten Stufe, alle Help-Desk-Tipps und die Unterrichtsinfo. Die Lösungen (und die PIN) werden erst nach Eingabe der PIN eingeblendet. Das verhindert versehentliches Anzeigen, ist aber kein Zugriffsschutz gegenüber Personen mit Zugriff auf den Quellcode. Drucken oder «Als HTML herunterladen» (mit Lösungen, wenn sie eingefügt sind). Inhalt in `druck/leitfaden.js`.
   * Inhalt aller Blätter: `druck/seiten.js`, Gestaltung: `druck/druck.css`. Nach Änderungen die Download-Dateien mit `node werkzeuge/teamsets_erzeugen.js` neu erzeugen.
2. **Vorbereitung:** Auf dem Beamer-Laptop `spielleitung.html` öffnen, die Stufe wählen (gilt für alle drei Protokolle) und bei Bedarf einen eigenen Code für Protokoll 1 einstellen. Tablets liegen mit geöffneter Startseite `index.html` bereit.
3. **Spiel starten:** «▶ Spiel starten» drücken. Der Beamer wechselt in den **Vollbildmodus** und **NULLBYTE meldet sich** mit Maske, getipptem Text und Hackerstimme.
4. **Spielanweisung:** Direkt nach der Botschaft erscheint die **Spielanweisung**, darüber gross der **Beitrittscode** (fünf Buchstaben) und die Adresse des Notfall-Terminals. Die Anweisung wird Absatz für Absatz vorgelesen und hervorgehoben. **Jetzt verteilt ihr das gedruckte Material.** Die Teams geben Teamname und Beitrittscode ein, tippen auf «Spiel starten» und danach auf «Wir sind bereit». Die Tablets warten verdeckt.
5. **Aufgaben erhalten:** Am Ende der Anweisung startet automatisch der Countdown auf dem Beamer und alle Tablets erhalten innerhalb weniger Sekunden ihre Aufgaben («Aufgaben empfangen», Protokoll 1). Der Beitrittscode bleibt klein auf der Leinwand, damit Nachzügler noch einsteigen können (sie starten sofort mit derselben Restzeit).
6. Abkürzen: Während der Botschaft sind keine Knöpfe sichtbar. Mit der Tastatur des Beamer-Laptops springt <kbd>Leertaste</kbd> oder <kbd>→</kbd> zur Spielanweisung, <kbd>Esc</kbd> bricht ab. In der Anweisung gibt <kbd>→</kbd> oder <kbd>Enter</kbd> die Aufgaben sofort frei, in der Steuerung unter «Probleme?» «Aufgaben sofort freigeben».
7. **Schluss:** «System gerettet» zeigt die Schlussszene und hält den Beamer-Countdown an.

Für die nächste Runde: «Spiel zurücksetzen (PIN)» im Reiter «3 Nach dem Spiel» (erzeugt einen neuen Beitrittscode; Schwierigkeit und eigener Code für Protokoll 1 bleiben erhalten). Die Geräte der Teams müssen nicht zurückgesetzt werden: Nach Spielende tippen die Teams auf «Neues Spiel», oder sie melden sich auf der Startseite mit dem neuen Beitrittscode an.

### Wie kommt das Startsignal auf die Tablets?

Das Spiel hat keinen eigenen Server. Das Startsignal läuft deshalb über den freien Benachrichtigungsdienst [ntfy.sh](https://ntfy.sh): Die Spielleitung sendet eine kurze Nachricht an einen Kanal, dessen Name den Beitrittscode enthält, und die wartenden Tablets fragen alle 3 Sekunden nach. Der Beitrittscode bestimmt den Kanal. Die Nachricht enthält Endzeit, Stufe, Absturzuhrzeit und Sendezeit; bei eigenem Code zusätzlich Geheimtext, Hash und Verschiebung. **Teamnamen und Punkte werden nicht übertragen.** Wie bei jedem Netzwerkdienst fallen beim Anbieter Verbindungsdaten an. Tablets, die sich erst nach dem Start anmelden oder neu laden, erhalten das Signal ebenfalls (es bleibt 6 Stunden abrufbar; abgelaufene oder ungültige Signale werden verworfen).

**Fälschung erschweren:** Der Kanal ist öffentlich. Wer den Beitrittscode von der Leinwand abliest, könnte selbst eine Startnachricht senden. Die Tablets übernehmen deshalb immer die *älteste* gültige Startnachricht, eine spätere Fälschung ersetzt das Signal der Spielleitung also nicht. Ein eigener Code für Protokoll 1 wird nur angenommen, wenn Geheimtext, Verschiebung und Hash zusammenpassen. Nach dem Senden prüft die Spielleitung, ob ihr Signal das erste war, und warnt sonst («Fremdes Startsignal entdeckt»); dann die Runde zurücksetzen und mit dem neuen Code nochmals starten. Ganz verhindern lässt sich eine Fälschung ohne eigenen Server nicht. Während einer Runde lassen sich Stufe und Code für Protokoll 1 nicht mehr ändern, erst nach «Spiel zurücksetzen (PIN)».

* Voraussetzung: Beamer-Laptop und Tablets haben Internet, und das Schulnetz blockiert ntfy.sh nicht. Am besten vor der Lektion einmal testen.
* **Ohne Internet:** Auf jedem Tablet «Spielleitung: manuell starten (PIN)» tippen. Der Countdown startet dann mit 40:00 (oder synchron, wenn der Tablet-Link `?ende=HH:MM` verwendet wurde).
* Server und Kanalname stehen oben in `js/app.js` (`SIGNAL_SERVER`, `SIGNAL_PRAEFIX`). Wer will, kann einen eigenen ntfy-Server betreiben und dort eintragen.

### Alternative: synchronisieren über die Uhrzeit

Ohne Startsignal funktioniert weiterhin die Synchronisation über die Uhrzeit: Im Bereich «Countdown synchronisieren» ein Spielende wählen und auf den Tablets den Link `index.html?ende=10:45` öffnen. Dann braucht es keinen Beitrittscode, und jedes Tablet startet beim Klick auf «Spiel starten» sofort mit dem Countdown bis 10:45 (die Uhren der Geräte sollten automatisch gestellt sein). Eine Endzeit, die schon vorbei ist (zum Beispiel ein alter Link aus dem Verlauf), gilt als nicht gesetzt: Die Startseite weist darauf hin und verlangt den Beitrittscode. Bei einer Anmeldung mit Beitrittscode gilt immer die Endzeit des Startsignals. Ohne Beitrittscode und ohne `?ende` lässt sich ein Tablet nur mit der PIN starten.

### Spiel einstellen (vor dem Start)

Auf `spielleitung.html` im Reiter **«1 Vorbereiten»**:

* **Schwierigkeit** Leicht, Mittel oder Schwer. Sie bestimmt die **Verschiebung der Chiffrierscheibe in Protokoll 1** (Leicht 4, Mittel 6, Schwer 8), das Labyrinth in Protokoll 2 und den **Netzwerkplan in Protokoll 3** (inklusive Tipps und Fallen). Druckt das passende Teamset (Abschnitt «C Material drucken», die gewählte Stufe ist vorgewählt). Die Übersicht unter der Stufenwahl zeigt pro Stufe, was sie schwierig macht (Protokoll 2: «Einfacher Weg», «Abzweigungen», «Infizierte Felder meiden» mit Blocklimit). Der Override-Code ist auf allen Stufen 109.

| Stufe | Protokoll 1 | Netzwerk Protokoll 3 | Richtiger Weg (Summe 109) | Schwierigkeit |
|---|---|---|---|---|
| Leicht | Verschiebung 4 (A wird zu E, Unterschrift RYPPFCXI) | 14 Server, 4 infiziert, 25 Verbindungen | A, F, G, C, D, E, Z (6 Verbindungen) | Der direkte Weg durch die Mitte ist infiziert, der saubere Weg macht einen Bogen nach oben |
| Mittel | Verschiebung 6 (A wird zu G, Unterschrift TARRHEZK) | 18 Server, 5 infiziert, 32 Verbindungen | A, B, G, H, L, P, Q, Z (7 Verbindungen) | Alle kurzen Wege sind infiziert, der saubere Weg führt im Zickzack von oben nach unten |
| Schwer | Verschiebung 8 (A wird zu I, Unterschrift VCTTJGBM) | 22 Server, 7 infiziert, 38 Verbindungen | A, Q, R, S, M, H, I, J, K, Z (9 Verbindungen) | Viele verlockende Abkürzungen, der saubere Weg beginnt ganz unten und steigt quer durchs Netz |

Fallen: Gibt ein Team die Summe eines infizierten Weges ein, der kürzer ist als der richtige (verlockende Abkürzung), warnt das Terminal «Euer Weg führt über einen infizierten Server!». Umwege: Gibt ein Team die Summe eines sauberen, aber längeren Weges ein, meldet das Terminal «Euer Weg ist sauber, aber es gibt einen Weg mit weniger Verbindungen.». Netzwerke ändern: `js/netzwerke.js` anpassen und mit `node werkzeuge/netzwerke_pruefen.js --hashes` prüfen (eindeutiger Weg) und die Hashes für `HASHES.protokoll3Fallen` und `HASHES.protokoll3Umwege` in `js/app.js` erzeugen (der Konfigurationsgenerator der Spielleitung rechnet beides ebenfalls mit). Danach die Teamsets mit `node werkzeuge/teamsets_erzeugen.js` neu erzeugen.

* **Code für Protokoll 1:** Eigenen dreistelligen Code eingeben (freiwillig), «Übernehmen (PIN)». Die Verschiebung ergibt sich aus der Stufe und passt sich bei einem Stufenwechsel automatisch an. Die geheime Nachricht wird automatisch neu verschlüsselt («... DER ERSTE CODE LAUTET VIER EINS ACHT ...») und mit dem Startsignal an die Tablets geschickt. Auch die Help-Desk-Tipps (Unterschrift von NULLBYTE, Stellung der Scheibe) und das Druckblatt `druck/protokoll1.html` passen sich an. Übertragen werden nur Geheimtext und Hash, nie der Code. «Standard» stellt den Code aus `js/app.js` wieder her.
* Dauerhaft ändern: Im Bereich «Konfiguration erzeugen» den neuen Code eintragen. Die Ausgabe enthält `HASHES.protokoll1`, `P1_VERSCHIEBUNG` und `P1_GEHEIMTEXT` für `js/app.js`. Der Geheimtext für die anderen Stufen wird daraus automatisch umgeschlüsselt. Die Verschiebungen je Stufe stehen in `P1_VERSCHIEBUNG_STUFEN`.

### Die drei Protokolle

Jedes gelöste Protokoll schaltet im Terminal das nächste frei. Weitere Gegenstände (Kisten, Schlösser) braucht es nicht.

* **Protokoll 1, Kryptografie (Papier):** Cäsar-Nachricht mit der Chiffrierscheibe entschlüsseln (Buchstaben innen auf der roten Scheibe suchen, aussen ablesen), dreistelligen Code im Terminal eingeben. Danach folgt eine freiwillige Bonusfrage (ein Versuch, plus 10 Punkte): Bei wie vielen der 26 Stellungen der Scheibe wird die Nachricht wirklich verändert? Antwort 25.
* **Protokoll 2, Algorithmen (Tablet):** Mit Scratch-ähnlichen Blöcken den Antiviren-Roboter ANTI-V durch ein Labyrinth programmieren. Die Viren-Signaturen sind die gelben Zahlen im Labyrinth (erklärt im Einstieg und in Tipp 1). ANTI-V sammelt jede Zahl ein, über die er läuft. Er muss das Ziel erreichen und dabei genau die Signaturen 3, 8, 5 einsammeln, ohne ein rotes Feld zu betreten. Danach folgt eine freiwillige Bonusfrage mit vier Antworten: Wann hört «wiederhole bis Ziel erreicht» auf? Antwort B, sobald ANTI-V auf dem Zielfeld steht (ein Versuch, plus 10 Punkte).
* **Protokoll 3, Netzwerke (Papier):** Auf dem Netzwerkplan den Weg von A nach Z mit den wenigsten Verbindungen ohne infizierte Server finden, erst danach die Kennzahlen addieren und die Summe als Override-Code eingeben. Danach den roten Buzzer «OVERRIDE AUSLÖSEN» drücken.

### Protokoll 2: Regeln, Stufen und Effizienzbonus

* **Schleife ist Pflicht:** Ein Programm ohne «wiederhole bis Ziel erreicht» startet nicht («Ihr müsst mit der Schleife arbeiten»).
* **Blocklimit:** Pro Stufe darf das Programm höchstens so viele Blöcke haben, wie die Musterlösung braucht (ohne «wenn Programm startet»). Es zählen nur die Blöcke unter «wenn Programm startet». Lose Blöcke zählen nicht, so können Teams Blöcke austauschen (höchstens 3 lose Blöcke, dann wird die Toolbox grau). Ist das Programm länger als das Limit, startet es nicht und die Anzeige wird rot. Ein Programm ohne Schleife wäre viel zu lang und passt deshalb nie ins Limit. Die Anzeige «Blöcke 7 / 15 (+1 lose)» zeigt den Stand.
* **Energie:** ANTI-V darf nur so viele Felder gehen, wie der richtige Weg lang ist («Energie 16 / 16»). Umwege und Hin-und-her-Laufen enden mit «Energie leer!».
* **Effizienzbonus:** Wer Protokoll 2 löst, erhält 10 Punkte plus 5 Punkte für jeden Block unter dem Limit. Die Musterlösung gibt also 10 Punkte, eine kürzere Lösung mehr. Teams dürfen nach dem Lösen weiter optimieren: Ein neuer Rekord bringt die Differenz als Zusatzpunkte.
* **Schwierigkeitsstufen** (Auswahl auf `spielleitung.html` im Reiter «1 Vorbereiten», wird mit dem Startsignal an die Tablets geschickt; alternativ per Link `index.html?stufe=leicht`):

| Stufe | Labyrinth | Nötige Idee | Blocklimit | Energie | Kürzeste bekannte Lösung |
|---|---|---|---|---|---|
| Leicht | Gang mit Ecken, keine roten Felder, Toolbox ohne Operatoren | falls vorne frei, dann vor, sonst rechts drehen | 5 | 38 | 5 Blöcke |
| Mittel (Standard) | Rechte-Hand-Labyrinth, rote Felder nur als Falle für falsche Regeln | Rechte-Hand-Regel | 9 | 16 | 8 Blöcke |
| Schwer | wie Mittel, aber ein rotes Feld direkt rechts am Weg | Rechte-Hand-Regel mit «und» und «nicht» | 15 | 16 | 11 Blöcke |

Die Signaturen sind auf allen Stufen 3, 8, 5. Die Musterlösungen aller Stufen stehen in der Lösungsansicht der Spielleitung (PIN). Die Tipps im Help-Desk passen sich der Stufe an und führen in drei Stufen näher zur Lösung, ohne das Programm vollständig vorzugeben.

**Hilfen im Terminal:**

* Unter dem Labyrinth steht: «Rechts und links aus Sicht von ANTI-V (oranger Pfeil = Blickrichtung). Jedes Feld kostet 1 Energie.»
* Liegen lose Blöcke im Arbeitsbereich, erscheint «Graue Blöcke hängen nicht am Programm und werden nicht ausgeführt.»
* Erreicht ANTI-V das Ziel mit falschen Zahlen, nennt die Meldung die eingesammelten Zahlen, zum Beispiel «Ziel erreicht, aber falsche Signaturen (3, 1, 2). ANTI-V hat einen anderen Weg genommen.» oder «… nur 1 Signatur eingesammelt (3).»
* «Zurück zum Start» setzt ANTI-V zurück, das Programm bleibt erhalten.

### Help-Desk und Punkte

* Start mit 100 Punkten, plus 20 pro gelöstem Protokoll, minus 20 pro Joker, plus 1 Punkt pro volle Minute Restzeit beim Override, plus 10 für jede der beiden Bonusfragen (nach Protokoll 1 und 2), plus Effizienzbonus in Protokoll 2 (10 Punkte plus 5 pro eingespartem Block).
* Jedes Team hat 3 Joker. Ein Joker zeigt die nächste Tippstufe (1, 2, 3) des aktuellen Protokolls.
* Wird in einem Protokoll 5 Minuten lang nichts gelöst, erscheint Tippstufe 1 gratis (einmal pro Protokoll). Der Help-Desk-Knopf blinkt dann und zeigt das Abzeichen «1 neu», auch nach dem Neuladen, bis das Team den Help-Desk öffnet.
* Punkte, Joker, Teamname und Countdown sind immer in der Kopfzeile sichtbar.

### Uhrzeit des Absturzes

Die Story nennt die Uhrzeit, zu der die Spielleitung «▶ Spiel starten» gedrückt hat: «Soeben, um 10:42 Uhr, ist das Schulnetz zusammengebrochen». So steht es in der Szene «Alarm» auf dem Beamer, in der Botschaft von NULLBYTE und in Protokoll 1 auf den Geräten der Teams (die Uhrzeit kommt mit dem Startsignal). Vor dem Start zeigt der Beamer die aktuelle Uhrzeit. In den Texten in `js/app.js` steht dafür der Platzhalter `{UM_ZEIT}`; beim Vorlesen wird die Uhrzeit weggelassen, damit die fertigen Sprachaufnahmen passen. Auf den gedruckten Teamsets steht «Soeben» ohne Uhrzeit, da sie vor dem Spiel gedruckt werden.

### NULLBYTE und das Vorlesen

* **Botschaft von NULLBYTE:** Beim Spielstart (oder mit dem Knopf «Botschaft von NULLBYTE») erscheint auf dem Beamer die Maske von NULLBYTE (`img/maske.svg`, eigene Zeichnung) und die Botschaft tippt sich Zeile für Zeile. Dabei nennt NULLBYTE auch sein Motiv: Die Gruppe will beweisen, dass an der Schule niemand auf Datensicherheit achtet (schwache Passwörter, offene Computer, unvorsichtige Klicks). Das ist der Aufhänger für das Lernziel Datensicherheit, das in der Auswertung aufgegriffen wird. Der Text steht in `js/app.js` unter `TEXTE.nullbyte`.
* **Vorlesen (Text-to-Speech):** Alle festen Texte (Botschaft von NULLBYTE, Story-Szenen, Story-Texte und Tipps aller Protokolle und Stufen) liegen als fertige Sprachaufnahmen in `audio/tts/`. Sie wurden mit der neuronalen Stimme **«Thorsten»** (Thorsten-Voice, Lizenz CC0) und der freien Sprachsynthese Piper erzeugt. NULLBYTE spricht mit der Variante «wütend», tiefer gestimmt und mit Roboter-Effekt. Vorteile: natürliche Aussprache, auf jedem Gerät gleich, ohne Internet, ohne Kosten und ohne Datenschutzfragen. Im Terminal haben die Story-Texte und der Help-Desk einen Knopf 🔊, auf dem Beamer wird automatisch vorgelesen.
* **Ersatz:** Fehlt für einen Text eine Aufnahme (zum Beispiel nach einer Textänderung), liest die Sprachausgabe des Browsers vor. Dabei werden neuronale Stimmen bevorzugt (in Edge «Microsoft … Online (Natural)», auf dem iPad «Premium» oder «Erweitert», sofern installiert), zuerst Deutsch (Schweiz), dann Deutsch (Deutschland).
* Auf dem iPad gibt es Ton nur nach einer Berührung und nur, wenn der Stummschalter aus ist.

#### Sprachaufnahmen neu erzeugen (nach Textänderungen)

1. Python 3 und ffmpeg installieren, dann `pip install piper-tts numpy`.
2. Die beiden Stimmen herunterladen und in `werkzeuge/stimmen/` entpacken:
   * https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-de_DE-thorsten-high.tar.bz2
   * https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-de_DE-thorsten_emotional-medium.tar.bz2
3. Im Projektordner `python3 werkzeuge/tts_erzeugen.py` ausführen. Das Skript liest die Texte direkt aus `js/app.js`, erzeugt nur fehlende Aufnahmen, löscht veraltete und schreibt `audio/tts/verzeichnis.json`.
4. Aussprache anpassen: In `werkzeuge/tts_erzeugen.py` steht die Liste `AUSSPRACHE` (zum Beispiel «NULLBYTE» wird als «Nullbeit» gesprochen). Mit `--alle` werden alle Aufnahmen neu erzeugt.

Warum keine Online-Dienste wie ElevenLabs, OpenAI oder Google? Diese brauchen einen geheimen API-Schlüssel. Auf GitHub Pages wäre er für alle sichtbar und könnte missbraucht werden. Ausserdem würden Texte an fremde Server geschickt. Wer trotzdem eine andere Stimme will, kann die MP3-Dateien in `audio/tts/` mit beliebigen Werkzeugen ersetzen, solange die Dateinamen gleich bleiben.

### Bei 00:00

Das Terminal zeigt «SYSTEM GELÖSCHT», alle Eingaben sind gesperrt, der Punktestand bleibt sichtbar.

### Geräte für eine neue Runde

Browserdaten müssen nie gelöscht werden.

* **Spiel beendet** (Override, «SYSTEM GELÖSCHT» oder Zeit abgelaufen): Im Terminal «Neues Spiel» tippen. Auf der Startseite erscheint direkt die Anmeldung.
* **Noch angemeldet oder Spiel läuft:** Die Startseite zeigt «Weiter zum Terminal» und darunter die Anmeldung. Wer sich mit einem neuen Beitrittscode anmeldet, ersetzt nach einer Rückfrage den alten Spielstand. Mit dem gleichen Code geht es im laufenden Spiel weiter.
* **Wartet auf das Startsignal mit einem alten Code:** Im Warteschirm «Anderer Beitrittscode? Neu anmelden».
* Eine Anmeldung, die seit mehr als 6 Stunden auf das Startsignal wartet, gilt als beendet.

### Gerät mit PIN zurücksetzen

Auf dem Tablet unten rechts auf «Spielleitung» tippen und die PIN eingeben (Standard **4711**). Danach wählt ihr «Spiel zurücksetzen» (mit Bestätigung) oder «Zur Spielleitungsansicht», um vom Tablet aus die Spielleitung zu öffnen. Der Spielstand liegt nur im Browser des jeweiligen Geräts (localStorage).

## Technikcheck

Vor dem Spiel lohnt sich ein kurzer Technikcheck. Er zeigt für jede Prüfung einen grünen Haken oder ein rotes Kreuz mit Lösungshinweis:

* lokaler Speicher schreib- und lesbar (sonst geht der Spielstand beim Neuladen verloren)
* Ton abspielbar (kurzer Testton über die Web Audio API)
* Sprachaufnahmen erreichbar (`audio/tts/verzeichnis.json`)
* Blockly ladbar (`lib/blockly/`)
* Startsignal über ntfy.sh erreichbar (Zeitlimit 8 Sekunden; bei Fehler die Geräte manuell mit der PIN starten)
* Offline-Cache bereit (Service Worker aktiv, nur über https)

**Spielleitung:** Reiter «1 Vorbereiten», Abschnitt «D Technikcheck», Knopf «Jetzt prüfen». Dabei wird eine Testnachricht an einen zufälligen ntfy-Kanal gesendet.
**Geräte der Teams:** auf der Startseite unten der Link «Gerät prüfen». Hier wird ntfy.sh nur abgefragt, nicht beschrieben.

Jede Prüfung hat ein Zeitlimit und liefert immer ein Ergebnis, auch ohne Netz. Code: `js/technikcheck.js`.

## Unterrichtsinfo (Fenster in der Spielleitung)

Beim Öffnen von `spielleitung.html` erscheint zuerst das Fenster **«Einsatz im Unterricht»** mit fünf aufklappbaren Abschnitten: Auf einen Blick, Lehrplanbezüge (Lehrplan 21 Kanton Luzern, Tabelle pro Protokoll und für Story und Override, Lernziel Datensicherheit), Einsatz im Unterricht (Ablauf und Reflexionsfragen), Differenzierung und Beurteilung, Voraussetzungen und Technik. Erst nach «Weiter zur Spielleitung», dem Kreuz oder der Escape-Taste ist die Steuerung bedienbar.

* Das Fenster ist nur für die Lehrperson: vor dem Anschliessen oder Teilen des Beamers schliessen.
* Läuft bereits ein Spiel (Aufgaben freigegeben oder Countdown aktiv, gespeichert unter `systemabsturz-spielleitung`), erscheint es beim Neuladen nicht automatisch.
* Der Knopf **«ⓘ Unterrichtsinfo»** in der Kopfleiste öffnet es jederzeit wieder, auch während des Spiels (nichts wird pausiert).
* «Drucken oder als PDF sichern» druckt nur den Fensterinhalt auf A4, alle Abschnitte aufgeklappt.
* **Texte ändern:** in `js/unterrichtsinfo.js` in der Datenstruktur `UNTERRICHTSINFO` oben in der Datei. Die Lehrplanangaben stammen aus dem Lehrplan 21 Kanton Luzern, Modullehrplan Medien und Informatik (Stand 29.2.2016), und wurden im November 2026 damit abgeglichen.

## Anpassen

Alle Einstellungen stehen gut kommentiert ganz oben in den Dateien:

* `js/app.js`: PIN, Spieldauer, Joker-Kosten (Standard 20 Punkte), Spieldauer `SPIELDAUER_MINUTEN` (Standard 40 Minuten), Botschaft von NULLBYTE, Stimmen fürs Vorlesen, Punkte, Anzahl Joker, Gratis-Tipp-Zeit, Hashes der Codes, Story-Texte und Tipps.
* `js/maze.js`: die drei Stufen mit Labyrinth, Zahlen auf den Feldern, Startrichtung, Blocklimit, Energie, erlaubten Blöcken und Musterlösung, dazu die Standardstufe (`STANDARD_STUFE`, voreingestellt «mittel»). Wer ein Labyrinth ändert, muss Energie und Blocklimit neu bestimmen (Musterlösung einmal durchlaufen lassen).
* `js/blocks.js`: Blockfarben, Tempo, Blockly-Version.

**Codes ändern:** Code-Eingaben werden mit SHA-256-Hashes (mit Salz) verglichen. PIN, Rätseldaten und Prüflogik liegen jedoch im Browser; dreistellige Codes lassen sich durchprobieren und Spielstände lokal verändern. Die Verschleierung der Lösungen dient dem Spielablauf, nicht als Sicherheitsgrenze. Eigene Codes liegen auf dem Gerät der Spielleitung im lokalen Speicher. Neue Hashes erzeugt ihr auf `spielleitung.html` im Reiter «Lösungen und Extras», Abschnitt «Konfiguration erzeugen (Codes ändern)»: Codes eintragen, PIN eingeben und die Ausgabe in `js/app.js` einsetzen. Die Lösungsliste für die Spielleitung wird dabei verschlüsselt mitgeneriert.

## Technik

* Läuft in aktuellen Versionen von Safari (iPad, Mac), Chrome, Edge und Firefox, also auf Tablets und Laptops. Optimiert für Tablets im Querformat, alle Touch-Ziele mindestens 48 px, Bedienung auch mit Maus und Tastatur.
* Blockly wird zuerst lokal aus `lib/blockly/` geladen, bei Bedarf als Ersatz vom CDN unpkg.com. Renderer «zelos», damit die Blöcke wie in Scratch aussehen.
* Protokoll 2 läuft über einen eigenen Interpreter über den Blockbaum, ohne `eval`.
* Nach dem ersten Laden funktioniert alles offline (Service Worker). Nach Änderungen am Spiel in `sw.js` die Zahl in `CACHE_NAME` erhöhen.
* Leistung auf den Tablets: Dateien kommen sofort aus dem Speicher und werden im Hintergrund aktualisiert, Seiten werden höchstens 2.5 Sekunden im Netz gesucht. Blockly wird schon während Protokoll 1 im Leerlauf vorgeladen. Animationen nutzen nur `transform` und `opacity`, der Countdown schreibt nur bei Änderungen ins Dokument.
* Töne: Fehlen eigene MP3-Dateien in `sounds/`, erzeugt die Web Audio API die Töne synthetisch.
* Zum lokalen Testen einen kleinen Webserver verwenden, zum Beispiel `python3 -m http.server` im Projektordner, dann `http://localhost:8000` öffnen.

## Automatische Prüfungen

Mit Node.js ab Version 20, ohne zusätzliche Pakete:

```sh
node --test tests/*.test.js
node werkzeuge/netzwerke_pruefen.js
```

Die Tests prüfen Spiellogik, Interpreter, Punkte, Zeitablauf, Startsignale, Cache-Verhalten, die verschlüsselte Lösungsliste, die Lehrplanstufen der Unterrichtsinfo und den Technikcheck mit Browser-Attrappen. Sie ersetzen nicht den Gerätetest und die Druckkontrolle aus `TESTPLAN.md`.

## Lizenz

«Systemabsturz» von Christof Heiss, Jan Schmid, PH Luzern 2026, steht unter der Lizenz [Creative Commons Namensnennung, Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.de).

Enthaltene Fremdsoftware und Medien: [Blockly](https://github.com/RaspberryPiFoundation/blockly) (Apache License 2.0, siehe `lib/blockly/LICENSE`). Sprachaufnahmen erzeugt mit [Piper](https://github.com/rhasspy/piper) (MIT) und der Stimme [Thorsten-Voice](https://github.com/thorstenMueller/Thorsten-Voice) von Thorsten Müller (CC0).

Hintergrundbild der Spielanweisung (`img/hintergrund-anweisung.webp`): KI-generiert mit Google Gemini, ohne menschliche Bearbeitung. Als KI-Ausgabe nach unserem Verständnis nicht urheberrechtlich geschützt; wird mit dem Spiel unter CC BY-SA 4.0 weitergegeben. Die Maske von NULLBYTE (`img/maske.svg`) ist eine eigene Zeichnung.

