# Änderungen

## 0.30.70

- Neuer Termin: Das Fenster springt nicht mehr, wenn der Hinweis „Überschneidung“ erscheint, und das ✕ bleibt im Titel.
- Nach dem Wählen einer Uhrzeit geht die Tastatur nicht mehr ungewollt auf (vor allem iPhone).

## 0.30.69

- Neuer Termin: Der Cursor steht gleich im Titel und die Tastatur ist offen.

## 0.30.68

- Rezepte: „← Alle Kategorien“ lässt sich leichter treffen – auch ein Tipp auf den Titel führt zurück zu den Kacheln.

## 0.30.67

- Rezepte: Zurück zu den Kacheln geht es jetzt über „← Alle Kategorien“ unter dem Titel statt über den großen Pfeil daneben.

## 0.30.66

- Rezepte: Die Suche ist jetzt direkt über die Lupe neben ⋮ erreichbar, auch in einer geöffneten Kategorie.
- Lange Überschriften werden auf schmalen Handys kleiner statt abgeschnitten.

## 0.30.65

- Rezepte: Der Reiter zeigt zuerst Kacheln der Kategorien mit Bild und Anzahl, ein Tipp öffnet die passenden Rezepte. „Alle Rezepte“ steht am Ende; über ⋮ → „Kategorien anzeigen“ gibt es weiterhin die einfache Liste.
- Neues Rezept in einer geöffneten Kategorie: Sie ist schon ausgewählt.
- Direkt aus „Teilen“ gespeicherte Rezepte öffnen sich gleich.

## 0.30.64

- Rezepte: „Bild suchen“ findet ein Foto vom Essen bei Pixabay – sechs Vorschläge, eins antippen. Den Suchbegriff liefert die KI beim Auslesen, sonst gilt der Titel. Dafür in der Konfiguration `pixabay_api_key` eintragen und die App neu starten – siehe Dokumentation.

## 0.30.63

- Ist der Server ausgefallen, startet die App mit dem zuletzt gespeicherten Stand statt mit einer Fehlerseite. Änderungen an Listen werden übertragen, sobald er wieder läuft.

## 0.30.62

- Nach 10 Minuten Pause (bisher 30) beginnt die App wieder mit der Startseite, auch wenn noch ein Rezept oder ein unveränderter Termin offen war. Kochmodus und angefangene Eingaben bleiben offen.
- Die installierte Android-App bleibt im Hochformat. Auf dem iPhone lässt sich der Bildschirm weiter drehen.
- Zoomen mit zwei Fingern zieht ein offenes Fenster oder die Eingabe der Einkaufsliste nicht mehr nach unten.
- Am PC: Wird das Browserfenster beim Tippen kleiner, gilt das nicht mehr als offene Tastatur.
- Am PC: Tab bleibt auch im Kochmodus und bei offenem Rezept-Menü im Fenster. Escape schließt ein Rezept auch, wenn gerade ein Link ausgewählt ist.
- Code der letzten Änderungen vereinfacht.

## 0.30.61

- Am PC: Im Kalender blättern ←/→ durch die Monate, Escape schließt das Menü. Tab bleibt im offenen Fenster, danach geht es an der alten Stelle weiter.
- Am PC: In der Einkaufsliste erreicht Tab die Menge und die Vorschläge, ohne dass das Feld zugeht; Escape schließt es. Ortsvorschläge lassen sich mit ↑/↓ und Enter wählen, das Uhrzeit-Rad zählt jeden Tastendruck.
- Zoomen mit zwei Fingern blättert nicht mehr im Monat, seitliches Wischen zieht kein Fenster mehr nach unten.
- Farben werden mit ihrem Namen vorgelesen.
- Benutzernamen mit Umlaut: groß/klein ist beim Anmelden egal.
- Notfall-Passwort: Bleibt das Feld gefüllt, setzt ein Neustart ein inzwischen geändertes Passwort nicht mehr zurück.
- Login-Sperre zählt bei IPv6 den ganzen Anschluss. Ein eigenes Profilbild bleibt, wenn Home Assistant die Person erst später zuordnet. Die App beendet sich schneller.
- Datenschutzseite ergänzt (KI, Ortssuche, Mitteilungen, Schriften, Cloudflare).

## 0.30.60

- Einkaufsliste: Ein angefangener Eintrag behält beim Danebentippen seine Menge, eine Notiz wie „500 g“ bleibt beim Ändern der Menge stehen, und Fotos lassen sich anhängen, sobald der Eintrag übertragen ist
- Vorschläge: Entferntes bleibt weg, bis man es neu einträgt; „Vorschläge aufräumen“ zeigt alle Einträge
- Fehlermeldungen in Listen nennen den Eintrag, bleiben sichtbar und lassen sich schließen; der Offline-Hinweis nennt auch den Tag
- Nach „Keine Verbindung“ geht es von selbst weiter, sobald wieder Netz da ist
- Teilen: Hinweis, wenn es mehr als 5 Dateien sind; Links mit Klammern oder „Www.“ funktionieren
- Durchsichtige Bilder werden weiß statt schwarz hinterlegt
- Weitere kleine Fehler bei Profil, Mitteilungen und „Frag die KI“ behoben

## 0.30.59

- Rezepte einlesen: Sonderzeichen und Umlaute alter Seiten, Zeit, Portionen, Titel und Schritte werden zuverlässiger erkannt.
- Zweiter Link im selben Formular: Notiz und Kategorie des ersten Rezepts bleiben nicht mehr hängen. Während des Auslesens sind die Felder gesperrt.
- Mengen: „10 bis 12 Tomaten“, „2 x 400 g“ und seltene Brüche werden richtig umgerechnet.
- Kochmodus: keine unsinnigen Timer mehr („10 Minzblätter“), Tastatur bedient nur noch den Kochmodus.
- Rezepte mit Ä, Ö, Ü richtig einsortiert; beim Verschieben bleibt eine gleichnamige Kategorie erhalten.
- Teilen legt keine zweite Sammlung „Rezepte“ mehr an; die Suche zeigt Treffer auch in einer leeren Sammlung.
- Einkaufsliste: Zahncreme und Fischstäbchen in der richtigen Kategorie, neue Kategorien anderer Geräte erscheinen gleich.
- Schutz vor präparierten Webseiten, die die App lahmlegen konnten.

