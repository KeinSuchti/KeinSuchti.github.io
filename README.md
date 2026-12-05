# Serien

## Gemeinsame Feast-Auswahl

Damit die ausgewürfelten Snack- und Abendessen-Einträge für alle angemeldeten Nutzer sichtbar
sind und live synchronisiert werden, führe
[`supabase/migrations/20261010000000_add_shared_feast_selection.sql`](supabase/migrations/20261010000000_add_shared_feast_selection.sql)
im Supabase SQL Editor aus.

## Gemeinsame Bewertungen

Damit angemeldete Nutzer Feast-, Bier-, Cocktail- und Einträge eigener Listen persönlich bewerten
können und gemeinsame Durchschnitte angezeigt werden, führe
[`supabase/migrations/20261013000000_add_shared_item_ratings.sql`](supabase/migrations/20261013000000_add_shared_item_ratings.sql)
im Supabase SQL Editor aus. Vorhandene Bewertungen werden als erste Stimme des Eintragserstellers
übernommen, da das bisherige Schema keine bewertende Person speichert. Eigene Listen und ihre
Einträge sind danach für angemeldete Nutzer sichtbar; bearbeiten und löschen kann sie weiterhin
nur der jeweilige Besitzer.

## Desktop-App und Android-APK

Die Apps laden die veröffentlichte Webseite `https://keinsuchti.github.io/` in einer
Desktop- bzw. Android-Webview. Eine Internetverbindung ist erforderlich; Anmeldung,
Konten und Passwort-Links verwenden weiterhin die vorhandene Webseite.

Die Builds starten automatisch bei Änderungen an den App-Dateien auf `main` oder lassen
sich unter **Actions > Build desktop app and Android APK > Run workflow** manuell starten.
Nach einem erfolgreichen Lauf können der Windows-Installer und die Android-Debug-APK unter
**Actions > Artifacts** heruntergeladen werden. Die APK ist nicht für den Play Store signiert.

Für lokale Builds Node.js 22 oder neuer installieren und im Projektordner ausführen:

```sh
npm ci
npm run build:desktop
npm run app:android:add
npm run app:android:sync
```

Den Android-Build anschließend im erzeugten `android`-Projekt mit Android Studio oder
`gradlew assembleDebug` erstellen. Dafür werden außerdem JDK 21 und das Android SDK benötigt.

## Supabase-Konten einrichten

Für Yu-Gi-Oh!-Deckkategorien zuerst
[`supabase/migrations/20261003000000_add_yugioh_deck_category.sql`](supabase/migrations/20261003000000_add_yugioh_deck_category.sql)
im Supabase SQL Editor ausführen. Dadurch wird die Kategorie-Spalte für bestehende Decks ergänzt. Jedes Deck erhält genau eine der Kategorien „Sonntagsdeck“, „Kartenstapel“, „Spielbar“ oder „Starterdecks“; im Filter können mehrere Kategorien gleichzeitig ausgewählt werden.

Für die numerische Position eines Decks im Deckkoffer
[`supabase/migrations/20261115122600_add_yugioh_deck_box_position.sql`](supabase/migrations/20261115122600_add_yugioh_deck_box_position.sql)
im Supabase SQL Editor ausführen.

Für die Battle-Arena-Statistik pro Deck
[`supabase/migrations/20261113000000_add_yugioh_battle_stats.sql`](supabase/migrations/20261113000000_add_yugioh_battle_stats.sql)
und danach
[`supabase/migrations/20261113134000_add_yugioh_battle_losses.sql`](supabase/migrations/20261113134000_add_yugioh_battle_losses.sql)
ausführen. Um bestehende Siege und Niederlagen zurückzusetzen, anschließend einmalig
[`supabase/migrations/20261113145500_reset_yugioh_battle_stats.sql`](supabase/migrations/20261113145500_reset_yugioh_battle_stats.sql)
im Supabase SQL Editor ausführen. Diese Migration setzt alle bisherigen Siege und Niederlagen auf
null zurück. Danach werden eindeutige Siege und Niederlagen beim Schließen des Duells gespeichert; bei
Team-Duellen erhält jedes Deck auf der Siegerseite einen Sieg und jedes Deck auf der Verliererseite eine
Niederlage. Bei der zufälligen Deck-Zuteilung sinkt die Ziehungswahrscheinlichkeit mit der Zahl der
gespeicherten Siege und Niederlagen (Gewicht: `1 / (1 + Duelle)`); innerhalb einer Zuteilung wird kein
Deck doppelt gezogen.

Für die Battle-Arena-Audios zuerst
[`supabase/setup_battle_music_storage.sql`](supabase/setup_battle_music_storage.sql)
im Supabase SQL Editor ausführen. Anschließend die MP3-Dateien aus `.supabase-assets` in den
Bucket **battle-music** hochladen und die Dateinamen beibehalten. Die Hintergrundmusik wird passend
zum Duell-Theme ausgewählt: `yugioh-duel-background-v1.mp3` für Yu-Gi-Oh! und
`stronghold-crusader-v1.mp3` für Stronghold Crusader. Die gemeinsamen Yu-Gi-Oh!-Sounds sind
`duel-start-v1.mp3`, `duel-defeat-v1.mp3` und `duel-life-points-v1.mp3`. Für Stronghold kommen diese
Sounds hinzu:

