# Testplan «Systemabsturz»

Technische Kontrolle vor jedem Einsatz auf einem Tablet (Safari auf iPad, Chrome oder Edge auf einem Laptop). Dauer etwa 15 Minuten. Vor dem ersten Einsatz das Spiel zusätzlich einmal ganz selbst lösen, wie im Leitfaden auf Seite 3 «Zuerst selbst ausprobieren» beschrieben.

## Technikcheck

1. Spielleitung, Reiter «1 Vorbereiten», «D Technikcheck», «Jetzt prüfen». Erwartung: sechs Zeilen mit Haken oder Kreuz (Speicher, Ton, Sprachaufnahmen, Blockly, Startsignal, Offline-Cache), ein kurzer Testton ist hörbar. Nach spätestens etwa 10 Sekunden sind alle Ergebnisse da.
2. Auf GitHub Pages (https) und nach einmaligem Neuladen: Offline-Cache «aktiv». Lokal über http: rotes Kreuz mit Hinweis «nur über https möglich».
3. WLAN aus, nochmals prüfen. Erwartung: Startsignal mit rotem Kreuz und Hinweis auf den manuellen Start mit PIN, die übrigen Prüfungen laufen trotzdem durch.
4. Auf dem Gerät eines Teams die Startseite öffnen, unten «Gerät prüfen». Erwartung: dieselben sechs Prüfungen, ohne Testnachricht an ntfy.sh (nur Abfrage). «Nochmals prüfen» wiederholt sie.
5. Ton stummgeschaltet: Die Prüfung meldet den Testton als abgespielt, er ist aber nicht hörbar. Deshalb immer auch hinhören.

## Leitfaden Spielleitung

1. Kachel «Leitfaden Spielleitung» öffnen. Erwartung: 11 Seiten im Dossier-Layout, Stufe der Spielleitung vorgewählt, Seite 2 «Was die Klasse mitbringen sollte», Seite 3 «Zuerst selbst ausprobieren» mit Druckliste, auf Seite 6 der Hinweis «Geschützt» statt der Lösungen, nirgends die PIN.
2. Falsche PIN eingeben, «Lösungen einfügen». Erwartung: «Falsche PIN.».
3. PIN 4711. Erwartung: Seite 6 zeigt die Codes (Protokoll 1 und Override), Schlüssel, Klartext und Fallen der gewählten Stufe. Bei eigenem Code der Spielleitung steht dieser Code.
4. Stufe umstellen: Lösungen, Tipps und Abzeichen passen sich an. Drucken: 11 A4-Seiten, nichts abgeschnitten.
5. «Als HTML herunterladen»: Datei öffnet ohne Internet, mit Lösungen nur, wenn sie vorher eingefügt waren.

## Uhrzeit und Geräte

1. Spielleitung frisch öffnen. Erwartung: Stufe «Mittel» ist vorgewählt, Szene «Alarm» zeigt «Soeben, um HH:MM Uhr, ist das Schulnetz zusammengebrochen» mit der aktuellen Uhrzeit.
2. «▶ Spiel starten» drücken und die Uhrzeit notieren. Erwartung: Die Botschaft von NULLBYTE nennt dieselbe Uhrzeit («Soeben, um HH:MM Uhr, haben wir euch eine Nachricht geschickt»). Vorgelesen wird ohne Uhrzeit.
3. Nach der Freigabe auf dem Gerät eines Teams Protokoll 1 öffnen. Erwartung: «EINGEHENDE NACHRICHT, HH:MM UHR» und «Diese Nachricht erschien soeben, um HH:MM Uhr, …» mit der Startzeit.
4. Ein Team spielt auf einem Laptop mit Maus. Erwartung: Alles lässt sich mit Klicks bedienen, die Blöcke in Protokoll 2 lassen sich ziehen.

## Unterrichtsinfo

