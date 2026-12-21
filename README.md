<p align="center">
  <img src="images/icon.png" alt="" width="112">
</p>

<h1 align="center">ioBroker Objects</h1>

<p align="center">
  Dein ioBroker auf iPhone, iPad und Apple Watch.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6778004193"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Laden im App Store" height="44"></a>
</p>

<p align="center">
  <img src="images/iphone.png" alt="Dashboard, Objektbaum und Übersicht auf dem iPhone" width="820">
</p>

Die App zeigt dir alle Objekte und States deiner ioBroker-Installation, direkt und ohne Umweg über einen Server von uns. Du kannst darin suchen, Werte ändern und dir ein eigenes Dashboard für die Dinge bauen, die du jeden Tag anfasst.

Zum Ausprobieren brauchst du keine Installation: Die Demo-Verbindung bringt Beispieldaten mit.

## Dashboard

<p align="center">
  <img src="images/ipad-dashboard.png" alt="Dashboard mit mehreren Seiten auf dem iPad" width="820">
</p>

Du legst Seiten an, zum Beispiel für Zuhause, Klima und Garten, und füllst sie mit Karten. Es gibt fertige Karten für Licht, Rollladen, Thermostat, Raumklima, Tür- und Fensterkontakte, Bewegungsmelder, Energie und Szenen. Die passenden States schlägt die App vor, du kannst jede Zuordnung ändern. Jeder einzelne State lässt sich auch als schlichte Anzeige, Schalter oder Regler ablegen.

Jede Verbindung hat ihr eigenes Dashboard. Für ein Tablet an der Wand gibt es den Kiosk-Modus mit Code oder Face ID.

## Verlauf und Details

<p align="center">
  <img src="images/verlauf.png" alt="Detailansichten mit Verlaufsdiagrammen auf dem iPad" width="820">
</p>

In der Detailansicht stehen Wert, Zeitstempel, Rolle, Typ und die rohen Objektdaten. Läuft bei dir ein History-Adapter (history, sql oder influxdb), bekommst du dazu den Verlauf über 24 Stunden, 7 oder 30 Tage.

Vor dem Schreiben bei heiklen Dingen wie Schlössern, Türen, Alarm oder Heizung fragt die App nach.

## Favoriten und Einstellungen

<p align="center">
  <img src="images/favoriten-einstellungen.png" alt="Favoriten und Einstellungen auf dem iPhone" width="540">
</p>

Mehrere Verbindungen, Szenen, helles oder dunkles Erscheinungsbild, Startseite nach Wahl. Auf Wunsch gleicht iCloud deine Einrichtung zwischen den Geräten ab. Passwörter sind davon ausgenommen.

## Apple Watch

<p align="center">
  <img src="images/watch.png" alt="Liste, Lichtschalter und Heizungssollwert auf der Apple Watch" width="560">
</p>

Auf die Uhr kommen nur die States, die du dafür auswählst. Komplikationen zeigen Werte auf dem Zifferblatt, jede kann einen anderen Datenpunkt anzeigen. Die Uhr spricht dabei nie selbst mit ioBroker, sondern immer über das iPhone.

## Außerhalb der App

Es gibt Widgets für Home-Bildschirm und Sperrbildschirm, Schalter im Kontrollzentrum, Aktionen für Kurzbefehle und Siri und die Suche über Spotlight. Außerdem kann die App erkennen, ob du zu Hause bist, und das in einen State schreiben.

## Was du brauchst

iOS oder iPadOS 26.2 oder neuer, für die Uhr watchOS 26.2. Auf der ioBroker-Seite:

| Adapter | üblicher Port | wofür |
|---|---|---|
| simple-api | 8087 | Objekte und States lesen und schreiben |
| rest-api | 8093 | Alternative zu simple-api |
| web oder admin | 8082 | Live-Updates über socket.io |
| history, sql oder influxdb | | Verlaufsdiagramme, optional |

Ohne socket.io fragt die App die Werte regelmäßig ab.

## Zugriff von unterwegs

Gib die ioBroker-Ports nicht ungeschützt ins Internet frei. Die App funktioniert über VPN oder über Cloudflare Zero Trust mit Access Service Token. Du kannst pro Verbindung eine Adresse für daheim und eine für unterwegs eintragen, die App wechselt selbst.

## Datenschutz

Keine Telemetrie, kein eigener Cloud-Dienst. Passwörter und Cloudflare-Secrets liegen im Schlüsselbund deines Geräts.

## Fehler und Wünsche

Am besten als [Issue](https://github.com/entttom/iobroker-objects-release/issues). Hilfreich sind die Version der App und von iOS, der verwendete Adapter und ein Auszug aus dem Debug-Protokoll. Bitte vorher prüfen, dass darin keine Adressen oder Zugangsdaten stehen, die nicht öffentlich sein sollen.

Die leeren Dateien in diesem Repository sind Absicht. Es dient nur für Rückmeldungen, der Quellcode ist nicht öffentlich.

## In English

ioBroker Objects lets you browse and control your ioBroker installation from iPhone, iPad and Apple Watch, with a dashboard you build yourself, history charts, widgets and Siri shortcuts. The app speaks German and English. Bug reports are welcome in either language.