- Duellstart: `stronghold-duel-start-1-v1.mp3` bis `stronghold-duel-start-5-v1.mp3`
- Niederlage: `stronghold-duel-defeat-1-v1.mp3`, `stronghold-duel-defeat-2-v1.mp3`
- Sieg ohne erlittenen Schaden: `stronghold-duel-defeat-no-damage-v1.mp3`
- Schaden ab 4000, 2000–3999, 501–999 und unter 500: `stronghold-damage-over-4000-v1.mp3`,
  `stronghold-damage-2000-3999-v1.mp3`, `stronghold-damage-501-999-v1.mp3` und
  `stronghold-damage-under-500-v1.mp3`
- Lebenspunkte fallen auf 501–999 oder 1–499: `stronghold-life-points-501-999-v1.mp3` und
  `stronghold-life-points-1-499-v1.mp3`

Die Stronghold-Start- und regulären Niederlagensounds werden zufällig ausgewählt. Wenn ein Treffer
gleichzeitig eine Schadens- und Lebenspunkteschwelle auslöst, werden beide passenden Sounds
nacheinander abgespielt. Der Spezial-Niederlagensound wird verwendet, wenn der Gewinner während
des Duells keinen Schaden erhalten hat. Der Bucket ist öffentlich lesbar, damit die Sounds über Supabase
Storage/CDN ausgeliefert werden können; anonyme Uploads werden nicht freigegeben. Beim CLI-Upload
`--cache-control "max-age=31536000"` setzen. Versionierte Dateinamen ermöglichen bei späteren
Änderungen einen neuen Cache-Key.

Beispiel für einen Upload aus PowerShell:

```powershell
supabase storage cp --experimental --remote --cache-control "max-age=31536000" --content-type audio/mpeg .supabase-assets\yugioh-duel-background-v1.mp3 ss:///battle-music/yugioh-duel-background-v1.mp3
supabase storage cp --experimental --remote --cache-control "max-age=31536000" --content-type audio/mpeg .supabase-assets\duel-start-v1.mp3 ss:///battle-music/duel-start-v1.mp3
```

Die Audiodateien werden mit 96 kbit/s komprimiert und nicht in Postgres oder im Git-Repository
gespeichert. Die Seite weist ihnen erst beim Start der Arena eine Storage-URL zu; einzelne Effekte
werden erst bei der Wiedergabe geladen. Ein normaler Seitenaufruf lädt daher keine Battle-Arena-Audios.

Für Registrierungslinks, Nutzernamen-Login, Kontoverwaltung und Rollenverwaltung zuerst
[`supabase-account-setup.sql`](supabase-account-setup.sql) vollständig im Supabase SQL Editor ausführen.
Falls das Kontoschema bereits eingerichtet wurde, führe das aktualisierte SQL-Script erneut aus,
damit die Tabelle und Funktionen für einmalige Registrierungslinks, das Löschen des eigenen Kontos
und die Admin-Kontoverwaltung angelegt werden.
Wenn beim Erstellen eines Registrierungslinks eine Datenbankfehlermeldung erscheint, prüfe, ob
dieses aktualisierte Script erfolgreich ausgeführt wurde; der Admin-Link wird in
`public.registration_invites` gespeichert.

Deaktiviere in Supabase unter **Authentication > Settings > User Signups** öffentliche Registrierungen,
damit niemand die Login-Maske oder die öffentliche Auth-API zur Kontoerstellung verwenden kann.
Admin-Registrierungslinks werden weiterhin serverseitig erstellt; das aktualisierte SQL-Script legt
dafür eine Tabelle mit gehashten, einmalig nutzbaren Tokens an.

Die Edge Functions mit der Supabase CLI aus PowerShell im Projektordner bereitstellen:

```sh
supabase link --project-ref tqxyofqzlflnpfomslky
supabase functions deploy login-with-username --project-ref tqxyofqzlflnpfomslky
supabase functions deploy create-user-invite --project-ref tqxyofqzlflnpfomslky
supabase functions deploy complete-user-registration --project-ref tqxyofqzlflnpfomslky
supabase functions deploy manage-user-account --project-ref tqxyofqzlflnpfomslky
supabase secrets set APP_ORIGIN=https://keinsuchti.github.io
```

Nach Änderungen an Registrierung oder Username-Login müssen die aktualisierten Funktionen
`complete-user-registration` und `login-with-username` erneut deployed werden. Das SQL-Script wird
nicht in PowerShell ausgeführt, sondern im Supabase Dashboard unter **SQL Editor**.

Supabase stellt `SUPABASE_URL` und `SUPABASE_SERVICE_ROLE_KEY` für die Edge Functions bereit;
Username-Login und Registrierung verwenden zusätzlich `SUPABASE_ANON_KEY`. `APP_ORIGIN` muss auf
die HTTPS-Ursprungsadresse der Webseite zeigen. Der Service-Role-Key bleibt serverseitig und darf
nicht in `index.html` veröffentlicht werden.