1. `spielleitung.html` mit leerem Spielstand öffnen. Erwartung: Fenster «Einsatz im Unterricht» mit Hinweis «Nur für die Lehrperson», Abschnitt A offen, B bis E zu. Steuerung dahinter nicht bedienbar, Hintergrund scrollt nicht, kein Ton, kein Vollbild.
2. Tab mehrmals drücken. Erwartung: Der Fokus bleibt im Fenster.
3. Schliessen nacheinander mit «Weiter zur Spielleitung», dem Kreuz und der Escape-Taste (Seite dazwischen neu laden). Erwartung: Alle drei schliessen gleich, danach ist die Steuerung normal bedienbar.
4. Knopf «ⓘ Unterrichtsinfo» in der Kopfleiste. Erwartung: Fenster öffnet, nach dem Schliessen liegt der Fokus wieder auf dem Knopf.
5. Abschnitt B auf dem iPad im Querformat öffnen. Erwartung: Tabelle lesbar, Text bricht sauber um, das Fenster scrollt.
6. «Drucken oder als PDF sichern». Erwartung: Nur der Fensterinhalt mit allen fünf Abschnitten, A4, hell.
7. Spiel freigeben, dann die Seite neu laden. Erwartung: kein Fenster, Countdown läuft weiter. «Unterrichtsinfo» öffnet es trotzdem, der Countdown läuft dabei weiter.
8. Offline: Seite einmal online laden, WLAN aus, neu laden. Erwartung: Fenster erscheint mit allen Texten.

## Vorbereitung und Spielstart

1. Auf `spielleitung.html` im Reiter «1 Vorbereiten» unter «Material drucken» die Kachel «Gesamtes Dossier» öffnen. Erwartung: Die Stufe der Spielleitung ist vorgewählt, oben lässt sie sich umstellen. Drucken. Erwartung: 7 A4-Seiten, die Chiffrierscheiben in voller Grösse (gross 172 mm, klein 142 mm), Seite 7 (Netzwerkplan) quer und farbig. «Als HTML herunterladen», die Datei ohne Internet öffnen: gleiche 7 Seiten.
2. «▶ Spiel starten». Erwartung: Vollbild, Botschaft von NULLBYTE mit Maske und Stimme.
3. Nach der Botschaft (oder Taste → bzw. Leertaste): Spielanweisung mit grossem Beitrittscode darüber, Absätze werden nacheinander vorgelesen und grün hervorgehoben. Es sind keine Knöpfe sichtbar. Taste R liest nochmals vor, → oder Enter gibt die Aufgaben sofort frei.
4. Während der Anweisung auf dem Testtablet `index.html` öffnen, Teamname und Beitrittscode eingeben, «Spiel starten», «Wir sind bereit». Die gesprochene Anweisung nennt beide Schritte. Erwartung: «Warten auf die Spielleitung», Aufgaben nicht sichtbar.
5. Ende der Anweisung. Erwartung Beamer: Countdown läuft, Story «Euer Auftrag», Beitrittscode klein oben. Erwartung Tablet nach wenigen Sekunden: «AUFGABEN EMPFANGEN», dann Protokoll 1 mit demselben Countdown, 100 Punkte, drei Joker.
6. Ein zweites Tablet erst jetzt anmelden. Erwartung: Es startet sofort mit derselben Restzeit.
7. Notfall ohne Internet: WLAN auf einem Tablet ausschalten, anmelden. Erwartung: rote Meldung «Keine Verbindung». «Spielleitung: manuell starten (PIN)» startet das Tablet.
8. Lautstärke prüfen: Beim Tippen auf das Ziffernfeld ist ein Klick zu hören.

## Spiel einstellen

Die Steuerung zeigt oben immer Phase, Beitrittscode, Stufe und Restzeit. Der passende Reiter öffnet sich automatisch: vor dem Start «1 Vorbereiten», nach der Freigabe «2 Spiel durchführen», nach «System gerettet» oder Zeitablauf «3 Nach dem Spiel».