## 0.30.58
- Kalender: Bei Ladefehlern bleiben Termine und Stundenplan stehen; Fehler beim Speichern gehen nicht mehr unter; „+“ schlägt einen Tag im gezeigten Monat vor
- Termine: „Ganztägig“ an und aus behält die Erinnerung; ausgefallene Serientermine bleiben beim Umstellen ausgefallen; in anderer Zeitzone verschiebt Speichern nichts mehr
- Suche: findet „Café“ auch mit „cafe“ und geht ohne Netz in den gespeicherten Terminen
- Stundenplan: nach Ferien mit Datum statt nur Wochentag
- Mitteilungen: Erinnerungen werden bei Netzausfall nachgesendet und kommen nach einem Neustart nicht doppelt; neue Geburtstage aus Google werden gemeldet
- Import und Kopien: Umlaute und Zeitzonen in .ics-Dateien stimmen, nichts mehr doppelt nach Abbruch; gelöschte Kopien kommen nicht wieder, verlegte Spiele behalten ihre Notiz

## 0.30.57
- Listen: Einträge und Abhaken gehen bei Netzabbruch oder Serverstart nicht mehr verloren; „Rückgängig“ gleich nach dem Eintragen löscht oder verdoppelt nichts mehr
- Listen: Bei zwei gleichen Einträgen trifft Abhaken den richtigen; wer ausgetragen wird, sieht die Liste sofort nicht mehr
- Abmelden: Ohne Netz kommt ein Hinweis statt nur scheinbar abzumelden; noch nicht übertragene Änderungen werden vorher genannt
- Anmelden: Eine andere Person sieht nicht mehr kurz die Listen der vorigen; ein Serverfehler beim Start führt nicht mehr zur Anmeldeseite
- Mitteilungen: enden mit der Anmeldung des Geräts und gehen nach erneutem Anmelden derselben Person von selbst wieder an
- Rezepte: Eine von der KI vorgeschlagene Kategorie überschreibt keine anderen mehr

## 0.30.56
- Kalender übernehmen: Beendete Kurse laufen nicht endlos weiter, ausgefallene und einzeln geänderte Termine bleiben richtig, umgestellte Termine brechen die Übernahme nicht mehr ab
- Kalender übernehmen: Nach Änderung von Kalender oder Spitznamen ist eine neue Vorschau nötig; große .ics-Dateien brechen nicht mehr nach 20 Sekunden ab
- Termine per KI: Hinweis, wenn Text oder Terminliste zu lang ist; Geburtstage werden auf Nachfrage jährlich angelegt; angepasste Termine stehen richtig in der Liste
- Rezepte: Mehr Webseiten werden erkannt, der Titel kommt aus dem Rezept; der Kochmodus findet Zutaten wie „große Zwiebeln“, Ei und Öl
- Benachrichtigungen: Das erste Häkchen auf einem neuen Gerät schaltet auf den anderen Geräten nichts mehr ab
- Startseite: „–“ statt „0 Termine heute“, wenn der Kalender nicht geladen ist

## 0.30.55
- Anmeldung: Nach einer neuen PIN oder einem neuen Passwort ist die Sperre sofort aufgehoben; Fehlversuche von Fremden füllen den Speicher nicht mehr
- Kalender: „Bis“ wandert mit, wenn man bei ganztägigen Terminen „Von“ ändert; „morgen“ im Stundenplan stimmt auch beim Blättern
- Termine per KI: „70. Geburtstag Oma“ behält die Zahl, „Für wen?“ bleibt beim Anpassen erhalten, Schließen fragt nach
- Rezepte: Zubereitung von Webseiten wird richtig in Schritte geteilt, neu geteilte Rezepte öffnen sich direkt, „1 Std. 30 Min.“ ist ein Timer
- Rezepte: Doppelte Zutaten werden zusammengerechnet; was schon auf der Einkaufsliste steht, nennt die Meldung mit der nötigen Menge
- Listen: Beim Teilen stehen die Mengen dabei; die gewählte Kategorie bleibt beim Umbenennen erhalten
- „Frag die KI“: Nummerierte Antworten behalten ihre Nummern
- Mitteilungen öffnen auch nach langer Pause die richtige Seite; abgebrochene Antworten löschen keine gespeicherten Daten mehr

## 0.30.54
- Kalender: Mehrtägige Termine mit Uhrzeit stehen an jedem Tag und behalten beim Speichern ihr Ende
- Kalender: Umstellen auf „ganztägig“ und zurück klappt; verlegt man eine Serie auf einen anderen Wochentag, wandern die Wiederholungen mit
- Google-Störung oder kein Netz: Der letzte Stand der Termine bleibt sichtbar (auch am nächsten Tag), Erinnerungen laufen weiter
- Listen: Kategorien, die jemand anderes gerade angelegt hat, bleiben beim Speichern erhalten; ein geleerter Name löscht keine Kategorie mehr
- Listen: Das Bearbeiten-Fenster bleibt offen, während der Eintrag übertragen wird; offline Eingetragenes wird für alle Listen nachgesendet
- Teilen: Lange Texte werden für die Liste sichtbar gekürzt statt verworfen, die KI bekommt den ganzen Text
- Rezepte: „500 Gramm“ und „1.000 g“ kommen richtig auf die Einkaufsliste; Schließen mit ungespeicherten Änderungen fragt nach

