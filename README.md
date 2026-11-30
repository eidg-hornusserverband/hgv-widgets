# HGV Widgets – WordPress-Plugin für Hornusser-Gesellschaften

Mit diesem Plugin zeigen Hornusser-Gesellschaften Daten aus
[hgverwaltung.ch](https://www.hgverwaltung.ch) auf ihrer WordPress-Homepage:
Termine und Kalender, Spielplan und Resultate, Kader, Statistiken
(Durchschnitte, Rangpunkte, Nummern, Streiche, Spielerstatistik …) und die
Vereinskarte. Die Widgets stellen Sie in WordPress mit einem Konfigurator
zusammen und fügen sie per Shortcode auf beliebigen Seiten ein. Die Daten
sind immer aktuell, weil sie beim Anzeigen direkt von hgverwaltung.ch
kommen.

**[Neueste Version herunterladen (hgv-widgets.zip)](https://github.com/eidg-hornusserverband/hgv-widgets/releases/latest/download/hgv-widgets.zip)**
· [Alle Versionen](https://github.com/eidg-hornusserverband/hgv-widgets/releases)

> Testversionen für Pilotvereine sind auf der Seite
> [Alle Versionen](https://github.com/eidg-hornusserverband/hgv-widgets/releases)
> als „Pre-release“ markiert. Sie werden nicht automatisch als Update
> angeboten.

## Inhalt

- [Voraussetzungen](#voraussetzungen)
- [Installieren](#installieren)
- [Webcode einrichten](#webcode-einrichten)
- [Widget anlegen und einfügen](#widget-anlegen-und-einfügen)
- [Widgets verwalten](#widgets-verwalten)
- [Aktualisieren](#aktualisieren)
- [Umstieg vom bisherigen Plugin „HGT WP Plugin“](#umstieg-vom-bisherigen-plugin-hgt-wp-plugin)
- [Datenschutz](#datenschutz)
- [Häufige Fragen](#häufige-fragen)
- [Fehler melden](#fehler-melden)
- [Lizenz](#lizenz)

## Voraussetzungen

- WordPress 6.4 oder neuer, PHP 7.4 oder neuer
- Ein Benutzerkonto mit der Rolle **Administrator** (nur Administratoren
  können Widgets anlegen, bearbeiten und löschen)
- Der **Webcode** Ihrer Gesellschaft: bei hgverwaltung.ch anmelden, Menü
  „Stammdaten“ → „Gesellschaft“

## Installieren

1. [hgv-widgets.zip herunterladen](https://github.com/eidg-hornusserverband/hgv-widgets/releases/latest/download/hgv-widgets.zip).
   Die Datei nicht entpacken.
2. In WordPress: **Plugins → Installieren → Plugin hochladen**, die Datei
   auswählen und **Jetzt installieren** klicken.
3. **Plugin aktivieren** klicken.

Im Menü links erscheint nun **HGV Widgets**.

## Webcode einrichten

1. **HGV Widgets → Einstellungen** öffnen.
2. Den Webcode eingeben und **Speichern** klicken.

Das Plugin prüft den Webcode gleich bei hgverwaltung.ch und zeigt die
gefundenen Mannschaften an. Der Webcode gilt für alle neuen Widgets; Sie
müssen ihn nur einmal eingeben. Ist das bisherige Plugin „HGT WP Plugin“
installiert, ist dessen Webcode bereits vorgeschlagen.

## Widget anlegen und einfügen

1. **HGV Widgets → Neues Widget** öffnen.
2. **Datenquelle** wählen (z.B. „Spielplan & Resultate“ oder
   „Statistiken“).
3. **Konfigurieren:** Mannschaft, Jahr, Spalten, Darstellung (Tabelle,
   Karten, Kalender, Diagramm …), Farben und weitere Einstellungen. Die
   Vorschau rechts zeigt sofort, wie das Widget auf der Homepage aussieht.
4. **Speichern:** einen Namen vergeben (z.B. „Spielplan 1. Mannschaft“) und
   speichern. Danach erscheint der Shortcode, z.B. `[hgv_widget id="12"]`,
   mit dem Knopf **Shortcode kopieren**.
5. Die gewünschte Seite oder den Beitrag bearbeiten und den Shortcode
   einfügen:
   - **Block-Editor:** Block **„Shortcode“** hinzufügen und den Shortcode
     hineinkopieren.
   - **Klassischer Editor:** den Shortcode direkt in den Text kopieren.
   - **Page Builder** (Elementor, Divi …): das Element „Shortcode“ des
     Page Builders verwenden.
6. Seite speichern und ansehen.

Im Editor selbst erscheint nur der Shortcode; das Widget sehen Sie in der
Vorschau bzw. auf der veröffentlichten Seite. Dasselbe Widget kann auf
mehreren Seiten und auch mehrfach auf derselben Seite stehen.

## Widgets verwalten

Unter **HGV Widgets → Alle Widgets** stehen alle Widgets mit Datenquelle,
Webcode, Shortcode und der Spalte **„Verwendet auf“** (auf welchen Seiten,
Beiträgen und Widget-Bereichen der Shortcode steht).

- **Bearbeiten:** öffnet das Widget im Konfigurator. Nach „Änderungen
  speichern“ wirkt die Änderung sofort überall, wo der Shortcode steht.
- **Duplizieren:** legt eine Kopie an, z.B. als Vorlage für eine andere
  Mannschaft.
- **Löschen:** zeigt zuerst, wo das Widget noch eingebunden ist. Nach dem
  Löschen sehen Besucher an diesen Stellen nichts mehr (Administratoren
  sehen einen Hinweis). Entfernen Sie den Shortcode am besten zuerst von
  diesen Seiten.

„Verwendet auf“ findet Shortcodes in Seiten, Beiträgen, Vorlagen und
Widget-Bereichen, nicht aber in Einstellungen mancher Page Builder.

## Aktualisieren

Neue Versionen erscheinen wie bei anderen Plugins unter **Dashboard →
Aktualisierungen** bzw. in der Plugin-Liste mit dem Link **Jetzt
aktualisieren**. Unter **Plugins** können Sie für HGV Widgets auch
**Automatische Aktualisierungen aktivieren**. Ihre Widgets und Einstellungen
bleiben bei einem Update erhalten, und die Widgets auf Ihren Seiten
erhalten Verbesserungen und Fehlerkorrekturen automatisch.

Von Hand geht es auch: die neue `hgv-widgets.zip` herunterladen, unter
**Plugins → Installieren → Plugin hochladen** hochladen und **Aktuelle
Version durch hochgeladene ersetzen** wählen.

Was sich in einer Version geändert hat, steht auf der Seite
[Alle Versionen](https://github.com/eidg-hornusserverband/hgv-widgets/releases).

## Umstieg vom bisherigen Plugin „HGT WP Plugin“

Beide Plugins können gleichzeitig aktiv sein. So stellen Sie ohne Eile
Seite für Seite um:

1. HGV Widgets installieren und den Webcode einrichten (er ist aus dem
   bisherigen Plugin vorgeschlagen).
2. Für jede Stelle mit einem alten Shortcode (`[hgv type="…"]`) ein
   passendes Widget anlegen und den alten Shortcode durch den neuen
   (`[hgv_widget id="…"]`) ersetzen.
3. Wenn keine alten Shortcodes mehr vorhanden sind, das bisherige Plugin
   unter **Plugins** deaktivieren und löschen.

Wer bisher HTML-Code aus dem Online-Konfigurator auf der Homepage eingefügt
hat, kann das Widget im Plugin gleich nachbauen und den HTML-Block durch den
Shortcode ersetzen. Dann erhält es künftig Updates automatisch.

## Datenschutz

Das Plugin speichert keine Daten über Besucher und setzt keine Cookies.
Beim Anzeigen der Widgets lädt der Browser der Besucher jedoch Daten von
folgenden Diensten; diese erhalten dabei die IP-Adresse der Besucher:

| Dienst | Wofür | Wann |
|---|---|---|
| hgverwaltung.ch (`www.hgverwaltung.ch`) | Daten aller Widgets (Spiele, Termine, Statistiken …) | bei jedem Widget |
| swisstopo, Bundesamt für Landestopografie (`wmts20.geo.admin.ch`) | Kartenkacheln (Karte, Satellit) | nur Vereinskarte |
| OpenStreetMap (`tile.openstreetmap.org`) | Kartenkacheln | nur Vereinskarte mit Kartenstil „OpenStreetMap“ |

Nur als Links, also erst wenn Besucher darauf klicken: Google Maps
(„Route“ in der Vereinskarte), Google Kalender und Kalender-Abonnements
(„Termine abonnieren“).

Alle Programmdateien (auch die Kartenbibliothek Leaflet) liefert das Plugin
selbst aus; es lädt keine Skripte oder Schriften von anderen Anbietern.
Für Updates fragt Ihre WordPress-Installation (der Server, nicht die
Besucher) regelmässig bei GitHub (`api.github.com`) nach neuen Versionen,
und beim Speichern des Webcodes prüft sie diesen bei hgverwaltung.ch.

Vorschlag für die Datenschutzerklärung Ihrer Homepage (bitte an Ihre
bestehende Erklärung anpassen):

> Auf einigen Seiten zeigen wir Spielpläne, Resultate, Statistiken und
> Termine unserer Gesellschaft an, die von hgverwaltung.ch geladen werden.
> Die Vereinskarte verwendet Kartenmaterial von swisstopo bzw.
> OpenStreetMap. Beim Aufruf dieser Seiten übermittelt Ihr Browser Ihre
> IP-Adresse an diese Dienste, damit die Inhalte ausgeliefert werden
> können.

## Häufige Fragen

**Beim Speichern des Webcodes heisst es „hgverwaltung.ch war nicht
erreichbar“.**
Der Webcode wurde trotzdem gespeichert. Manche Webhoster blockieren
Verbindungen des Servers zu anderen Seiten. Die Widgets funktionieren
trotzdem, denn die Besucher laden die Daten direkt. Tritt die Meldung immer
auf, fragen Sie Ihren Webhoster, ob ausgehende Verbindungen erlaubt sind
(auch nötig für Updates).

**Das Widget erscheint nicht auf der Seite.**
- Stimmt die Nummer im Shortcode? Sie steht in der Übersicht unter
  „Shortcode“. Als Administrator sehen Sie auf der Seite einen roten
  Hinweis, wenn es das Widget nicht gibt.
- Nutzen Sie ein Cache-Plugin (z.B. WP Rocket, W3 Total Cache), leeren Sie
  den Cache.
- Im Editor erscheint nur der Shortcode; das Widget sehen Sie in der
  Vorschau oder auf der veröffentlichten Seite.

**Das Widget zeigt „Keine Daten“.**
Für die gewählte Mannschaft bzw. das gewählte Jahr gibt es bei
hgverwaltung.ch keine Einträge. Prüfen Sie die Auswahl im Widget oder im
Konfigurator.

**Ein Redakteur sieht das Menü „HGV Widgets“ nicht.**
Widgets verwalten dürfen nur Administratoren. Shortcodes in Seiten
einfügen dürfen alle, die Seiten bearbeiten dürfen.

**Ich habe eine neue Mannschaft bei hgverwaltung.ch erfasst.**
Ist im Widget die Mannschaftsauswahl aktiv, erscheint die neue Mannschaft
automatisch. Soll ein Widget sie fest anzeigen, im Konfigurator bearbeiten.

## Fehler melden

Fehler und Wünsche bitte über das
[Formular im HGV-Wiki](https://wiki.hgverwaltung.ch/form/43f02101-44b7-4d6a-926e-d4e148f780eb)
melden, mit Angabe von Plugin-Version (unter **Plugins** ersichtlich), Link
zur betroffenen Seite und einer kurzen Beschreibung.

## Lizenz

HGV Widgets steht unter der [GNU General Public License v2.0](LICENSE) oder
einer späteren Version. Enthalten sind
[Leaflet](https://leafletjs.com) (BSD-2-Clause) und
[Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker)
(MIT); deren Lizenzen liegen im Plugin bei.

Herausgeber: Eidgenössischer Hornusserverband (EHV).