1. Auf der Spielleitung Stufe «Leicht» wählen, Code 418 eingeben, «Übernehmen (PIN)». Erwartung: «Verschiebung 4 (A wird zu E)», Vorschau zeigt den neuen Geheimtext, Unterschrift RYPPFCXI. Stufe auf «Mittel» stellen: Verschiebung 6, Unterschrift TARRHEZK. Auf «Schwer»: Verschiebung 8, Unterschrift VCTTJGBM. Danach wieder «Leicht».
2. Tablet anmelden und Spiel freigeben. Erwartung: Protokoll 1 zeigt denselben Geheimtext, 729 ergibt «ZUGRIFF VERWEIGERT», 418 knackt Protokoll 1.
3. `druck/protokoll1.html` öffnen. Erwartung: derselbe Geheimtext.
4. Protokoll 3 auf Stufe Leicht: 100 ergibt die Warnung «infizierter Server», 136 (sauberer Umweg) ergibt «Euer Weg ist sauber, aber es gibt einen Weg mit weniger Verbindungen.», 111 ergibt «OVERRIDE ABGELEHNT», 109 den Buzzer. Tipp 3: «über F und G, dann nach oben über C, D und E».
5. «Standard» stellt Code 729 wieder her (Verschiebung weiterhin nach Stufe).
6. Ohne Spielleitung: `index.html?stufe=mittel` öffnen und manuell starten. Erwartung: Geheimtext endet auf TARRHEZK, 729 knackt Protokoll 1, Tipp 3 nennt «innen G».

## Netzwerkpläne (Protokoll 3) prüfen

Automatisch: `node werkzeuge/netzwerke_pruefen.js` (meldet einen Fehler, wenn der kürzeste saubere Weg nicht eindeutig ist).

* Leicht: A, F, G, C, D, E, Z = 12 + 13 + 12 + 23 + 10 + 15 + 24 = **109**. Fallen zum Beispiel 100, 115, 117. Saubere Umwege 136, 138, 163, 165, 190.
* Mittel: A, B, G, H, L, P, Q, Z = 12 + 14 + 9 + 17 + 14 + 14 + 5 + 24 = **109**. Fallen zum Beispiel 096, 102, 103. Saubere Umwege 131, 165.
* Schwer: A, Q, R, S, M, H, I, J, K, Z = 12 + 4 + 6 + 7 + 9 + 7 + 16 + 16 + 8 + 24 = **109**. Fallen zum Beispiel 066, 074, 104. Saubere Umwege 150, 151, 154, 171.

## Protokoll 1

| Schritt | Erwartung |
|---|---|
| 123 eingeben, Bestätigen | Fehlerton, «ZUGRIFF VERWEIGERT», Ziffernfeld 2 Sekunden gesperrt |
| 729 eingeben, Bestätigen | Erfolgston, «PROTOKOLL 1 GEKNACKT. Code 729 akzeptiert, Protokoll 2 ist freigeschaltet.», 120 Punkte, Tab 2 freigeschaltet |
| Bonusfrage «Ihr könnt die innere Scheibe in 26 verschiedene Stellungen drehen …»: 25 | «Richtig! Plus 10 Punkte.», 130 Punkte, kein zweiter Versuch möglich |
| Bei einer falschen Antwort (zum Beispiel 26) | «Leider falsch. Tipp zum Nachdenken: Bei welcher Stellung steht das innere A genau unter dem äusseren A …», keine Punkte |
| Druckblatt Protokoll 1, Bauanleitung | Letzter Schritt «So entschlüsselt ihr: Sucht jeden Buchstaben der Nachricht innen auf der roten Scheibe …» |

## Protokoll 2 (wichtigster Test)

### Test A: Musterlösung von Hand bauen

Auf Stufe Schwer (Spielleitung «Schwer» wählen oder `index.html?stufe=schwer`). Standard ist Mittel.

Das Programm mit dem Finger aus der Toolbox ziehen (Touch-Drag testen!) und unter «wenn Programm startet» anhängen:

```
wiederhole bis Ziel erreicht
  falls (rechts frei? und nicht rechts infiziert?) dann
    drehe dich nach rechts
    gehe 1 Feld vor
  sonst
    falls (vorne frei? und nicht vorne infiziert?) dann
      gehe 1 Feld vor
    sonst
      drehe dich nach links
```

Vor dem Start: Die Story erklärt «Die Viren-Signaturen sind die gelben Zahlen im Labyrinth» und nennt den Auftrag («Euer Auftrag: ANTI-V kommt ins Ziel und sammelt dabei genau die drei Signaturen auf dem richtigen Weg ein»), Tipp 1 erklärt den Begriff ebenfalls, unter dem Labyrinth steht «Rechts und links aus Sicht von ANTI-V (oranger Pfeil = Blickrichtung). Jedes Feld kostet 1 Energie.» Der orange Pfeil am Roboter ist gut erkennbar.