## 0.30.53
- Kalender: Einzeln geänderte Termine einer aus Home Assistant übernommenen Serie werden bei der automatischen Übernahme nicht mehr gelöscht
- Kalender: Lässt sich die Wiederholung eines Termins nicht laden, bleibt sie beim Speichern unverändert
- Anleitung: Platzhalter statt fester Adressen

## 0.30.52
- „Frag die KI“: Beim Öffnen ist das Eingabefeld gleich aktiv und die Tastatur geht auf

## 0.30.51
- Listen: „Rückgängig“ nach dem Löschen bleibt stehen, auch wenn man gleich etwas anderes einträgt

## 0.30.50
- Listen: Gelöschte Einträge lassen sich 5 Sekunden lang mit „Rückgängig“ zurückholen – mit Notiz und Anhängen
- Listen: Der Hinweis „… steht schon drauf“ erscheint jetzt direkt über dem Eingabefeld; „Trotzdem hinzufügen“ lässt sich antippen und die Liste springt nicht mehr
- Listen: Kästchen zum Abhaken sind leichter zu treffen (größere Tippfläche, gleiches Aussehen)

## 0.30.49
- Wandtablet: Unter „Ich“ kann der Admin einen Lese-Schlüssel für die App „Wallpanel“ erzeugen, erneuern und sperren. Damit zeigt das Wandtablet Termine, Personen und Stundenplan – nur lesend und nur im Heimnetz

## 0.30.48
- Rezepte: Beim Einlesen aus einem Link wird die Kategorie automatisch gewählt – aus den Angaben der Webseite (z. B. „Dessert“), sonst wählt die KI; auch beim Speichern aus dem Teilen-Dialog
- Rezepte: Passt keine Kategorie, schlägt die KI im Formular eine neue vor (z. B. „🥘 Aufläufe“) – „Anlegen“ legt sie an und wählt sie

## 0.30.47
- Frag die KI: Aktuelle Antworten (Nachrichten, Wetter, Öffnungszeiten …) per Google-Suche, wenn in Home Assistant der Gesprächs-Agent „FamilyBoard KI“ (Google Gemini, Google-Suche an, ohne KI-Tools) eingerichtet ist – sonst wie bisher ohne Suche

## 0.30.46
- Home Assistant: FamilyBoard hat jetzt ein eigenes App-Icon in der App-Übersicht

## 0.30.45
- Rezepte: Keine Timer mehr in der Zubereitung – Zeitangaben sind wieder normaler Text (Timer gibt es weiter im Kochmodus)
- Rezepte: Zeitangaben mit Bruch erscheinen einheitlich im Uhrzeit-Format, z. B. „2 1/2 Min.“ → „02:30 Min.“, „1–1,5 Std.“ → „01:00–01:30 Std.“ (auch bei den Timern im Kochmodus)

## 0.30.44
- Rezepte: Ein geteiltes Rezept mit Bild ließ sich im Teilen-Dialog nicht speichern („Bild: JPEG bis 300 KB erwartet“) – das Bild wird jetzt auch dort verkleinert; ein unlesbares Bild verhindert das Speichern nicht mehr

## 0.30.43
- Rezepte: Beim Einlesen aus einem Link wird das Bild vom Essen übernommen (aus den Rezeptangaben bzw. dem Vorschaubild der Seite, sonst wählt die KI eins aus)
- Rezepte: Im Formular lässt sich das Bild entfernen, ein eigenes Foto hinzufügen oder austauschen (Kamera oder Galerie)
- Rezepte: Bilder werden verkleinert in der App gespeichert und erscheinen in der Rezeptliste
- Rezepte: Timer in der Zubereitung stehen auf gleicher Höhe wie der Text und zeigen „2:30 Min.“ statt „2 1/2 Min.“ (wie im Kochmodus)

## 0.30.42
- Rezepte: Link zur Webseite steht jetzt im ⋮-Menü („Webseite öffnen“) statt im Rezept
- Rezepte: feine Kreise statt Kästchen zum Auswählen der Zutaten; umgerechnete Mengen sind orange markiert
- Rezepte: Zeilen wie „Für die Soße:“ werden als Zwischenüberschrift angezeigt
- Rezepte: In der Zubereitung stehen Mengen fett, Zeitangaben lassen sich als Timer antippen (Ton und Mitteilung wie im Kochmodus)
- Rezepte: Reiter Zutaten/Zubereitung bleiben beim Scrollen stehen und sitzen näher; Linie so dünn wie unter dem Titel

## 0.30.41
- Rezepte: Das ⋮-Menü sitzt jetzt oben rechts im Rezept (statt des Stifts) und enthält zusätzlich „Rezept bearbeiten“; in der Rezeptliste entfallen die ⋮ je Rezept

## 0.30.40
- „Frag die KI“: kürzerer Einleitungstext in einer Zeile
- „Ich“ (nur Admin): unter „KI“ neuer Link „Modell ändern“ zur Gemini-Einstellung in Home Assistant
- Löschknopf ✕ steht jetzt mittig auf der ersten Textzeile (z. B. bei „Frag die KI“)
- Einkaufsliste: Beim Zurückkehren in die App blitzt der Hinweis „Offline“/„nicht erreichbar“ nicht mehr kurz auf

## 0.30.39
- „Frag die KI“ beantwortet jetzt nur noch allgemeine Fragen (Wissen, Kochideen, Hausaufgaben) – Termine, Listen und andere Familiendaten gehen nicht mehr an die KI

## 0.30.38
- „Ich“ (nur Admin): neuer Abschnitt „KI“ mit Links zu Ausgaben, Budgets und API-Schlüssel bei Google

## 0.30.37
- KI (Frag die KI, Rezept- und Termin-Import): Ist Google gerade überlastet, versucht die App es nach kurzer Pause selbst noch zweimal

## 0.30.36
- „Frag die KI“: Hinweis unter dem Einleitungstext entfernt