Neue Konten können nur Admins im Administratorbereich ermöglichen. Der Admin erstellt einen
einmaligen Registrierungslink und kopiert ihn über den Copy-Button. Der Link läuft nach sieben Tagen
ab; der eingeladene Nutzer trägt auf der Registrierungsseite E-Mail-Adresse, Nutzernamen und Passwort
ein. Der Link wird serverseitig einmalig eingelöst; in der Datenbank wird nur sein Hash gespeichert.
Setze in Supabase **Authentication > URL Configuration > Site URL** auf
`https://keinsuchti.github.io/` und erlaube dieselbe Adresse als Redirect-URL für Passwort-Resets.
Damit automatische Link-Prüfer in E-Mail-Systemen den einmaligen Reset-Link nicht vor dem Nutzer
verbrauchen, ändere unter **Authentication > Email Templates > Reset Password** den Link so, dass
er den Token-Hash an die Webseite übergibt, statt `{{ .ConfirmationURL }}` zu verwenden:

```html
<h2>Passwort zurücksetzen</h2>
<p>Öffne die Seite und bestätige den Reset erst nach dem Laden:</p>
<p><a href="{{ .RedirectTo }}#token_hash={{ .TokenHash }}&amp;type=recovery">Passwort zurücksetzen</a></p>
```

Die Webseite fragt erst nach einem bewussten Klick auf „Reset-Link bestätigen“ bei Supabase nach
dem Token. Er steht im URL-Fragment und wird daher nicht an den Webseitenserver übertragen. Der
Token wird nicht automatisch eingelöst, wenn ein E-Mail-Scanner den Link nur öffnet.
Nach der Bestätigung kann ein neues Passwort gesetzt werden. Falls ein Reset-Link nicht versendet
wird, zeigt die Webseite nun Supabase' konkrete Fehlermeldung und, sofern verfügbar, den Fehlercode;
prüfe zusätzlich **Authentication > Logs**, die SMTP-/E-Mail-Provider-Protokolle, Rate-Limits und
die Redirect-Allowlist. Supabase begrenzt Passwort-Reset-Anfragen standardmäßig auf eine Anfrage
pro Nutzer je 60 Sekunden. Der integrierte E-Mail-Dienst versendet höchstens zwei Auth-E-Mails pro
Stunde für das gesamte Projekt; nach `email rate limit exceeded` muss dieses Projektlimit abgewartet
werden. Für ein höheres Versandlimit einen eigenen SMTP-Anbieter konfigurieren und anschließend
**Authentication > Rate Limits** prüfen/anpassen. Wiederholtes Klicken setzt das Limit nicht zurück.
Angemeldete Nutzer können ihr Passwort außerdem im Bereich **Benutzerkonto > Passwort ändern**
ändern. Die Webseite prüft das aktuelle Passwort erneut und speichert das neue Passwort über
Supabase Auth; Passwörter werden in Supabase Auth und nicht in der `profiles`-Tabelle verwaltet.

Das SQL-Script legt die Rollen `user` und `admin` an, schützt Profile per Row Level Security und
erstellt den Admin-Bereich für Rollenverwaltung. Normale Nutzer können ihr eigenes Profil verwalten;
Admins können Konten einsehen, Rollen ändern, Nutzerkonten sperren und löschen sowie Passwort-Reset-
E-Mails für andere Konten einschließlich anderer Admins anfordern. Sperren, Löschen und Herabstufen
schützen das letzte aktive Administratorkonto. Dafür müssen das aktualisierte SQL-Script ausgeführt und
`manage-user-account` deployed sein. Ein bereits vorhandener, bestätigter
Account mit der Adresse `1keinsuchti1@gmail.com` wird beim Ausführen zum Admin. Falls der Account
erst danach per Admin-Einladung erstellt wird, das Script nach dem Erstellen des Kontos erneut
ausführen. Nutzer können ihr eigenes Konto im Benutzerkonto löschen; das SQL verhindert dabei, dass
der letzte Admin sein Konto entfernt.

Das Administratorkonto `1keinsuchti1@gmail.com` wird beim Ausführen des SQL-Scripts als geschützt
markiert. Andere Konten können dessen Rolle, Zugriff und Passwort nicht über den Adminbereich ändern
oder das Konto löschen. Im eigenen Benutzerkonto wird für dieses Konto die Kontolöschung ausgeblendet.
Der Schutz bleibt auch dann bestehen, wenn die E-Mail-Adresse des Kontos später geändert wird.

Nutzernamen dürfen 3 bis 24 Zeichen aus Groß- und Kleinbuchstaben, Zahlen, Punkt, Bindestrich und
Unterstrich enthalten. Die Schreibweise bleibt erhalten, beim Login wird der Name unabhängig von
Groß- und Kleinschreibung gefunden. Führe das aktualisierte SQL-Script aus, damit die Datenbank diese
Regel ebenfalls zulässt.