«Programm starten» drücken. Erwartung:

* ANTI-V läuft den Weg (1,1) bis (8,1), dann (8,2), (7,2), (7,3) bis (7,6), (8,6), (8,7), (8,8).
* Der jeweils ausgeführte Block leuchtet gelb.
* Die Leiste zeigt nacheinander **Signaturen: 3 8 5**, genau diese drei Zahlen in dieser Reihenfolge.
* Erfolgston und «VIRUS GEFUNDEN. Signaturen 3, 8, 5 isoliert, Protokoll 3 ist freigeschaltet.».
* Zusatz: «Euer Programm: 15 Blöcke (Limit 15). Effizienzbonus: plus 10 Punkte.»
* Tab 3 wird freigeschaltet, 160 Punkte (mit Bonusfrage und Effizienzbonus, ohne Joker).
* Unter der Erfolgsmeldung erscheint die Bonusfrage «Wann hört der Block «wiederhole bis Ziel erreicht» auf, die Blöcke darin zu wiederholen?» mit den Antworten A bis D.
* Antwort B antippen: «Richtig! Plus 10 Punkte.», 170 Punkte. Die Knöpfe verschwinden, auch nach dem Neuladen gibt es keinen zweiten Versuch.
* In einem zweiten Durchgang eine falsche Antwort (A, C oder D) wählen: «Leider falsch. Richtig wäre B: Vor jedem Durchgang prüft die Schleife …», keine Punkte.

### Test B: Programm ohne «nicht»

Im Programm aus Test A die beiden «nicht»-Blöcke und die «und»-Blöcke entfernen, sodass nur noch «rechts frei?» und «vorne frei?» als Bedingungen stehen. «Zurück zum Start», dann «Programm starten». Erwartung:

* Die Leiste zeigt «3 8 _».
* ANTI-V biegt bei (7,5) nach rechts ab und betritt das rote Feld **(8,5)**.
* Absturz-Animation, Alarmton, Meldung «ANTI-V INFIZIERT. Prüft eure Bedingungen.»

### Weitere Kontrollen

| Test | Erwartung |
|---|---|
| Nur «drehe dich nach links» und «gehe 1 Feld vor» anhängen | ANTI-V stösst an die Mauer, «Mauer!» |
| «wiederhole bis Ziel erreicht» mit nur «drehe dich nach rechts» | Abbruch: «Endlosschleife? ANTI-V dreht sich im Kreis.» |
| Programm, das das Ziel über andere Zahlen erreicht (Stufe mittel, zum Beispiel über 1 und 2) | «Ziel erreicht, aber falsche Signaturen (…). ANTI-V hat einen anderen Weg genommen. Der richtige Weg führt über genau 3 Signaturen.» |
| Einen Block lose in den Arbeitsbereich legen | Hinweis unten im Arbeitsbereich «Graue Blöcke hängen nicht am Programm und werden nicht ausgeführt.», verschwindet nach dem Anhängen |
| Nur «gehe 1 Feld vor» ohne Schleife | «Ihr müsst mit der Schleife «wiederhole bis Ziel erreicht» arbeiten.» |
| 15 Blöcke anhängen (Stufe schwer) | Anzeige «Blöcke 15 / 15» gelb |
| Danach 2 Blöcke lose daneben legen | Anzeige «Blöcke 15 / 15 (+2 lose)», lose Blöcke grau, Programm startet normal |
| Einen losen Block zusätzlich anhängen | Anzeige «Blöcke 16 / 15» rot, beim Start «Euer Programm hat 16 Blöcke, erlaubt sind höchstens 15. Entfernt 1 Block.» |
| 3 lose Blöcke neben dem vollen Programm | Toolbox wird grau, keine weiteren Blöcke möglich |
| Kürzere Lösung mit 11 Blöcken: wiederhole { falls (rechts frei? und nicht rechts infiziert?) dann drehe rechts }, danach { falls vorne frei? dann gehe vor, sonst drehe links } | «Neuer Rekord! Plus 20 Punkte.» |

### Stufen leicht und mittel