## 0.30.35
- „Frag die KI“: Fenster steht fest, der Chat scrollt – beim Schreiben bleiben die letzten Nachrichten sichtbar
- Fragen auch per Sprache (Mikrofon)
- Fragen wie „Was kaufe ich am häufigsten?“ – die KI kennt, wie oft etwas eingetragen wurde
- Kürzerer Einleitungstext, etwas mehr Abstand zwischen KI-Knopf und Profilbild

## 0.30.34
- Neu auf „Heute“: „Frag die KI“ (Funkeln-Symbol) – Fragen zu Terminen, Listen, Rezepten und Stundenplan an die KI in Home Assistant; sie antwortet nur und schaltet nichts

## 0.30.33
- Termin anlegen/bearbeiten: Hinweis, wenn eine Person zur gleichen Zeit schon einen Termin hat (Speichern bleibt möglich)

## 0.30.32
- Server abgesichert: Weiterleitungs-Angaben gelten nur noch vom Tunnel, das Protokoll enthält keine Anmelde-Codes oder Push-Adressen mehr
- Ortssuche: ungewöhnliche Anfragen führen nicht mehr zu einem Fehler

## 0.30.31
- Ist am Handy „Animationen reduzieren“ eingestellt, öffnen sich Fenster und Seiten ohne Bewegung
- Nach „Vorschläge aufräumen“ werden nur die Vorschläge neu geladen statt der ganzen Liste
- Teilen: Vorauswahl von Liste und Rezeptbuch zuverlässiger

## 0.30.30
- Kalender: springt nach Mitternacht auf den neuen Tag; eine entfernte Person im Filter blendet nicht mehr alle Termine aus
- Termin: Beginn verschieben behält die Dauer
- Fenster: Fokus kehrt nach „Weiter bearbeiten“ zurück; doppeltes Absenden legt nichts doppelt an
- Liste teilen: wird das Teilen verweigert, wird die Liste in die Zwischenablage kopiert
- Kleinere Korrekturen bei Fehlermeldungen, Uhrzeitwahl, Ort und Profilfoto

## 0.30.29
- Fenster mit Tastatur: rückt wieder sofort an seine Stelle statt zu gleiten (das Gleiten sprang manchmal nach)

## 0.30.28
- Fenster mit Tastatur: gleitet beim Öffnen und Schließen der Tastatur weich hoch und zurück statt zu springen

## 0.30.27
- Neues App-Symbol in den App-Farben: Familie ganz in Weiß auf Koralle

## 0.30.26
- Fenster mit Tastatur: rückt sofort an die richtige Stelle – Hintergrund verschiebt sich nicht mehr, Fenster springt nicht zurück
- Hohe Fenster (Termin mit „Weitere Angaben“, Rezept bearbeiten): sichtbarer Titel bleibt an seinem Platz statt an die Tastatur zu springen

## 0.30.25
- Listen/Sammlungen: Fenster „Wer sieht …?“ mit Abstand zwischen Titel und Personen
- Fenster mit Tastatur: bleibt stehen, solange das Feld sichtbar ist (kein Springen mehr); würde die Tastatur das Feld verdecken, rückt das Fenster nur so weit wie nötig hoch – erst wenn kein Platz ist, dockt das Feld wie bisher an
- Eintrag bearbeiten: Bestätigungstaste der Tastatur schließt nur die Tastatur, gespeichert wird mit „Speichern“
- ✕ im Textfeld bewegt sich beim Verschieben des Fensters mit

## 0.30.24
- Termin bearbeiten: ✕ im Uhrzeit-Fenster schließt nur dieses (vorher wurde der Termin gespeichert und geschlossen)
- Fenster nie übereinander: Öffnet sich ein Fenster über einem anderen (Uhrzeit, Rückfrage, Bildausschnitt), gleitet das untere weg und kommt beim Schließen zurück
- Uhrzeit-Drehrad: springt nicht mehr beim Einrasten, lässt sich nicht seitlich verschieben, kein blaues Markieren

## 0.30.23
- Termin: Beginn und Ende per eigenem Drehrad im App-Design statt der Android-Uhrzeitauswahl – endlos drehbar, Minuten in 5er-Schritten
- Fenster: Wischen in einem darüber geöffneten Fenster (z. B. Bildausschnitt) zieht das Fenster darunter nicht mehr mit

## 0.30.22
- Kalender: HA-Kalender lassen sich jetzt in den Familienkalender **kopieren** (Ich → Kalender → „kopieren – für …“), z. B. Handball. Einmal am Tag abgeglichen: neue Spiele angelegt, verlegte angepasst (Notiz bleibt), abgesagte künftige gelöscht – nichts doppelt; in der App gelöschte Spiele kommen nicht wieder
- Handball: Ort ohne Hallen-Nr. und „(neu)“, als „Halle, Straße, Ort“ – mit Link zu Google Maps
- Rezept teilen: bis zu 5 Bilder auf einmal (z. B. Screenshots eines langen Rezepts), die KI liest sie zusammen
- Teilen von Fotos: Absturz nach „Rezept oder Termin?“ behoben
- Rezept per KI: gesperrte Seiten (z. B. REWE) mit klarer Meldung und Tipp; Fehlerkarte nicht mehr abgeschnitten, „Erneut versuchen“ nur, wo es hilft

## 0.30.21
- Startseite: Terminkette beginnt wieder am ersten Punkt (kein Strich mehr nach oben zum Stundenplan)

## 0.30.20
- Rezept: Unterstreichung des aktiven Reiters (Zutaten/Zubereitung) wieder schwarz

## 0.30.19
- Ort kurz: auch Adressen in Österreich/Schweiz (ohne Land und PLZ), „Hauptstr.“ als Straße, „Sportplatz Nord“ als Name
- Serien-Symbol: bricht nicht allein um, nicht bei Geburtstagen, Vorlesen sagt „Serientermin“
- Suche zeigt den vollen Ort

