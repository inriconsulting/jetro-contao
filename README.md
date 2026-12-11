# Jetro für Contao

Übernimmt Termine aus [Jetro](https://www.jetro.tools/) in Contao-Kalender. Jetro schreibt öffentliche Termine
server-zu-server in die Website: anlegen, ändern, absagen, künftige löschen, mit Ort, Bild,
Livestream- und Anmeldelink. Die Redaktion in Contao behält alles, was Jetro nicht liefert
(Veröffentlichung, Hervorheben, Buchungen, weitere Inhaltselemente).

- Contao 5.3 bis 6.0, PHP ab 8.2 (Contao 6 verlangt PHP 8.4)
- nur Kern-Felder von `tl_calendar_events`, keine weiteren Erweiterungen nötig
- Lizenz MIT

Einrichtung und Darstellungen mit Bildern: [Termine auf der Contao-Seite der Gemeinde](https://www.jetro.tools/wissen/termine-contao-gemeinde-website/).

## Installation

1. Im **Contao Manager** nach „Jetro“ suchen und das Paket installieren, danach die Datenbank aktualisieren.
2. Im Backend unter **Inhalte → Jetro** eine Verbindung anlegen und einen **Standard-Kalender** wählen.
3. In der Liste auf **Token erzeugen** klicken und das Token kopieren. Contao zeigt es nur einmal an.
4. In Jetro unter **Einstellungen → Website** die Betriebsart „Jetro schreibt in Contao“ wählen, die
   Adresse der Website und das Token eintragen und die Verbindung testen.
5. Nach dem ersten Abgleich prüfen, ob die Terminliste der Website den Standard-Kalender zeigt.

Optional: Unter **Kalender-Zuordnungen** einzelne Jetro-Kalender (Schlüssel) eigenen Contao-Kalendern zuweisen.
Umhängen verschiebt die Termine beim nächsten Abgleich.

Token verloren? An derselben Verbindung ein neues erzeugen und in Jetro eintragen. Eine **neue** Verbindung
würde die bisherigen Termine als fremd behandeln.

Das Modul **Jetro** nur Administratoren oder vertrauten Redakteuren freigeben: Wer eine Verbindung bearbeiten darf,
bestimmt, in welche Kalender Jetro schreibt. Zur Auswahl stehen nur Kalender, die der Benutzer ohnehin bearbeiten darf.

Die Seite **Protokoll** zeigt die letzten 50 Anfragen von Jetro (Zeit, Pfad, Status, Fehlercode), ohne Inhalte und Token.

## Was das Paket tut

| | |
|---|---|
| Schnittstelle | `<Website>/api/jetro/v1`, nur für Jetro, ohne Session und Cookie |
| Anmeldung | Token je Verbindung, gespeichert nur als SHA-256 |
| Eigentum | Jetro ändert nur Termine, die es selbst angelegt hat |
| Absage | Termin bleibt sichtbar und zeigt „Abgesagt“ in Liste und Leseansicht |
| Löschen | nur künftige Termine; mit Buchungen nur unveröffentlicht; vergangene bleiben als Archiv |
| Bilder | PNG, JPEG, WebP bis 2 MB unter `files/jetro/` |
| Texte | werden wie Backend-Eingaben behandelt, Links nur `http`/`https` |

Hoster, die den Kopf `Authorization` streichen, sind kein Problem: Jetro sendet das Token zusätzlich in `X-Jetro-Token`.

Texte aus Jetro erscheinen auf der Website immer als Text, nie als HTML oder Insert-Tag. Bis Contao 5.7 kodiert das
Paket sie dafür beim Speichern, unter Contao 6 speichert es sie wie Contao selbst roh und überlässt das Kodieren der
Ausgabe — der Umstieg von 5 auf 6 braucht nichts weiter als Contaos eigene Datenbank-Migration.

## Entwicklung

```bash
docker build -t jetro-contao-test -f docker/test.Dockerfile docker
docker run --rm -v "$PWD":/app jetro-contao-test sh -c 'composer install && vendor/bin/phpunit'
```

Eine andere Contao-Version prüfen (für 5.3 das Abbild mit `--build-arg PHP=8.2` bauen):

```bash
docker run --rm -v "$PWD":/app jetro-contao-test sh -c \
  'composer require --no-update contao/core-bundle:5.7.* contao/calendar-bundle:5.7.* && composer update && vendor/bin/phpunit'
```

Integrationstest gegen ein echtes Contao mit MySQL: `CONTAO='6.0.*' DATABASE_URL=mysql://… tests/Integration/run.sh`
installiert das Paket, startet einen Webserver und prüft nacheinander den Vertrag über HTTP (`smoke.php`), die vier
Darstellungen auf einer echten Seite (`frontend.php`) und das Backend „Jetro“ samt Token (`backend.php`). Die CI führt
ihn für Contao 5.3, 5.6, 5.7 und 6.0 aus. Die Vertrags-Fixtures unter `tests/Fixtures/jetro/` stammen unverändert aus Jetro.

Der Vertrag zwischen Jetro und diesem Paket steht in der Jetro-Spezifikation `website-contao.md`
(Abschnitt „Vertrag Jetro → Paket (api 1)“). Abweichungen nur über eine Änderung dort.

## Termin-Vorlagen (optional)

Das Paket bringt vier Darstellungen für das Modul **Terminliste** aus dem Contao-Kern mit. Alle zeigen das Bild aus
Jetro und ohne Bild ein Kalenderblatt mit Tag und Monat, auch bei Serienterminen. Sie lassen sich mit der Tastatur
bedienen und verzichten bei „Bewegung reduzieren“ auf Animationen. Fremde Skript-Bibliotheken sind nicht nötig.

| Darstellung | Event-Template | Individuelles Template | Empfohlene Bildgröße |
|---|---|---|---|
| Slider mit Karten | `event_jetro_card` | `mod_eventlist_jetro_cards` | 440 × 250, zuschneiden |
| Große Bildkarten | `event_jetro_card_large` | `mod_eventlist_jetro_cards` | 680 × 383, zuschneiden |
| Kompakte Karten (ohne Bild) | `event_jetro_card_compact` | `mod_eventlist_jetro_cards` | – |
| Liste mit Vorschaubild | `event_jetro_list` | `mod_eventlist_jetro_list` | 176 × 176, zuschneiden |

![Slider mit Karten](docs/vorlagen/slider-desktop.png)
![Große Bildkarten](docs/vorlagen/gross-desktop.png)
![Kompakte Karten](docs/vorlagen/kompakt-desktop.png)
![Liste mit Vorschaubild](docs/vorlagen/liste-desktop.png)

Die Bilder zeigen die Testinstallation „Musterkirche“ mit erfundenen Terminen; die Grafiken darin sind für dieses
Projekt erzeugt und stehen wie die Screenshots unter der MIT-Lizenz des Pakets. Ansichten fürs Handy liegen daneben
(`*-mobil.png`).

Einrichtung:

1. Frontend-Modul „Terminliste“ anlegen, Kalender wählen, Format z. B. „Nächste 365 Tage“, Sortierung aufsteigend.
2. **Gesamtzahl der Termine** z. B. 6; **Anzahl der Wiederholungen** größer 0, sonst zeigt Contao jede Serie nur einmal.
3. Im Abschnitt **Darstellung** eine der Jetro-Darstellungen wählen. Das Paket stellt Event-Template und
   individuelles Template passend ein und trägt die empfohlene Bildgröße ein, wenn noch keine gesetzt ist.
   Mehrtägige Termine erscheinen dann nur einmal (Contao-Option „Termine nur einmal anzeigen“).
   „Contao-Standard“ setzt die Vorlagen zurück. Von Hand geht es weiter unter „Template-Einstellungen“.

Farben passen sich über CSS-Variablen an das eigene Design an, z. B.:

```css
.jetro-cards,
.jetro-list {
  --jetro-accent: #69bf44;
  --jetro-sheet: linear-gradient(120deg, #36b3a5, #69bf44 60%, #a3cc00);
}
```

Weitere Variablen: `--jetro-sheet-text`, `--jetro-card-bg`, `--jetro-text`, `--jetro-muted`, `--jetro-card-width`,
`--jetro-card-width-large`, `--jetro-card-width-compact`. Abgesagte Termine tragen die Klasse `jetro-cancelled`
und erscheinen ausgegraut mit „Abgesagt:“ vor dem Titel.

Die Vorlagen liegen als Twig-Dateien (`.html.twig`) im Paket und werden von Contao 5.3 bis 6.0 gleich gerendert.

Manche Themes bringen für die Leseansicht eine eigene Vorlage mit, die Titel und Bild nur in einem zusätzlichen
Kopfbereich zeigt. Erscheinen Termine mit Bild dort ohne Überschrift, das Lesemodul auf die Kern-Vorlage
`event_full` stellen.

Unter jeder Terminliste mit Jetro-Terminen steht klein „Termine aus Jetro“ (Link mit `rel="nofollow"`).
Abschalten lässt sich die Zeile je Verbindung unter **Anzeige**.