1. Auf der Spielleitung die Stufe «Leicht» wählen und ein Tablet starten (oder `index.html?stufe=leicht`). Erwartung: Spirallabyrinth, Toolbox ohne Operatoren, «Blöcke 0 / 5», «Energie 38 / 38».
2. Programm: wiederhole bis Ziel erreicht { falls vorne frei? dann gehe 1 Feld vor, sonst drehe dich nach rechts }. Erwartung: 3, 8, 5, «Protokoll 3 ist freigeschaltet», Effizienzbonus 10.
3. Gleiches Programm mit «drehe dich nach links». Erwartung: «Energie leer!».
4. Stufe «Mittel»: Musterlösung ohne «und» und «nicht» (9 Blöcke) erreicht das Ziel mit 3, 8, 5.
5. «Schritt für Schritt» mehrmals drücken: Je ein Block wird ausgeführt und hervorgehoben.
6. Tempo-Regler verschieben: Die Animation wird schneller oder langsamer.
7. «Zurück zum Start»: ANTI-V steht wieder am Start, das Programm bleibt.
8. Seite neu laden: Das gebaute Programm ist noch da.

## Protokoll 3

| Schritt | Erwartung |
|---|---|
| 104 (Stufe schwer, Abkürzung über rote Server) | Alarmton, «ACHTUNG: Euer Weg führt über einen infizierten Server!» |
| 150 (Stufe schwer, sauberer Umweg) | «Euer Weg ist sauber, aber es gibt einen Weg mit weniger Verbindungen.» |
| 999 | «OVERRIDE ABGELEHNT. Zählt Wege und Kennzahlen nach.» |
| 109 | Fanfare, grosser roter Knopf «OVERRIDE AUSLÖSEN» |
| Knopf drücken | «SYSTEM WIEDERHERGESTELLT. Ihr habt die Schule gerettet!», Restzeit, Zeitbonus, Endpunktestand, Countdown steht still |

## Help-Desk

| Schritt | Erwartung |
|---|---|
| Help-Desk öffnen, Joker einlösen | Bestätigungsdialog, danach Tipp Stufe 1 sichtbar, minus 20 Punkte, ein Joker weniger in der Kopfzeile |
| 5 Minuten in einem Protokoll nichts lösen | Hinweis «Gratis-Tipp freigeschaltet», Help-Desk-Knopf blinkt mit Abzeichen «1 neu» (auch nach dem Neuladen), Stufe 1 ist mit «(gratis)» markiert, kein Joker verbraucht |
| Help-Desk öffnen und Seite neu laden | Abzeichen «1 neu» ist weg |
| Alle 3 Joker verbrauchen | «Keine Joker mehr. Wendet euch an die Spielleitung.» |

## Vorlesen und NULLBYTE

| Schritt | Erwartung |
|---|---|
| Im Terminal auf 🔊 neben dem Story-Text tippen | Der Text wird auf Deutsch vorgelesen, nochmals tippen stoppt |
| Help-Desk, «Tipps vorlesen» | Die freigeschalteten Tipps werden vorgelesen |
| Spielleitung: «Botschaft von NULLBYTE» | Maske erscheint, Botschaft mit Motiv tippt sich Zeile für Zeile und wird mit tiefer Stimme vorgelesen |
| Spielleitung: Story-Knopf wechseln | Story wird automatisch vorgelesen (abschaltbar) |

## Zeitablauf und Reset

1. Auf einem zweiten Tablet die Startseite mit einer Endzeit in 2 Minuten öffnen (zum Beispiel `index.html?ende=10:02`). Nach Ablauf: «SYSTEM GELÖSCHT», Eingaben gesperrt, Punkte bleiben sichtbar.
2. Unten rechts «Spielleitung», PIN 4711. Erwartung: Auswahl «Spiel zurücksetzen» oder «Zur Spielleitungsansicht». «Zur Spielleitungsansicht» öffnet spielleitung.html. «Spiel zurücksetzen», dann «Löschen». Erwartung: zurück auf der Startseite, Spielstand leer.
3. Im Fenster «SYSTEM GELÖSCHT» auf «Neues Spiel» tippen und bestätigen. Erwartung: Startseite mit leerer Anmeldung, ohne PIN.
4. Spiel mit Beitrittscode starten (Gerät wartet auf das Startsignal). Startseite öffnen. Erwartung: «Auf diesem Gerät läuft noch das Spiel von …», «Weiter zum Terminal» und darunter die Anmeldung. Mit dem gleichen Code anmelden: weiter im alten Spiel. Mit einem neuen Code anmelden: Rückfrage «Neues Spiel starten?», danach neuer Spielstand mit dem neuen Code.
5. Im Warteschirm «Anderer Beitrittscode? Neu anmelden» und bestätigen. Erwartung: Startseite mit leerer Anmeldung.
6. Offline-Test: Seite einmal online laden, dann WLAN ausschalten und neu laden. Das Terminal und die Blöcke funktionieren weiter.