## 0.30.18
- Serientermine: Wiederhol-Symbol direkt hinter dem Titel statt der Zeile „Serientermin“

## 0.30.17
- Terminliste: Ort kürzer – bei festen Plätzen (Schule, Praxis …) nur der Name, sonst „Straße Nr, Ort“; Google Maps bekommt weiter die volle Adresse

## 0.30.16
- Terminliste: Ort in eigener Zeile unter dem Titel (vorher ohne Abstand direkt hinter „Serientermin“)

## 0.30.15
- Termine: Der Ort in der Terminliste (Startseite, Kalender) ist jetzt ein Link zu Google Maps statt des Pin-Knopfs
- Ortsvorschläge: Orte in der Nähe kommen zuerst (kleinerer Umkreis, nach Entfernung sortiert)

## 0.30.14
- Termine mit Ort: Pin-Knopf auf der Startseite und in der Terminliste im Kalender öffnet den Ort in Google Maps; im Termin selbst „In Google Maps öffnen“ unter dem Ort

## 0.30.13
- Termin: Ortsvorschläge erscheinen über dem Feld, wenn es an der Tastatur hängt (vorher von der Tastatur verdeckt)

## 0.30.12
- Termin: Ortsvorschläge aus Google Maps (Adressen und Orte, in der Nähe zuerst). Dafür in der Konfiguration `google_maps_api_key` eintragen und die App neu starten – siehe Dokumentation.

## 0.30.11
- Nach mehr als 30 Minuten Pause beginnt die App wieder mit der Startseite (nicht, solange ein Fenster offen ist)
- Erinnerungen zu Terminen der Kinder gehen zusätzlich an alle Eltern, mit „für …“ im Text

## 0.30.10
- Einkaufsliste: kein kurz aufblitzender „Offline“-Hinweis mehr beim Start oder Aufwecken (erscheint erst, wenn die Verbindung länger als 3 Sekunden fehlt) – die Liste springt nicht mehr

## 0.30.9
- Startseite: Einkaufsliste springt beim Öffnen nicht mehr (Termine erscheinen sofort mit dem letzten Stand statt kurz „Lädt …“)

## 0.30.8
- Listen: keine Trennlinie mehr unter dem letzten Eintrag einer Gruppe

## 0.30.7
- Startseite: große Tageszahl fluchtet links mit den Zahlen darunter

## 0.30.6
- Trennlinien unter Fenstertiteln und Abschnitten überall einheitlich so stark wie die unter den Kategorien der Listen (z. B. Kalender, Suche, Einstellungen, Hinweise, Anmeldung); nur die Startseite bleibt kräftiger

## 0.30.5
- Fenster: kräftige Linie unter dem Titel, nur so breit wie der Inhalt (wie auf der Startseite); beim Eintrag mehr Abstand zum ersten Feld
- Eintrag, Termin, Rezept: Löschen als Mülleimer rechts neben „Speichern“ (gesperrt, solange gespeichert oder ausgelesen wird)
- Rezept: ohne Trennlinien bei Zeit/Portionen; Markierung unter Zutaten/Zubereitung in Grau

## 0.30.4
- Kalender (Monat): Band, das im Vormonat beginnt, zeigt seinen Titel nur einmal – nicht erneut am 1. des Monats

## 0.30.3
- Kalender (Monat): Ferien und mehrtägige ganztägige Termine als durchgehendes Band ohne Lücke, je Woche in fester Zeile; der Titel steht am Anfang und läuft über das ganze Band, am Monatsrand weicher Übergang
- Kalender (Monat): Ferienband bleibt an Feiertagen durchgehend in derselben Zeile; der Feiertag steht darunter

## 0.30.2
- Startseite: „auf der Einkaufsliste“ und „+ … weitere“ öffnen immer die Einkaufsliste, nicht die zuletzt gewählte Liste

## 0.30.1
- Startseite: Wischen zwischen den Listen wieder entfernt; dort steht wie zuvor nur die Einkaufsliste

## 0.30.0
- Startseite: bei mehreren Listen zwischen ihnen wischen (endlos, Punkte zeigen die Position); Tippen auf den Titel springt zur Einkaufsliste, beim Zurückkehren auf die Startseite ist wieder die Einkaufsliste zu sehen
- Listen (außer der Einkaufsliste): neue Einträge erscheinen wieder sofort, auch nach einem Wechsel von Reiter oder Liste (vorher teils erst nach dem Neuladen)

## 0.29.2
- Verständliche Fehlermeldungen, wenn eine Datei zu groß ist, eine Anfrage nicht lesbar ist oder zu viele KI-Importe auf einmal kommen (statt „Interner Fehler“ bzw. englischem Text)
- Intern aufgeräumt (keine sichtbaren Änderungen)

## 0.29.1
- Kalender-Import per Link (.ics/webcal): ruft nur noch öffentliche Adressen ab, nicht Home Assistant oder andere Geräte im Heimnetz
- Intern aufgeräumt (keine sichtbaren Änderungen)

## 0.29.0
- Rezepte haben einen eigenen Reiter in der Leiste (Heute · Listen · Kalender · Rezepte); unter „Listen“ stehen nur noch Listen
- Im Reiter „Rezepte“: Sammlung wählen, „Neue Sammlung“, umbenennen, freigeben und löschen über ⋮
- Listen und Sammlungen merken sich ihre Auswahl getrennt; Links zu Rezepten öffnen den Reiter „Rezepte“
- Teilen: „Neue Liste …“ ohne Pluszeichen; ist „Listen“ schon offen, springt die Ansicht auf die gewählte Liste

## 0.28.0
- Teilen auf eine Liste: Auswahlfeld statt langer Liste; die zuletzt gewählte Liste ist beim nächsten Teilen vorausgewählt (je Gerät)
- Stundenplan: keine doppelte Linie mehr unter dem Titel; Schulzeit direkt unter dem Namen

