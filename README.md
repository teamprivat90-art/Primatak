# PRIMATAK – sichere private Startversion

## Installation
1. Node.js 22 LTS installieren. ZIP entpacken und Ordner im Terminal öffnen.
2. Supabase-Projekt erstellen. Im SQL Editor `supabase/schema.sql` einmal ausführen (neues Projekt).
3. `.env.example` als `.env.local` kopieren. Projekt-URL und öffentlichen anon/publishable Key eintragen. Niemals service_role oder Secret Key im Frontend verwenden.
4. `npm install`, dann `npm run dev`. Die angezeigte lokale URL öffnen.
5. In Supabase Authentication E-Mail-Bestätigung aktivieren, Passwortminimum 12 setzen, Rate Limits und CAPTCHA vor öffentlichem Betrieb konfigurieren. Site URL und erlaubte Redirect URLs für lokale und spätere HTTPS-Adresse konfigurieren.
6. Registrieren, E-Mail bestätigen und anmelden. Admin nur über SQL Editor nach Prüfung der Benutzer-ID: `insert into public.admins(id) values ('BENUTZER-UUID');` Keine fest eingebauten Admin-Passwörter. Admin-MFA vor produktivem Betrieb erzwingen.
7. `npm run build` erzeugt dist/. Auf einem HTTPS-Static-Host bereitstellen; Umgebungsvariablen beim Build setzen. PWA-Installation über Browser-Menü, sofern unterstützt.

## Umfang und Grenzen
Privater Textfeed, Suche eigener Beiträge, Likes, Löschen, Profil, Anmeldung, E-Mail-Reset, Rollenprüfung, Moderationsansicht, Meldungs-/Blockierungs-Datenmodell, responsives Glass-Design und PWA-Grundgerüst. Keine Offline-Funktion. Beiträge sind absichtlich nur für den Autor und Moderatoren sichtbar. Meldungen und Blockieren anderer Nutzer sind deshalb im normalen Feed noch nicht nutzbar. Keine öffentlichen Profile, Chats, Gruppen, Videos, Uploads, Empfehlungen oder 200 fertige Funktionen. Keine Altersprüfung. Kein produktionsreifer Jugendschutz. Keine Live-Integrationstests durchgeführt.

Vor Freigabe: mit zwei Testkonten RLS und Rollen prüfen, Admin-MFA und Missbrauchsschutz, Lösch-/Exportprozesse, Datenschutz und rechtliche Anforderungen, altersgerechte Moderation und sichere Kontaktfreigaben implementieren. Keine echten personenbezogenen Daten während der Entwicklung verwenden.