## Regressionen nach dem Code-Audit

Vor dem Gerätetest `node --test tests/*.test.js` ausführen.

* Startsignal empfangen: Der Vorleseknopf von Protokoll 1 bleibt sichtbar und bedienbar.
* Kurz vor 00:00 eine Codeprüfung oder den letzten Blockly-Schritt auslösen: Nach Ablauf keine zusätzlichen Punkte und keine neu freigeschalteten Protokolle.
* Blockly unmittelbar nach Erreichen des Ziels zurücksetzen: Keine verspätete Auswertung des alten Durchlaufs.
* Joker-Dialog offen lassen, bis ein Gratis-Tipp erscheint: Bestätigen darf keinen anderen Tipp ungefragt kaufen.
* Schwierigkeit Schwer und eigenen Code für Protokoll 1 einstellen, Runde zurücksetzen: Auswahl, Vorschau, Druckmaterial und Startsignal behalten dieselben Einstellungen; Lösungen werden verborgen.
* Bei `?ende=HH:MM` den Beamer stoppen und neu laden: Die gestoppte Restzeit bleibt erhalten.
* PIN-Dialog per Enter bestätigen, per Escape abbrechen und mit Tab bedienen. Währenddessen dürfen Beamer-Tastenkürzel nicht reagieren.
* Vorlesen mehrfach starten und stoppen, sowohl mit Aufnahme als auch Browserstimme; Intro und Anweisung dürfen nicht hängen bleiben.
* Druckseite als erste Seite öffnen: Offline-Dateien müssen über den Service Worker im Projektwurzel geladen werden.
* Nach vollständigem ersten Online-Laden und Neuladen WLAN deaktivieren: Startseite, Terminal und Druckseiten öffnen; manuellen Start prüfen.
* Vor dem Einsatz iPad/Safari und Chrome/Edge im Querformat testen, insbesondere Touch-Blockly und Audiowiedergabe. Dossier/Leitfaden weiterhin visuell auf A4 prüfen.

## Regressionen nach der zweiten Prüfung

* Startseite mit einer Endzeit öffnen, die schon vorbei ist (zum Beispiel `index.html?ende=07:00` am Nachmittag). Erwartung: Hinweis «Die Endzeit in diesem Link ist ungültig oder schon vorbei», Anmeldung verlangt den Beitrittscode, kein sofortiges «SYSTEM GELÖSCHT».
* Spiel freigeben, dann auf der Spielleitung die Stufe ändern oder einen Code für Protokoll 1 übernehmen. Erwartung: Hinweis «Das Spiel läuft bereits …», die Auswahl springt zurück. Nach «Spiel zurücksetzen (PIN)» geht es wieder.
* Gratis-Tipp abwarten, ohne den Help-Desk zu öffnen, dann das Protokoll lösen und die Seite neu laden. Erwartung: Der Help-Desk blinkt nicht mehr.
* Tablet über den Link mit `?ende=` und Beitrittscode anmelden, Spiel über das Startsignal starten, Seite neu laden. Erwartung: Countdown gleich wie auf dem Beamer.
* Technikcheck nach dem ersten Online-Laden ohne WLAN: «Blockly» meldet «im Offline-Speicher».
* «Konfiguration erzeugen» mit Override-Code 110 oder Signaturen 1,2,3. Erwartung: Warnung «Codes passen nicht» mit den betroffenen Stufen, «Abbrechen» erzeugt nichts.