## 0.27.0
- Speichern einheitlich: großer Knopf unten in jedem Fenster („Rezept speichern“, „Termin speichern“, „Auf Liste setzen“ …) statt kleinem Haken oben; oben rechts schließt ✕
- Beim Teilen erscheint der Knopf erst, wenn es etwas zu speichern gibt
- Eintrag bearbeiten: „Abbrechen“ entfällt (✕ oben), „Eintrag löschen“ rechts

## 0.26.0
- Einkaufsliste lernt aus Rezepten: die KI macht aus den Zutaten einkaufbare Artikel (z. B. „2 Zehen Knoblauch, gehackt“ → „Knoblauch“) und nimmt sie in die Vorschläge auf – nach dem Speichern eines Rezepts, beim Start und wöchentlich; bisherige Rezepte beim ersten Mal
- Nur Neues: was schon im Verlauf oder im eingebauten Wörterbuch steht, kommt nicht doppelt; gelernte Artikel stehen hinter dem Eingetragenen und bleiben, auch wenn das Rezept gelöscht wird
- Unpassende Vorschläge über „Verlauf“ entfernen – sie werden nicht neu gelernt

## 0.25.0
- Rezepte: Kategorien (z. B. Hauptgerichte, Suppen, Backen & Kuchen) – je Rezept eine, freiwillig; Anzeige nach Kategorien über ⋮ → „Kategorien anzeigen“ (Standard aus), bearbeiten über ⋮ → „Kategorien bearbeiten“
- Rezepte: KI-Import ordnet gleich eine passende Kategorie zu
- Rezepte: Suche über ⋮ → „Rezepte suchen“ – findet Titel und Zutaten, auch in anderen Rezeptsammlungen; die Treffer erscheinen direkt in der Liste

## 0.24.0
- Kalender: Termine per KI aus geteilten Fotos, Screenshots, PDFs oder Texten (z. B. Mail, Elternbrief) auslesen – mehrere gefundene Termine zum Auswählen und gemeinsam anlegen, ein Termin im normalen Formular
- Teilen: Text lässt sich „Als Rezept“, „Als Termin“ oder „Auf Liste“ speichern; bei Fotos/PDFs fragt die App „Rezept oder Termin?“
- Die KI läuft weiterhin nur auf Knopfdruck („Mit KI auslesen“)
- Die Knöpfe Foto/PDF/Text im Rezeptformular entfallen – alles geht über das Teilen-Menü
- KI überlastet: verständlicher Hinweis mit „Erneut versuchen“

## 0.23.2
- Rezept-Link per KI auslesen: öffnet gleich das normale Rezeptformular (wie beim Foto- oder PDF-Import) zum Prüfen und Speichern
- KI-Import: bei Fehlern „Erneut versuchen“

## 0.23.1
- Einkaufsliste: Eintrag gleich nach dem Eintragen abgehakt kam manchmal zurück bzw. stand nach „Rückgängig“ doppelt auf der Liste – behoben

## 0.23.0
- Rezept-Link ohne Rezeptangaben: „Als Rezept“ ist beim Teilen trotzdem wählbar; „Mit KI auslesen“ liest das Rezept aus dem Seitentext (die KI läuft nur auf Knopfdruck). Auch im Rezeptformular nach „Auslesen“
- KI-Import: deutlich sichtbare Hinweise während des Auslesens, danach („Von der KI ausgelesen“) und bei Fehlern
- Rezept: Mengenangaben größer (½ besser lesbar)

## 0.22.0
- Rezepte: neues Rezept aus Foto, PDF oder eingefügtem Text – die KI in Home Assistant (z. B. Google Gemini, „AI Task“) liest es aus und füllt das Formular
- Fotos und PDFs lassen sich per „Teilen“ (z. B. aus WhatsApp oder der Galerie) direkt an FamilyBoard schicken
- Die App nutzt dafür kurz den Medien-Ordner von Home Assistant (Dateien werden danach gelöscht)

## 0.21.0
- Rezepte: Menü an jedem Rezept in der Liste – teilen (nur Link oder ganzes Rezept, gut lesbar z. B. in WhatsApp), in eine andere Sammlung verschieben, löschen
- Einkaufsliste: Zutaten aus einem Rezept tragen „für Rezept: …“ – antippen öffnet das Rezept
- Die älteste Rezeptsammlung lässt sich wie die Einkaufsliste nicht löschen

## 0.20.9
- Kochmodus: Zeiten mit Brüchen („2 1/2 Min.“, „1/2 Std.“) werden richtig erkannt und als „2:30 Min.“ angezeigt
- Kochmodus: Zutat wird auch verkürzt erkannt („Knoblauch“ → Knoblauchzehe)
- Rezept: „Zwiebel, (50 g)“ wird als „Zwiebel (50 g)“ angezeigt
- Zurück-Taste des Handys schließt nur das oberste Fenster (z. B. vom Bearbeiten zurück ins Rezept) statt die Ansicht zu verlassen

## 0.20.8
- Rezept-Import: Bemerkungen, Tipps und Varianten landen in den Notizen statt als Schritte; umgebrochene Schritte werden zusammengesetzt
- Rezept: Notizen stehen unter der Zubereitung

## 0.20.7
- Benachrichtigungen: Hat das Handy sie von sich aus abgeschaltet, erscheint ein Hinweis – ein Tipp schaltet sie mit den gespeicherten Einstellungen wieder ein
- Benachrichtigungen: Häkchen neu setzen schaltet die übrigen nicht mehr ab; bewusst ausgeschaltete Geräte melden sich nicht mehr ungefragt neu an

## 0.20.6
- Startseite und Rezept: senkrechter Trennstrich mit gleichem Abstand zu den Linien oben und unten

## 0.20.5
- Kochmodus: Rezeptname und „Schritt x von y“ in eigenen Zeilen

