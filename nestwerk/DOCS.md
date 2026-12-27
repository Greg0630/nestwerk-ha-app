# FamilyBoard

Familien-App für gemeinsame Einkaufslisten und den Familienkalender.

## Ersteinrichtung

1. App starten und das **Protokoll** öffnen.
2. Dort steht `Einrichtungscode: XXXXXXXX`.
3. `http://<HA-IP>:8765` öffnen, Code eingeben und den ersten Elternteil anlegen.
4. Unter **Ich** die weiteren Familienmitglieder anlegen.

## Google Kalender

1. In der Google Cloud Console einen OAuth-Client (Typ „Webanwendung“) anlegen,
   Weiterleitungs-URI: `https://<deine-domain>/api/google/callback`.
   Den Zustimmungsbildschirm auf **In Produktion** stellen, sonst läuft der
   Zugang nach 7 Tagen ab.
2. Hier unter **Konfiguration** `google_client_id` und `google_client_secret`
   eintragen, speichern und die App neu starten.
3. In der App unter **Ich → Kalender** auf „Mit Google verbinden“ tippen
   (über die Domain, nicht über die IP) und den Familienkalender wählen.
4. Darunter festlegen, welche HA-Kalender angezeigt werden (z. B. Ferien als
   Band, Handball für ein Kind).

## Ortsvorschläge (optional)

Beim Termin schlägt das Feld „Ort“ Adressen und Orte aus Google Maps vor.

1. Im selben Google-Cloud-Projekt ein Rechnungskonto verknüpfen und „Places API (New)“ aktivieren.
2. Einen API-Schlüssel anlegen und auf „Places API (New)“ beschränken; ein Tageslimit
   (Quotas, z. B. 500 Anfragen) verhindert Kosten.
3. Hier unter **Konfiguration** bei `google_maps_api_key` eintragen, speichern, App neu starten.

Ohne Schlüssel bleibt „Ort“ ein normales Textfeld.

## Bildersuche für Rezepte (optional)

Im Rezept sucht „Bild suchen“ ein Foto vom Essen bei Pixabay (kostenlos).

1. Auf https://pixabay.com/api/docs/ anmelden; der Schlüssel steht dort bei `key`.
2. Hier unter **Konfiguration** bei `pixabay_api_key` eintragen, speichern, App neu starten.

Ohne Schlüssel fehlt der Knopf, eigene Fotos gehen weiterhin.

## Admin-Passwort vergessen

1. In HA: Einstellungen → Apps → FamilyBoard → Konfiguration.
2. Bei `admin_password_reset` ein neues Passwort eintragen (mind. 8 Zeichen), speichern, App neu starten.
3. Mit dem neuen Passwort anmelden; alle bisherigen Admin-Sitzungen sind abgemeldet.
4. Das Feld wieder leeren und speichern – solange es gefüllt ist, zeigt die App einen Hinweis.
   Derselbe Wert gilt nur einmal; um ihn noch einmal zu verwenden, das Feld erst leeren und die App neu starten.

## Zugriff von außen

Cloudflare Tunnel: `<deine-domain>` → `http://<IP-von-Home-Assistant>:8765`.

## Daten

Alle App-Daten liegen in `/data` und sind Teil der HA-Backups.