## 0.20.4
- Rezept: Portionen rechtsbündig, − und + ohne Kreise
- Kochmodus: Timer vibriert auch bei ausgeschaltetem Display (per Mitteilung, wenn Mitteilungen erlaubt sind)

## 0.20.3
- Home Assistant: Lebenszeichen alle 30 s – nach kurzem WLAN-Aussetzer verbindet die App neu, statt still stehen zu bleiben; ein Fehler bei einer HA-Meldung beendet die App nicht mehr
- Google: abgelehntes Token wird sofort erneuert; nach „Trennen“ kein altes Konto mehr; gelöschter Kalender wird klar gemeldet
- Termine und Erinnerungen an den Tagen der Zeitumstellung (früher Morgen) stimmen
- Profilbilder aus HA: ein fehlerhaftes Bild hält die anderen nicht auf; in der App gesetzte Bilder bleiben
- Datenbankfehler (z. B. Speicher voll) werden richtig protokolliert

## 0.20.2
Sicherheitsprüfung:
- Push-Abos nur noch für echte Push-Dienste (kein beliebiges Ziel im Heimnetz)
- Kinder entfernen Home-Assistant-Listen nur aus der App, nicht in HA
- Rezeptsammlungen löschen nur Eltern
- Ersteinrichtung kann nicht doppelt laufen

## 0.20.1
- Escape schließt nur das oberste Fenster (Rückfrage, Kochmodus) statt aller darunter
- Kalender: beim schnellen Blättern keine Termine aus dem falschen Monat
- Einkaufsliste: „Rückgängig“ nach dem Abhaken klappt auch bei offline eingetragenen Einträgen
- Kochmodus: kein Absturz bei doppelten Zutaten/Timern; Wecker piept auch nach mehreren Timern
- Teilen: spätes Rezept-Ergebnis schaltet nicht mehr ungefragt um; neue Liste braucht einen Namen
- Eintrag: Hinweis, wenn ohne Namen gespeichert werden soll
- Startseite: über Mitternacht offen – der gezeigte Tag bleibt derselbe

## 0.20.0
Prüfung des Codes – Fehler behoben:
- Rezept-Import: Schutz vor Abrufen im Heimnetz verschärft (IPv6-Schreibweisen, DNS-Rebinding), Größenlimit beim Lesen, ungültige Zeichen brechen nicht mehr ab, mehr Seiten werden erkannt
- Rezepte: Mengen wie „1/2 TL“ und „1 1/2 kg“ werden richtig gelesen
- Listen: geleerte Notiz bleibt leer (auch bei HA-Beschreibung); Notizen und Fotos bleiben, wenn HA kurz eine leere Liste meldet; abgelehnte Änderungen speichern nichts; entfernte Listen nehmen Vorschläge, Notizen und Anhänge mit; fehlgeschlagenes Hinzufügen hinterlässt nichts
- Offline vorgemerkte Änderungen gehen bei abgelaufener Anmeldung nicht mehr verloren
- Kalender: Suche über mehr als 400 Tage geht wieder; beim Verschieben einer Serie wandern Ausfälle mit; .ics-Import: abgesagte Serientermine, Outlook-Zeitzonen in Ausnahmen, kein doppelter Import; HA-Import: Serien mit fester Anzahl enden richtig
- Login-Bremse lässt sich im Heimnetz nicht mehr umgehen; iCal-Links nach 5 MB abgebrochen
- Benachrichtigungen: Erinnerungen auch für Termine, die kurz vorher in Google angelegt wurden; „morgen“ bei Terminen nach Mitternacht; keine doppelten Meldungen bei Änderungen von außen; vorgezogene Termine heißen „geändert“; Versandfehler bringen den Server nicht mehr zum Absturz

## 0.19.5
- Kochmodus: Schritte in ruhigerer Schrift (kleiner, halbfett, mehr Zeilenabstand) – lange Schritte passen besser

## 0.19.4
- Teilen: Fenster öffnet erst, wenn die Prüfung fertig ist, gleich in fertiger Größe (kein kurzes kleines Fenster mehr); „Link wird geprüft …“ nur, wenn es länger als 1,5 s dauert

## 0.19.3
- Teilen: erst „Link wird geprüft …“, dann direkt das passende Fenster (kein kurzes Aufblitzen des Listen-Formulars)

## 0.19.2
- Rezept: ausgewählte Zutaten kommen immer auf die Einkaufsliste (ohne Listenauswahl), Knopf „Auf Einkaufsliste“

## 0.19.1
- Teilen-Menü: bei erkanntem Rezept Umschalter „Als Rezept | Auf Liste“ mit Vorschau; der Haken speichert das Gewählte
- Rezept-Titel ohne Zusätze wie „Rezept des Tages 12.11.2015“ oder „| Chefkoch“
- Mehrzeilige Felder wachsen mit dem Text (kein Scrollbalken mehr im Notiz-Feld)

## 0.19.0
- Neuer Listentyp „Rezepte“: Rezeptsammlung mit Zutaten (Portionen umrechnen, fehlende Zutaten auf die Einkaufsliste) und Zubereitung
- Kochmodus: ein Schritt je Seite, Zutaten des Schritts, Timer; Bildschirm bleibt an
- Rezepte von Hand anlegen oder aus einem Link übernehmen (z. B. Rezeptwelt, Cookidoo – dort ohne Zubereitung, Thermomix-Blogs); auch über das Teilen-Menü

## 0.18.2
- Seite „Ich“: ohne Überschrift, obere Linie und Hinweistext; Familienbilder etwas größer und mittig unter dem Profilbild, „Bearbeiten“ bündig

## 0.18.1
- Links in Notizen sind klickbar („Link: domain.de ↗“) – in Listen direkt, bei Terminen unter dem Notiz-Feld
- Teilen-Menü: eine dabei neu angelegte Liste ist zunächst nur für dich sichtbar

## 0.18.0
- Teilen (Android): FamilyBoard erscheint im Teilen-Menü; Geteiltes landet auf einer bestehenden oder neuen Liste (Link als Notiz, mehrere Zeilen auf Wunsch als einzelne Einträge). Dafür die App einmal neu auf den Startbildschirm legen.

## 0.17.9
- Termin-Formular: Speichern per Haken oben rechts statt ✕; „Speichern“ und „Abbrechen“ unten entfallen (Abbrechen per Wischen)
- „Weitere Angaben“ in Akzentfarbe, ohne Trennlinie
- Alle einzeiligen Felder im Formular gleich hoch (auch Erinnerung bei ganztägig)
- Fenster: Titelzeile bleibt beim Scrollen stehen, mit dünner Linie darunter

## 0.17.8
- Dünnere Rahmen um Eingabefelder und umrandete Knöpfe

## 0.17.7
- Einzeln geänderter Serientermin zeigt beim erneuten Bearbeiten seine eigenen Angaben statt der der Serie
- Anmeldeseite: „Board“ in der Überschrift grau
- Kalender-Tagesfenster: Plus oben rechts statt ✕ (wie auf der Startseite), keine Linie unter dem letzten Termin

## 0.17.6
- Serientermine: beim Speichern und Löschen wählen, ob nur dieser Termin oder alle Termine der Serie gemeint sind
- Beim Bearbeiten einer Serie steht das Datum des angetippten Termins im Formular

## 0.17.5
- Startseite: unter dem Schul-Eintrag wieder die durchgehende Linie statt der Überschrift „Termine“

## 0.17.4
- Termin-Formular: Ort, Notiz und Wiederholen unter „Weitere Angaben“ (klappt weich auf; mit Inhalt automatisch offen)
- Termin-Fenster nur so hoch wie nötig
- Startseite: kleine Überschrift „Termine“ zwischen Schul-Eintrag und Terminen

## 0.17.3
- Stundenplan-Woche: etwas höhere Felder

## 0.17.2
- Stundenplan-Fenster: „Heute“ oder „Woche“ – umschalten per Tippen oder Wischen, das Fenster behält seine Höhe

## 0.17.1
- Benachrichtigungen zu Terminen: kurzer Titel, Terminname im Text – aufgeklappt ist er jetzt vollständig lesbar
- Schul-Eintrag: gleicher Abstand zu den Terminen wie zwischen den Terminen

## 0.17.0
- Stundenplan aus Home Assistant: auf „Heute“ steht über den Terminen, wann Schule ist und was gerade läuft
- Antippen zeigt die Stunden des Tages und die ganze Woche; ohne Schule wird der nächste Schultag angezeigt

## 0.16.5
- Heute-Seite lässt sich nicht mehr ein Stück scrollen, wenn sie gar nicht voll ist

## 0.16.4
- Terminzahl oben: bei weniger Terminen rollt die neue Zahl von unten herein, bei gleich vielen oder mehr von oben

## 0.16.3
- Gestapelte Personenbilder: die erste Person liegt jetzt auch bei vielen Personen oben, mit Trennring in allen Browsern
- Screenreader lesen die Namen bei den Personenbildern vor
- Doppelt eingetragene Personen bringen die Ansicht nicht mehr zum Absturz
- Nach einem Update startet die App offline wieder richtig (keine weiße Seite mehr)
- Tipp auf eine Benachrichtigung öffnet zuverlässig die passende Seite

## 0.16.2
- Gestapelte Personenbilder bei Terminen: die erste Person liegt jetzt oben, die weiteren darunter

## 0.16.1
- Listen springen beim Eintragen/Löschen nicht mehr: „Übertrage …“ erscheint nur noch, wenn es länger dauert, und schwebt über der Navileiste

## 0.16.0
- Alle Listen außer der Einkaufsliste liegen jetzt in FamilyBoard selbst – nicht mehr in Home Assistant, nicht für Alexa/Assist sichtbar
- Bestehende, von der App angelegte Listen werden beim ersten Start mit allen Einträgen, Notizen und Anhängen übernommen und danach in Home Assistant gelöscht

## 0.15.32
- Listen nur für dich: „Mitteilungen“ im Menü ausgeblendet (niemand sonst kann sie auslösen)
- Abgehakte Einträge verschwinden zuverlässig, auch wenn die Live-Verbindung der App kurz hängt

## 0.15.31
- Kalender: der heutige Tag hat oben und unten eine Linie
- Listen: Trennlinien unter den Kategorien etwas dünner

## 0.15.30
- Benachrichtigungen: kein Ein/Aus-Knopf mehr – was abgehakt ist, ist auf diesem Gerät aktiv
- Neues Häkchen „Termine (wenn im Termin aktiviert)“: Erinnerungen lassen sich einzeln abschalten

## 0.15.29
- Admin-Passwort vergessen: neues Passwort über die App-Einstellungen in HA setzen (Feld `admin_password_reset`)
- Mengen ausgeschaltet: auch schon eingetragene Mengen werden ausgeblendet

## 0.15.28
- Neue Liste: ohne Auswahl der Listenart (startet ohne Mengen), „Speichern“ neben dem Namen, Fenster schiebt sich ganz über die Tastatur
- Listenmenü: „Einkaufsliste (Mengen)“ heißt jetzt „Mengen anzeigen“
- Erinnerungen zeigen nur noch die Uhrzeit, ohne „in 30 Min.“
- Mehrtägige Termine behalten beim Bearbeiten ihr Enddatum
- Login-Sperre pro Gerät, zusätzlich Obergrenze an Fehlversuchen
- Nach Ändern von PIN/Passwort werden Mitteilungen der anderen Geräte abgemeldet

## 0.15.27
- Hinweis „Erledigt – Rückgängig“ passt in eine Zeile

## 0.15.26
- Termin-Fenster: Speichern beim Schließen zuverlässiger
