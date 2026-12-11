# Wolkenatlas

Persönliches digitales Flugbuch für Gleitschirmflüge. Läuft auf PC und Handy — im Browser
und als App auf dem Home-Bildschirm (siehe „Web-App „Wolkenatlas““).
Repository: `paradata24/wolkenatlas` · Stand dieser Beschreibung: Dezember 2026.

Bis November 2026 hieß die Seite „Flugbuch“. Der Name **Wolkenatlas** steht seither im
Titel, in der Kopfzeile, auf der Anmeldeseite und unter dem App-Symbol. Im Text der Seite
bleibt „Flugbuch“ das Wort für die Sammlung deiner Flüge („Noch kein Flug im Flugbuch“).

**Der Besitzer dieses Projekts programmiert nicht.** Erkläre Änderungen in Alltagssprache,
nicht in Fachbegriffen, und mach nie eine Änderung, ohne kurz zu sagen, was sie bewirkt.

## Für Claude im Chat

Diese Datei ist die vollständige Beschreibung des Flugbuchs, so wie es gerade ist. Wer sie
im Chat bekommt, sieht den Programmcode (`index.html`) nicht — nur diese Beschreibung.
Darum gilt im Chat:

- **Antworten auf Deutsch und in Alltagssprache.** Keine Fachbegriffe ohne Erklärung.
- **Was hier steht, ist der aktuelle Stand.** Fragen zum Verhalten der App lassen sich
  daraus beantworten; was hier nicht steht, gibt es (noch) nicht.
- **Ideen und Änderungswünsche** am besten als klare Beschreibung formulieren — was soll
  sich für mich sichtbar ändern? Diese Beschreibung gebe ich dann an Claude Code weiter,
  das die Änderung im Repository macht.
- **SQL für Supabase** immer als vollständigen Block zum Kopieren, mit dem Hinweis, wo er
  hingehört (Supabase → **SQL Editor**). Niemals etwas vorschlagen, das Daten löscht, ohne
  ausdrücklich darauf hinzuweisen.
- Die **festgelegten Regeln** weiter unten sind bewusste Entscheidungen und gelten auch hier.

### Die Reiter auf einen Blick

| Reiter | wofür |
| --- | --- |
| **Flüge** | Kennzahlen oben, darunter alle Flüge (am PC als Tabelle, am Handy als Kärtchen); „Flug eintragen“ öffnet das Formular |
| **Orte** | Karte mit allen Start-, Lande- und Groundhandling-Plätzen, Alpin-Orten und Family Spots, mit Filter und Geländefarben |
| **S.o.S.** | Stay or Start: Ampel-Check für Hike & Fly, liegt nur im Handy und geht auch ohne Netz |
| **Reminder** | alle Kommentare und Reminder zu den Flügen, wie ein Tagebuch |
| **Ausrüstung** | Schirme (mit Klasse) und Gurtzeuge, mit Anzahl Flüge und Flugzeit |
| **Statistik** | Säulenbild pro Monat und Auswertung nach Art, Ort und Ausrüstung |
| **Sicherung** | komplettes Flugbuch als JSON herunterladen und wieder einlesen; CSV für Excel |

**Am PC** stehen alle sieben Reiter als Text oben rechts in der Kopfzeile. **Am Handy**
(Bildschirm bis 640 Pixel breit) wandern sie als **Leiste an den unteren Rand**, mit Symbol
und kurzem Namen: *Flüge*, *Orte*, *S.o.S.*, *Reminder* und *Mehr*. Unter **Mehr** klappt
ein kleines Menü mit *Ausrüstung*, *Statistik* und *Sicherung* auf; ein Tipp daneben schließt
es. Der gerade offene Reiter leuchtet rosa — bei den drei aus dem Menü leuchtet *Mehr*.
Die E-Mail-Adresse neben dem Namen steht am Handy nicht mehr, um Platz zu sparen.
Wer den Reiter wechselt, landet oben auf der neuen Seite.

## Aufbau

Bewusst simpel gehalten: Das ganze Programm steckt in **einer Datei**, `index.html`, mit HTML,
CSS und JavaScript darin. Kein Build-Schritt, kein npm, kein Framework. Wer am Flugbuch
etwas ändert, ändert genau diese Datei.

Dazu kommen seit November 2026 nur die Teile der Web-App (siehe „Web-App „Wolkenatlas““):
`manifest.webmanifest` (App-Beschreibung), `sw.js` (Hintergrund-Helfer), `favicon.svg`,
`apple-touch-icon.png` und der Ordner `icons/` mit Logo und Symbolen.

- **Hosting:** Vercel, verbunden mit diesem Repository. Jeder Push wird automatisch veröffentlicht.
- **Datenbank und Login:** Supabase (Gratis-Tarif).
- **Karte:** Leaflet mit OpenTopoMap, im Browser entfärbt — ohne Schlüssel und ohne Konto.
- **Höhen der Orte:** Open Topo Data, ebenfalls ohne Schlüssel und ohne Konto.
- **Hangneigung und Hangausrichtung:** selbst berechnet aus den „Terrain Tiles“ auf Amazon,
  ebenfalls ohne Schlüssel und ohne Konto (siehe „Gelände: Hangneigung und Hangausrichtung“).
- **Externe Bibliotheken** werden per CDN geladen (Leaflet, supabase-js). Nichts wird installiert.

Ganz oben im `<script type="module">`-Block stehen `SUPABASE_URL` und `SUPABASE_KEY`.
Der Schlüssel ist der öffentliche „anon key“ und gehört dort hin — das ist so vorgesehen.
Der `service_role`-Schlüssel darf **niemals** in diese Datei.

## Datenbank

Drei Tabellen in Supabase, jede mit `user_id` und aktiviertem Row Level Security,
sodass jedes Konto nur eigene Zeilen sieht.

**`places`** — Start- und Landeplätze
`id, user_id, name, type, lat, lng, dirs, elev, info, created_at`
`type`: `start` | `land` | `ground` (Groundhandling-Platz; hieß bis Dezember 2026 in der Anzeige „Übungsgelände“) | `alpin` (Touren, Kletterei, Klettersteige) | `family` (Family Spot: Ausflugsziel mit der Familie)
Frühere Versionen kannten zusätzlich `both` („Start und Landung“) und `exp` („Startplatz
(experimentell)“). Beide Arten gibt es nicht mehr — siehe „Von ‚Start und Landung‘ zu zwei
Punkten“ und „Experimentelle Startplätze“.
`dirs`: mögliche Startrichtungen als Text, durch Komma getrennt — zum Beispiel `N,NO,SO`.
Erlaubt sind die acht Richtungen `N`, `NO`, `O`, `SO`, `S`, `SW`, `W`, `NW`. Gibt es bei
`start`; bei `land`, `ground`, `alpin` und `family` wird das Feld geleert.
`elev`: Höhe über dem Meer in ganzen Metern. Wird nicht von Hand eingetragen, sondern
aus `lat` und `lng` berechnet und beim Speichern mitgeschrieben (siehe „Höhe über dem Meer“).
`info`: freier Text zum Ort — Zufahrt, Gebühren, Besonderheiten und so viele Links, wie du
willst, mitten im Text. Darf leer sein.
`dirs`, `elev` und `info` sind später dazugekommen (siehe „Später dazugekommene Felder“).

Eine frühere Version hatte für den Link eine eigene Spalte `link`. Die gibt es nicht mehr —
Links stehen jetzt mitten im Text in `info`. Wer sie schon angelegt hat, kann sie in Supabase
unter **SQL Editor** wieder loswerden. Nötig ist das nicht — sie stört nicht, wenn sie stehen bleibt:

```sql
alter table places drop column if exists link;
```

Ein Ort braucht **keinen Flug**. Orte, an denen du noch nie warst, gehören ausdrücklich
hier hinein — sie sind auf der Karte gestrichelt statt durchgezogen.

**`gear`** — Ausrüstung
`id, user_id, kind, name, gclass, created_at` · `kind`: `glider` | `harness`
`gclass`: Schirmklasse `A` | `B low` | `B high` | `C` | `D` | `CCC` — nur bei Schirmen,
darf leer sein. Steht bei einem Schirm noch eine Klasse, die es in der Liste nicht mehr
gibt, bleibt sie erhalten, bis du sie selbst umstellst.
Flüge speichern den Namen als Text, nicht die id. Die Klasse hängt am Schirm, nicht am
Flug: einmal eingestellt, gilt sie für jeden Flug mit diesem Schirm.

**`flights`** — Flüge
`id, user_id, flight_date, start_time, kind, start_place, land_place, mins,
dist_km, ascent, asc_m, asc_min, glider, harness, note, reminder, created_at`
`kind`: `hikefly` | `thermik` | `schule` (heißt in der Anzeige **Ausbildung**) |
`siv` | `comp` (Wettkampf) | `gh` (Groundhandling)
`ascent`: `foot` (zu Fuß) | `car` (Auto) | `lift` (Bahn) — leer heißt: nicht erfasst

`dist_km` und `ascent` sind später dazugekommen. Fehlen sie in der Datenbank, lässt das
Flugbuch die beiden Felder von selbst weg (siehe „Später dazugekommene Felder“).

`start_place` und `land_place` verweisen auf `places` mit `on delete restrict`:
Ein Ort, an dem noch Flüge hängen, lässt sich nicht löschen.

### Leere Felder

Beim Eintragen eines Flugs ist **kein Feld Pflicht**. Alles, was leer bleibt, wird als
leerer Wert (`null`) gespeichert; `mins` wird zu `0`. Damit das funktioniert, müssen
`flight_date` und `start_place` in Supabase leere Werte erlauben. Falls beim Speichern
die Meldung erscheint, dass die Datenbank ein Feld noch nicht leer lässt: In Supabase
unter **SQL Editor** einmalig ausführen:

```sql
alter table flights alter column flight_date drop not null;
alter table flights alter column start_place drop not null;
```

Danach lässt sich ein Flug auch halb ausgefüllt speichern.

### Später dazugekommene Felder

Sechs Angaben kamen erst später dazu: die geflogene **Strecke in Kilometern**, die
**Aufstiegsart** (zu Fuß, Auto, Bahn), die **Schirmklasse**, die **Startrichtungen**,
die **Höhe** und die **Infos** an einem Ort. Solange die passenden Spalten in Supabase fehlen, zeigt das Flugbuch unter
der Flugtabelle einen Hinweis und lässt die betroffenen Felder einfach weg — alles andere
funktioniert normal weiter.
Welche Spalten gerade fehlen, zählt dieser Hinweis einzeln auf.
Zum Freischalten in Supabase unter **SQL Editor** einmalig ausführen:

```sql
alter table flights add column if not exists dist_km numeric;
alter table flights add column if not exists ascent text;
alter table gear    add column if not exists gclass text;
alter table places  add column if not exists dirs text;
alter table places  add column if not exists elev numeric;
alter table places  add column if not exists info text;
```

Danach die Seite neu laden. Ohne die Spalte `ascent` erkennt das Flugbuch „zu Fuß“
daran, dass Höhenmeter oder Aufstiegsdauer eingetragen sind.

**Falls die Art „Wettkampf“ beim Speichern abgelehnt wird:** Manche Datenbanken lassen
für `kind` nur eine feste Liste von Werten zu, in der `comp` noch fehlt. Erscheint beim
Speichern die Meldung, die Datenbank kenne „Wettkampf“ noch nicht, dann einmalig:

```sql
alter table flights drop constraint if exists flights_kind_check;
alter table flights add constraint flights_kind_check
  check (kind in ('hikefly','thermik','schule','siv','comp','gh'));
```

Ohne diese Meldung ist nichts zu tun.

**Arten „Alpin“ und „Family Spot“ bei Orten:** Die Datenbank lässt für `places.type` nur
eine feste Liste von Werten zu. Damit Alpin-Orte und Family Spots gespeichert werden können,
müssen `alpin` und `family` darin stehen — einmalig im **SQL Editor** (löscht keine Daten,
es ergänzt nur die Liste der erlaubten Arten):

```sql
alter table places drop constraint if exists places_type_check;
alter table places add constraint places_type_check
  check (type in ('start','land','both','ground','alpin','family'));
```

Fehlt `family` noch, sagt das Flugbuch beim Speichern eines Family Spots, dass die Datenbank
die Art noch nicht kennt — gespeichert wird dann nichts, alles andere läuft normal.

Falls das mit einer Fehlermeldung abbricht, steht vermutlich noch ein alter
„experimenteller“ Startplatz (`exp`) in der Datenbank. Dann die App einmal öffnen — sie
stellt solche Orte von selbst um (siehe „Experimentelle Startplätze“) — und den Block danach
noch einmal ausführen.

### Verbindung zur Datenbank

Beim Öffnen prüft das Flugbuch, welche der später dazugekommenen Spalten es in Supabase
schon gibt. **Als fehlend gilt eine Spalte nur, wenn die Datenbank genau das meldet.** Ein
anderer Fehler — Funkloch am Handy, Anmeldung gerade erneuert — lässt die Felder stehen.
Früher verschwanden dann zum Beispiel Startrichtungen oder Aufstiegsart, obwohl die
Spalten längst da waren.

War die Seite länger zu, erneuert sie beim Öffnen zuerst die Anmeldung. In der Sekunde
danach lehnt Supabase manchmal einzelne Anfragen ab (Fehler `PGRST303`). Das Flugbuch
wartet dann kurz (1,5 Sekunden) und fragt **einmal** neu — beim Prüfen der Spalten und
beim Laden von Orten, Ausrüstung und Flügen.

## Die Startseite

Oben die **Kennzahlenleiste** mit sechs Feldern, in dieser Reihenfolge:

| Feld | zeigt |
| --- | --- |
| Flüge diesen Monat | Anzahl der Flüge im laufenden Monat |
| Flüge dieses Jahr | Anzahl der Flüge im laufenden Jahr |
| Flüge insgesamt | Anzahl aller erfassten Flüge |
| Flugzeit dieses Jahr | Zeit in der Luft im laufenden Jahr |
| Groundhandling dieses Jahr | Groundhandling-Zeit im laufenden Jahr |
| Groundhandling insgesamt | Groundhandling-Zeit über alles |

Groundhandling ist nie ein Flug und zählt darum in keinem der drei Flüge-Felder und
nicht zur Flugzeit — siehe *Festgelegte Regeln*. Flüge **ohne Datum** gehören zu keinem
Monat und zu keinem Jahr; sie zählen nur bei *Flüge insgesamt* mit. Die Beschriftungen
sind verschieden lang und brechen in schmalen Fenstern um; die Zahl sitzt darum immer
unten im Feld, damit alle Zahlen auf einer Linie stehen.

Die Kennzahlen stehen **nur in den Reitern „Flüge“ und „Statistik“**. Am Handy sind sie
kleiner, drei nebeneinander. Im Reiter „Flüge“ zeigt das Handy davon nur **eine Zeile mit
drei Zahlen** — *Flüge dieses Jahr*, *Flüge insgesamt*, *Flugzeit dieses Jahr* —, damit
die Flüge gleich darunter beginnen. Alle sechs stehen am Handy im Reiter „Statistik“.

Darunter **alle Flüge**, sortiert nach Datum und Startzeit, neueste zuerst; Flüge ohne
Datum stehen ganz oben.

**Am PC: eine Tabelle**, eine Zeile pro Flug. Damit sie kompakt bleibt, stehen
zusammengehörende Angaben **übereinander** in einer Zelle (oben die wichtigere, darunter
kleiner und grau die zweite):

| Spalte | oben | darunter |
| --- | --- | --- |
| Datum | Datum | Startzeit |
| Art | Art des Flugs | — |
| Strecke | Startplatz | Landeplatz, mit `↳` davor |
| Flug | Flugdauer | Flugstrecke in km |
| Aufstieg | Symbol: zu Fuß, Auto oder Bahn | bei „zu Fuß“ Höhenmeter und Dauer |
| Ausrüstung | Schirm, dahinter die Schirmklasse | Gurtzeug |
| Notiz | Knopf für den Kommentar | roter Knopf für den Reminder |

Fehlt eine Angabe, bleibt die Zelle leer. Lange Namen bei der Ausrüstung werden
abgeschnitten — der ganze Name steht im Fenster, das ein Klick auf die Zeile öffnet.

Die **Liste rollt in sich selbst**: Sie bekommt genau die Höhe, die unter den Kennzahlen
noch auf den Schirm passt. Beim Blättern bleiben darum die Zahlen oben und die
Spaltenüberschriften stehen, egal wie viele Flüge drinstehen. Auf sehr flachen Fenstern
behält die Liste mindestens 260 Pixel Höhe — dort rollt dann auch die Seite selbst noch ein Stück.

**Am Handy: Kärtchen** statt der breiten Tabelle, eins pro Flug, und die Liste läuft
einfach mit der Seite. Auf jedem Kärtchen steht:

- oben klein Datum und Startzeit, rechts die Marken **Notiz** (grau) und **Reminder** (rosa),
  wenn dazu etwas geschrieben ist,
- groß die Art des Flugs und rechts die Flugdauer,
- die Strecke: Startplatz → Landeplatz (bei Groundhandling nur der Ort),
- klein darunter das Aufstiegs-Symbol (bei „zu Fuß“ mit Höhenmetern und Dauer), die
  Kilometer und der Schirm mit Klasse.

Fehlt eine Angabe, fällt sie einfach weg. Ein Tipp aufs Kärtchen öffnet das Fenster mit
allen Angaben. Welche Ansicht zu sehen ist, entscheidet allein die Breite des Bildschirms
(bis 640 Pixel: Kärtchen).

Die **Schirmklasse** wird nicht pro Flug eingetragen, sondern einmal beim Schirm im
Reiter „Ausrüstung“. In der Flugtabelle steht sie als kleines Kürzel hinter dem
Schirmnamen und lässt sich dort nicht ändern.

### Flug eintragen und ändern

Oben rechts über den Flügen sitzt der Knopf **„+ Flug eintragen“**. Er öffnet ein
**Formular**, in dem alle Angaben mit Beschriftung untereinander stehen — am Handy über den
ganzen Bildschirm, *Speichern* bleibt dabei immer unten zu sehen. Die Felder:

Datum (vorausgefüllt mit heute) und Startzeit · Art · Startplatz · Landeplatz ·
Flugdauer und Strecke in km · Aufstieg · bei „zu Fuß“ Höhenmeter und
Aufstiegsdauer · Schirm · Gurtzeug · **Kommentar** · **Reminder** (mit rosa Rand).

**Flugdauer und Aufstiegsdauer** werden in zwei Zahlenfelder getippt: **Std** und **Min**
(früher war es ein Uhrzeit-Feld, das je nach Handy „12:34 AM“ zeigte). Wer lieber nur
Minuten tippt, schreibt sie ins Feld *Min* — 90 Minuten werden zu 1:30 h.

Bei **Groundhandling** heißt das Ortsfeld „Ort“ und der Landeplatz fällt weg. Bei Auto
oder Bahn verschwinden Höhenmeter und Aufstiegsdauer. Kein Feld ist Pflicht. Ein ganz
leeres Formular wird nicht gespeichert („Noch nichts eingetragen.“).

**Einen bestehenden Flug änderst du über den Flug selbst:** ein Klick auf die Zeile (am
Handy aufs Kärtchen) öffnet das Fenster mit allen Angaben, dort öffnet *Bearbeiten*
dasselbe Formular mit den Angaben dieses Flugs. Gelöscht wird ein Flug im Fenster über
*Löschen*, wie bisher mit Rückfrage.

Wer im Formular etwas eingetippt hat und dann *Abbrechen*, das × oder die Esc-Taste
drückt oder daneben klickt, wird gefragt, ob die Änderungen verworfen werden sollen.

Früher war die Tabelle selbst das Eingabeformular (das Plus legte eine leere Zeile an,
*Bearbeiten* machte alle Zellen zu Eingabefeldern). Das gibt es seit Dezember 2026 nicht
mehr, weil es am Handy kaum zu bedienen war.

In der Spalte **Notiz** der Tabelle ganz rechts stehen zwei kleine Knöpfe nebeneinander:
das **Notizblatt** für den Kommentar (in der Datenbank die Spalte `note`) und die rosa
**Glocke** für den Reminder. Blass mit gestricheltem Rand heißt leer, kräftig und gefüllt
heißt: da steht schon etwas drin. Fährt man mit der Maus darüber, steht der Anfang des
Textes da. Ein Klick darauf öffnet ein kleines Textfenster; der Text wird sofort gespeichert.

Der Reiter **Reminder** ist das Tagebuch: dort stehen alle Kommentare und Reminder
untereinander, jeweils mit Datum, Uhrzeit und Strecke darüber, neueste zuerst.

## Der Reiter „Orte“

Der Ortsteil ist die **Sammlung aller Plätze** — die geflogenen und die, die noch auf der
Liste stehen. Er steht darum gleich hinter „Flüge“.

Beim Öffnen ist **die Karte** zu sehen, über die ganze Breite — ohne Kennzahlenleiste
oben. Ganz oben in der Karte-Kachel steht der Umschalter **Karte | Liste** mit der Anzahl
der gerade sichtbaren Orte („7 Orte“), darunter die Filterleiste, unter der Karte die
Legende (am Handy stattdessen ein „?“ in der Karte). Was zu einem
Ort gespeichert ist, zeigt ein **Klick auf den Punkt** (siehe „Auf einen Ort klicken“).
Nur solange ein Ort angelegt oder bearbeitet wird, rückt **rechts das Formular** neben die
Karte; danach ist die Karte wieder allein.

Es gibt **genau eine Ansicht**: die Topo-Karte mit Höhenlinien und Geländeschattierung,
**in Grau**. Einen Umschalter braucht es dafür nicht mehr. Wer will, legt Hangneigung oder
Hangausrichtung als Farbe darüber (siehe „Gelände: Hangneigung und Hangausrichtung“).

Höhenlinien, Schummerung, Wege, Straßen und alle Beschriftungen bleiben vollständig
erhalten — nur die bunten Wald-, Fels- und Wasserflächen treten zurück. Dadurch sind die
Ortspunkte die einzigen Farbflecken auf der Karte und stechen sofort ins Auge.

Technisch ist das **keine eigene Karte**: Es werden dieselben Kacheln geladen wie in Farbe,
die Farbe wird erst beim Anzeigen im Browser herausgerechnet. Das kostet keine zusätzlichen
Abrufe beim Kartendienst, und die Ortspunkte darüber behalten ihre Farbe, weil die
Entfärbung nur auf den Kartenbildern liegt.

Gezoomt wird mit dem **Scrollrad**, sobald die Maus über der Karte ist — oder mit den
Knöpfen + und −. Kacheln gibt es bis Zoomstufe 17; eine Stufe näher geht trotzdem, dann
wird die letzte Kachel vergrössert. Das ist etwas unschärfer, hilft aber beim genauen
Setzen eines Punktes.

**Die Karte füllt den Bildschirm nach unten aus.** Am PC reicht sie bis knapp über die
Legende, am Handy bis an die Reiter-Leiste; die Legende steht am Handy darunter und ist mit
einem kleinen Wisch nach oben zu sehen. Die Höhe wird bei jedem Öffnen, beim Drehen des
Handys, beim Auf- und Zuklappen des Filters und bei der rosa Hinweiszeile neu gerechnet.

Am Handy fehlen die Knöpfe **+ und −**: Gezoomt wird dort mit zwei Fingern. Der
Quellenhinweis unten rechts ist am Handy kleiner.

**Wo die Karte beim Öffnen steht:**

- **Hast du sie schon einmal verschoben oder gezoomt, steht sie wieder genau dort** — auch
  nach dem Neuladen oder am nächsten Tag. Gemerkt wird das im Browser, also je Gerät.
- **Sonst zeigt sie dein Heimatgebiet:** die Gegend, in der die meisten Orte und Flüge
  liegen — alle Orte im Umkreis von **20 km** um den dichtesten Punkt (Orte mit vielen Flügen
  zählen mehr). Einzelne weit entfernte Orte, etwa aus dem Urlaub, ziehen die Karte dadurch
  nicht mehr weit hinaus.

Danach ändert den Ausschnitt nur noch, wer es selbst verlangt:

- der **Knopf mit der Kartennadel** (unten rechts, unter Zoom und Vollbild) holt alle gerade
  sichtbaren Orte ins Bild — auch die weit entfernten.

**Filtern und Suchen verändern den Ausschnitt nicht.** Es verschwinden nur die Punkte, die
nicht mehr passen; Zoom und Mitte bleiben stehen. Liegen die Treffer außerhalb des Bildes,
holt sie der Knopf mit der Kartennadel herbei.

### Die Art des Orts

Ein Ort ist **Startplatz**, **Landeplatz**, **Groundhandling** (Platz fürs Groundhandling; hieß früher „Übungsgelände“),
**Alpin** oder **Family Spot**. Mehr Arten gibt es nicht.

**Alpin** ist für Orte ohne Fliegen — Hochtouren, Kletterei, Klettersteige. Ein Alpin-Ort
steht in der Karte als blitzblauer HMS-Karabiner statt als Punkt, ist immer blitzblau (nie
gestrichelt für „noch kein Flug“), hat keine Startrichtungen und erscheint bei
keinem Flug in der Auswahl von Start- oder Landeplatz — auch nicht beim Groundhandling.
Im Filter über der Karte lässt er sich mit „Alpin“ ein- und ausblenden; beim Öffnen ist er aus.

**Family Spot** ist ein Ausflugsziel mit der Familie — Badesee, Spielplatz, Hütte und
Ähnliches. Er verhält sich wie ein Alpin-Ort, nur mit eigenem Zeichen: ein **violettes Herz**
statt eines Punkts, immer violett (nie gestrichelt), keine Startrichtungen, und
bei keinem Flug in der Auswahl — auch nicht beim Groundhandling. Im Filter heißt der Knopf
„Family“; beim Öffnen ist er aus. Damit er gespeichert werden kann, muss die Datenbank die Art kennen (SQL siehe
„Später dazugekommene Felder“).

Wer an einem Platz startet *und* landet, legt dafür **zwei Punkte** an — einen Startplatz
oben und einen Landeplatz unten. Das ist genauer als ein gemeinsamer Punkt: In der Karte
steht jeder Punkt da, wo er wirklich ist, und in den Auswahllisten beim Flug erscheint
jeweils nur, was dort auch passt.

#### Von „Start und Landung“ zu zwei Punkten

Früher gab es zusätzlich die Art **„Start und Landung“** (`both` in der Datenbank). Sie ist
weggefallen. Stehen noch Orte dieser Art in der Datenbank, stellt das Flugbuch sie **beim
Laden von selbst um** — einmalig, ohne Nachfrage:

- Der Ort ist im Flugbuch **nur als Landung** eingetragen → er wird **Landeplatz**
  (Startrichtungen werden dabei geleert, ein Landeplatz hat keine).
- **Sonst** → er wird **Startplatz**. Das gilt auch für Orte, an denen noch kein Flug steht.
- Der Ort ist bei Flügen **als Start und als Landung** eingetragen → er bleibt als
  **Startplatz** stehen, und rund **60 Meter südöstlich** entsteht ein neuer **Landeplatz**
  mit dem Namen „*Name* Landeplatz“. Alle Landungen zeigen danach auf diesen neuen Punkt,
  die Starts bleiben beim alten. Der Infotext wird auf den neuen Punkt mitkopiert, die Höhe
  holt er sich selbst.

Danach steht kurz eine Meldung wie „3 Orte von ‚Start und Landung‘ umgestellt · 1 neuer
Landeplatz.“ Den neuen Landeplatz danach bitte einmal ansehen: Name und Stelle lassen sich
wie bei jedem anderen Ort über *Bearbeiten* richtigstellen.

Ist nichts umzustellen, passiert nichts. Die Umstellung läuft bei jedem Laden mit und greift
darum auch dann noch, wenn später einmal eine **alte Sicherung** wiederhergestellt wird, in
der die alte Art noch vorkommt.

#### Experimentelle Startplätze

Eine Zeit lang gab es die Art **„Startplatz (experimentell)“** (`exp` in der Datenbank), in
Neongrün. Sie ist wieder weggefallen. Stehen noch Orte dieser Art in der Datenbank, werden
sie **beim Laden von selbst zu normalen Startplätzen** — Name, Stelle, Höhe, Richtungen,
Infos und Flüge bleiben dabei, wie sie sind. Kurz steht eine Meldung wie „2 experimentelle
Orte zu Startplatz umgestellt.“ Wie oben greift das auch nach dem Wiederherstellen einer
alten Sicherung.

### Die Farbe der Punkte

**Eine Regel für alle Orte** (seit Dezember 2026): Die **Farbe sagt nur die Art**, und
**gestrichelt heißt „noch kein Flug“**.

| Zeichen | heißt |
| --- | --- |
| **Rosa** (mit Fächer, wenn Richtungen eingetragen sind) | Startplatz |
| **Blau** | Landeplatz |
| **Grün** | Groundhandling-Platz |
| **Blitzblau, Karabiner** | Alpin-Ort — nie gestrichelt, weil dort nicht geflogen wird |
| **Violett, Herz** | Family Spot — nie gestrichelt, weil dort nicht geflogen wird |
| **gestrichelt** (in der Farbe der Art) | an diesem Start-, Lande- oder Groundhandling-Platz steht **noch kein Flug** |

Sobald der erste Flug an einem Ort eingetragen ist, wird sein Zeichen von selbst
durchgezogen; die Farbe bleibt. Ob geflogen oder nicht, hängt damit nicht an der Farbe —
auch für Menschen mit Rot-Grün-Schwäche eindeutig.

Früher galt eine andere Regel: Start- und Groundhandling-Plätze ohne Flug waren **orange**,
Landeplätze ohne Flug **hellgrün**. Beides gibt es nicht mehr.

Die **Legende** erklärt genau diese sechs Zeichen. Am PC steht sie in einer Zeile unter der
Karte. Am Handy fehlt sie dort; stattdessen sitzt unten links in der Karte ein kleiner
**„?“-Knopf**, der sie als Feld aufklappt (× schließt es wieder).

### Tippflächen und Gruppen

Jedes Ortszeichen sitzt in einem unsichtbaren, größeren Kasten, der den Klick annimmt —
am PC 34, am Handy 44 Bildpunkte groß. Am Handy sind die Zeichen selbst außerdem etwas
größer. So trifft auch ein Finger den Ort, ohne genau zielen zu müssen.

**Weit herausgezoomt** (unter Zoomstufe 11, also mehr als ein Tal im Bild) würden sich nahe
Orte überdecken. Dann werden sie zu einem **dunklen Kreis mit ihrer Anzahl** zusammengefasst;
ein Klick darauf zoomt so weit hinein, dass sie einzeln zu sehen sind. Wer mit der Maus
darauf zeigt, sieht die Namen. Der Ort mit offenem Infofeld wird nie zusammengefasst.

### Das Symbol der Startplätze

Ein **Startplatz zeigt seine möglichen Startrichtungen gleich auf der Karte** — man sieht
also schon beim Hinschauen, ob ein Platz zum heutigen Wind passt, ohne ihn erst anzuklicken.

Rund um den Punkt steht dafür je ein **Tortenstück** für jede Richtung, bei der sich hier
starten lässt. Gezeichnet wird wie die Windrose im Formular: **Norden oben, Osten rechts.**
Nebeneinanderliegende Richtungen ergeben zusammen einen Fächer — aus *N, NO, O* wird also
ein Viertelkranz von oben nach rechts. Richtungen, bei denen nicht gestartet werden kann,
werden gar nicht gezeichnet.

**Unverändert bleiben:** Landeplätze, Groundhandling-Plätze und Startplätze, bei denen noch keine
Richtung eingetragen ist. Sie sind weiter der schlichte Punkt. Alpin-Orte haben ihren
Karabiner, Family Spots ihr Herz. Für Farbe und Strichart gilt dieselbe Regel wie überall:
Die Farbe sagt die Art des Orts, gestrichelt heißt „noch kein Flug“ (siehe „Die Farbe der
Punkte“) — das gilt für das Symbol genauso wie für den Punkt.

### Auf einen Ort klicken

Ein **Klick auf einen Punkt** öffnet sein **Infofeld** in der Karte: Name, Art, Höhe, wie
viele Flüge daran hängen, die Startrichtungen und der gespeicherte Text mit seinen
anklickbaren Links. Jeder Link öffnet sich in einem neuen Fenster.

Unter Name und Startrichtungen stehen drei **Abkürzungen**:

- **Hinfahren** — öffnet Google Maps mit der Route zu diesem Ort (am Handy meist gleich in
  der App).
- **Wetter** — öffnet Windy genau an diesem Ort (Wind, Böen, Wolken).
- **Flug hier** — öffnet das Formular „Neuer Flug“, in dem dieser Ort schon eingetragen ist:
  ein Startplatz als Startplatz, ein Landeplatz als Landeplatz, ein Groundhandling-Platz mit
  der Art „Groundhandling“. Bei Alpin-Orten und Family Spots fehlt dieser Knopf.

**Am Handy** liegt das Infofeld als **Blatt am unteren Kartenrand** über die ganze Breite.
Zuerst ist es klein: Name, Art, die drei Abkürzungen und die Knöpfe unten. Ein Tipp auf
**„Infos und Koordinaten ▾“** — oder ein Wisch am Griff oben nach oben — zeigt alles. Ein
Wisch nach unten macht es wieder klein, ein zweiter schließt es. Die obere Kartenhälfte
bleibt frei; ein Tipp dorthin schließt das Blatt ebenfalls.

Ganz unten sitzen drei Knöpfe:

- **Bearbeiten** — öffnet rechts das Formular mit allen Angaben. Von dort aus lässt sich der
  Ort umbenennen, seine Art und den Text ändern, und ein **Klick in die Karte verschiebt
  ihn** an eine neue Stelle.
- **Schließen** — das Feld geht zu. Das tut auch ein Klick irgendwo in die Karte oder Escape.
- **Löschen** — rechts im Feld. Nur, wenn keine Flüge mehr an dem Ort hängen, und immer
  mit Rückfrage.

Unten im Infofeld stehen die **Koordinaten** mit einem kleinen **Kopier-Knopf** daneben. Ein
Klick legt sie als `46.43454, 11.85043` in die Zwischenablage — in dieser Form versteht sie
Google Maps, Komoot und fast jede Karten-App direkt. Der Knopf zeigt kurz ein grünes Häkchen,
und eine Meldung bestätigt, was kopiert wurde. Im Vollbild funktioniert er genauso.

- **Neu anlegen:** „Ort hinzufügen“ (Knopf oben rechts in der Karte), dann in die Karte klicken, Name und Art eintragen, speichern.
  Am PC geht das Formular sofort rechts auf, damit sich die Stelle auch über die Koordinaten eintragen lässt.
  **Am Handy** erscheint stattdessen ein rosa **Fadenkreuz in der Kartenmitte** und unten eine
  Leiste „Karte schieben, bis das Kreuz auf dem Platz sitzt“ mit dem Knopf **Hier setzen** — man
  schiebt also die Karte unter das Kreuz, statt mit dem Finger zu zielen. Ein Tipp in die Karte
  setzt den Punkt weiterhin auch direkt. Danach kommt das Formular als **Blatt von unten**
  herein und deckt nur die untere Bildschirmhälfte ab; die Karte rückt den neuen Punkt in den
  freien Teil darüber, wo er sich weiter ziehen lässt. *Ort speichern* und *Abbrechen* bleiben
  unten im Blatt immer zu sehen. Beim *Bearbeiten* eines Orts kommt das Blatt genauso.
  Die rosa Hinweiszeile unter der Karte gibt es am Handy nicht.
- **Ändern:** *Bearbeiten* im Infofeld. Solange du bearbeitest,
  ist der Ort in der Karte gestrichelt eingekreist. *Änderungen speichern* übernimmt alles,
  *Abbrechen* verwirft es.
- **Löschen:** *Löschen* im Infofeld — nur, wenn keine Flüge mehr an dem Ort hängen, und
  immer mit Rückfrage.

### Die Stelle setzen: ziehen, klicken oder eintippen

Drei Wege führen zum selben Ergebnis, während ein Ort angelegt oder bearbeitet wird:

Unter der Karte erscheint dabei eine rosa Zeile, die sagt, was gerade dran ist; wenn nichts
angelegt oder verschoben wird, steht dort nichts.

- **Ziehen** — den gestrichelten Punkt in der Karte anfassen und an die neue Stelle ziehen.
  Das ist der bequemste Weg für kleine Korrekturen.
- **Klicken** — irgendwo in die Karte klicken setzt den Punkt dorthin.
- **Eintippen** — ins Feld *Koordinaten* schreiben oder hineinkopieren, etwa
  `46.50000, 11.35000` aus einer Karten-App. Komma oder Leerzeichen als Trenner, Dezimalpunkt
  oder Dezimalkomma — beides geht. Enter übernimmt, und die Karte springt hin. Das ist der
  Weg für Orte, an denen du noch nie warst und die du aus einer fremden Quelle übernimmst.

### Nicht gespeicherte Änderungen

Wer am Formular etwas ändert und dann woanders hinklickt — auf *Bearbeiten* bei einem anderen Ort,
auf „Ort hinzufügen“ oder auf *Abbrechen* —, bekommt eine **Rückfrage**, bevor die Eingaben
verloren gehen. Erst *Ja, verwerfen* wirft sie weg.

### Infos und Links

Zu jedem Ort gibt es **ein einziges Textfeld** für alles, was du dir merken willst: Zufahrt,
Parkplatz, Gebühren, Besonderheiten — und mittendrin so viele Links, wie du magst.

Adressen im Text werden beim Anzeigen **von selbst erkannt und anklickbar**, ohne dass du
etwas markieren musst. Erkannt wird alles, was mit `http://`, `https://` oder `www.` anfängt,
dazu `youtube.com/…` und `youtu.be/…` auch ohne Vorsatz. Ein Punkt oder Komma direkt hinter
der Adresse gehört zum Satz und nicht mehr zum Link. Angeklickt öffnet sich der Link in einem
neuen Fenster; angezeigt wird er gekürzt (ohne `https://`) mit einem kleinen ↗ dahinter.

Der Text steht im Infofeld am Kartenpunkt.

Fehlt die Spalte `info` in der Datenbank noch, steht das Feld gar nicht da und an seiner
Stelle ein Hinweis — alles andere funktioniert unverändert weiter. Eine zweite Spalte braucht
es dafür nicht; die frühere Spalte `link` wird nirgends mehr verwendet.

### Filter: Welcher Startplatz geht morgen?

Der Filter ist für eine Frage gemacht: **Morgen kommt der Wind aus West — wo kann ich
starten?**

Er steht als **Leiste oben über der Karte** — dort, wo in den anderen Reitern die Kennzahlen
stehen. Die Karte darunter nimmt den restlichen Platz ein. Die Leiste gehört zum
Vollbild-Bereich: **im Vollbild bleibt sie oben stehen** und lässt sich genauso bedienen.

Von links nach rechts:

- **Wind kommt aus** — acht Knöpfe, N bis NW. Tipp an, woher der Wind kommt, zum Beispiel
  **W**: Dann bleiben nur die **Startplätze** stehen, an denen bei West gestartet werden
  kann. Mehrere Richtungen heißen „oder“: **SW und W** zeigt jeden Platz, der bei mindestens
  einer der beiden geht. Nochmal antippen nimmt eine Richtung wieder weg. Landeplätze,
  Groundhandling-Plätze, Alpin-Orte und Family Spots haben keine Startrichtung und fallen heraus, sobald hier etwas gewählt ist.
- **Neu oder geflogen** — *Alle* · *Neue* (noch kein Flug im Flugbuch) · *Geflogen* (schon
  mindestens ein Flug dort). *W* + *Neue* heißt also: „neue Startplätze, die bei Westwind
  gehen“.
- **Zeigen** — *Start*, *Landung*, *Groundhandling*, *Alpin*, *Family*: welche Arten von Orten zu sehen sind.
  **Beim Öffnen sind nur die Orte zum Fliegen an** (*Start*, *Landung*, *Groundhandling*); *Alpin* und
  *Family* sind aus und werden erst mit einem Klick eingeblendet. Das gilt als Grundzustand —
  die Filterzeile meldet dann nichts als „eingestellt“, und *Zurücksetzen* kehrt genau dahin
  zurück. Wer einen Ort einer ausgeblendeten Art speichert (etwa einen neuen Family Spot),
  dem wird diese Art von selbst eingeblendet, damit der Ort nicht verschwindet. Sonst gilt: ein Klick blendet eine Art aus, ein zweiter wieder ein.
- **Ort suchen** — schon beim ersten Buchstaben klappt unter dem Feld eine **Liste mit
  passenden Orten** auf, wie man es von vielen Webseiten kennt. Bei „S“ stehen oben die Orte,
  deren Name mit S beginnt, danach die, bei denen ein späteres Wort mit S beginnt („Monte
  Stivo“). Ab zwei Buchstaben kommen Orte dazu, in deren Namen das Getippte irgendwo steht,
  ab drei auch Treffer im **Infotext** („seilbahn“) — die sind als solche gekennzeichnet.
  Jeder Eintrag zeigt Farbpunkt, Art und Höhe. Ein Klick (oder Pfeiltasten und Enter)
  **schiebt die Karte auf den Ort und öffnet sein Infofeld**. Die Suche blendet selbst keine
  Punkte aus; vorgeschlagen wird, was der übrige Filter gerade zeigt. Findet sie nichts,
  weil der Filter Orte ausblendet, sagt die Liste das.
- **Höhe (m)** — ab / bis. Orte, deren Höhe noch nicht bekannt ist, fallen dabei heraus;
  ein kurzer Satz unter der Leiste sagt, wie viele das sind.
- Ganz rechts **Zurücksetzen** (zurück zum Grundzustand: alle Orte zum Fliegen sichtbar,
  Alpin und Family aus).

Die Leiste steht **immer in einer einzigen Zeile** — egal, was eingestellt ist. Reicht die
Breite der Karte dafür nicht (Handy, schmales Fenster oder wenn rechts das Formular offen
ist), klappt sie stattdessen zu einer Zeile **Filter** zusammen, die sich auf Tipp öffnet.
Entscheidend ist dabei die Breite der Karte, nicht die des Bildschirms.

**Filtern verändert den Kartenausschnitt nicht** — es verschwinden nur die Punkte, die nicht
passen. Wer die Treffer sehen will, nimmt den Knopf mit der Kartennadel unten rechts in der Karte. Gespeichert wird der Filter
nicht; beim nächsten Laden der Seite sind wieder alle Orte da.

Zugeklappt (etwa auf dem **Handy**) zeigt die Leiste nur die Zeile **Filter**. Ein Tipp
darauf klappt sie auf und wieder zu. Aufgeklappt liegt der Filter als **Feld über der
Karte**, statt sie nach unten aus dem Bild zu schieben. Unten im Feld stehen *Zurücksetzen*
und ein großer Knopf **„7 Orte zeigen“** — die Zahl sagt gleich, wie viele Orte zum Filter
passen („Kein Ort passt“, wenn keiner); ein Tipp darauf schließt den Filter. Ist etwas eingestellt, steht in der Zeile kurz, was
gilt — etwa „W · neu“. Ein Ort aus der Suchliste klappt die Leiste wieder zu, damit die
Karte frei ist.

**Ort hinzufügen** sitzt als Knopf **oben rechts in der Karte**. Solange ein Ort gesetzt
wird, ist er rot und heißt *Abbrechen*. Am Handy ist er ein **runder rosa Knopf mit +**
(beim Setzen ein dunkler mit ×), damit er weniger Karte verdeckt. Im Vollbild beendet er das Vollbild, weil das
Formular neben der Karte steht.

Die **Legende unter der Karte** erklärt nur die Zeichen; gefiltert wird in der Leiste.

### Karte oder Liste

Oben in der Kachel schaltet **Karte | Liste** um. Die **Liste** steht an der Stelle der Karte,
gleich hoch, und zeigt dieselben Orte — **der Filter gilt auch hier**. Jede Zeile hat das
Kartenzeichen des Orts, den Namen und darunter Art, Höhe, Anzahl Flüge und Startrichtungen.

Sortiert wird oben nach **Name** (Grundeinstellung), **Flüge** (meiste zuerst, die Zahl
steht rechts), **Höhe** (höchste zuerst) oder **Entfernung** (nächste zuerst, die Kilometer
stehen rechts, Luftlinie). Für „Entfernung“ fragt der Browser einmal nach deinem Standort;
er wird nur dafür verwendet und nirgends gespeichert. Ohne Erlaubnis bleibt die bisherige
Sortierung, und eine Meldung sagt warum.

Ein Tipp auf einen Ort schaltet zur Karte, schiebt sie dorthin und öffnet sein Infofeld.
Solange ein Ort angelegt oder bearbeitet wird, lässt sich nicht zur Liste wechseln. Beim
Neuladen steht wieder die Karte da.

### Vollbild

Unten rechts unter den Zoomknöpfen sitzt der **Vollbildknopf**. Er legt die Karte über den ganzen
Bildschirm; derselbe Knopf bringt sie wieder zurück, ebenso Escape. Auch im Vollbild öffnet
ein Klick auf einen Ort sein Infofeld, und ein Klick irgendwo in die Karte schließt es
wieder. Die **Filterleiste** bleibt im Vollbild oben stehen.

Auf dem **Handy** gehört im Vollbild **der ganze Bildschirm der Karte**: Die Filterleiste
schwebt dort nur als kleiner Knopf **Filter** oben rechts über der Karte und klappt beim
Antippen als Feld auf; *Ort hinzufügen* ist im Vollbild ausgeblendet. Die Seite dahinter
rollt nicht mit, und die Höhe passt sich an, wenn die Adressleiste des Browsers ein- oder
ausfährt. *Löschen* im Infofeld beendet das Vollbild, weil die Rückfrage außerhalb der
Karte steht. *Bearbeiten* beendet das Vollbild, weil das Formular neben der Karte steht.

Kann ein Browser kein Vollbild für einen einzelnen Ausschnitt (ältere iPhones), wird die
Karte stattdessen über die ganze Seite gelegt — das sieht gleich aus und kann dasselbe.

### Gelände: Hangneigung und Hangausrichtung

Unten rechts unter der Kartennadel sitzen **zwei Knöpfe**: oben der **Kompass** für die
Ausrichtung, darunter der **Hang mit Winkel** für die Neigung. Ein Klick schaltet die
Schicht ein — der Knopf wird rosa, und **ganz oben in der Karte**, rechts neben den
Zoomknöpfen, erscheint nur ihre Legende, ganz klein, ohne Überschrift und ohne Kasten direkt
auf der Karte (ein weißer Rand um die Schrift hält sie lesbar) (die Windrose ist nur mit N, O, S und W beschriftet). Ein zweiter
Klick auf denselben Knopf schaltet die Schicht wieder aus. Weil es am Handy kein
Darüberfahren mit der Maus gibt, sagt nach jedem Klick eine kurze Meldung unten, was
passiert ist („Hangneigung eingeblendet.“) — ist die Karte zu weit weg, mit dem Hinweis,
näher heranzuzoomen.
**Beide Schichten können gleichzeitig an sein**; dann stehen die beiden Legenden
nebeneinander, und die Ausrichtung scheint unter der Neigung durch. Beim Öffnen der Seite
ist beides aus.

**Neigung** färbt die Hänge nach Steilheit, in **5°-Schritten** und drei Farbfamilien. Bei
30° und bei 45° wechselt die Familie; ab 40° steht Rot als Warnfarbe:

| Neigung | Farbe | |
|---|---|---|
| unter 10° | keine | |
| 10–15° | Sand, sehr hell | ruhig |
| 15–20° | Sand, hell | ruhig |
| 20–25° | Sand | ruhig |
| 25–30° | Sand, dunkel | ruhig |
| 30–35° | Gelb | steil |
| 35–40° | Orange | steil |
| 40–45° | **Rot** | Warnung |
| 45–50° | Violett, hell | extrem |
| 50–55° | Violett | extrem |
| 55–60° | Violett, dunkel | extrem |
| über 60° | Violett, sehr dunkel | extrem |

Die Sandtöne bedecken große Flächen und sind darum durchsichtiger, damit Höhenlinien und
Namen lesbar bleiben.

**Ausrichtung** färbt jeden Hang nach der Himmelsrichtung, in die er schaut — also bergab.
Es sind dieselben acht Richtungen wie in der Windrose (N, NO, O, SO, S, SW, W, NW). Die
Farben sind wie bei gängigen Touren-Apps: **Norden blau, Osten weiß, Süden orange, Westen
schwarz**, dazwischen die Übergänge (NO hellblau, SO lachsfarben, SW dunkelbraun,
NW dunkelblau). Die Legende ist eine kleine Windrose in diesen Farben. Fast flache Stellen (unter 5°) bleiben ohne
Farbe, weil sie in keine Richtung schauen.

Die Farben sind **durchsichtig** und liegen über der grauen Karte; die Ortspunkte
bleiben obendrauf. Die Neigung ist kräftiger, die
Ausrichtung durchsichtiger (sie färbt fast alles). Sie erscheinen erst **ab Zoomstufe 11** — weiter draußen wären die Hänge
so stark geglättet, dass fast alles flach aussähe. Ist man weiter weg, steht in der
Legende „Näher zoomen“.

**Woher die Farben kommen.** Fertige Kacheln mit Neigung und Ausrichtung gibt es nicht
frei. Der Browser rechnet sie darum selbst aus den freien **Terrain Tiles** auf Amazon
(`elevation-tiles-prod`): Jeder Bildpunkt dieser Kacheln ist eine Höhe, und aus dem
Unterschied zu den Nachbarpunkten ergibt sich, wie steil der Hang ist und wohin er schaut.
Die Höhenkacheln gibt es bis Zoomstufe 15; näher wird die letzte Kachel vergrössert.

**Wie genau das ist.** Die Messdaten hinter den Kacheln haben in Südtirol, Italien, Bayern
und der Schweiz etwa **30 m Abstand** (EU-DEM), in Österreich etwa **10 m**. Ganze Hänge,
Flanken und Grate sind gut zu erkennen; kleine Geländekanten, eine kurze Startrampe oder ein
Absatz von 20 m fehlen. Weit herausgezoomt wirkt alles etwas flacher, weil dann mehrere
Messpunkte zu einem Bildpunkt zusammenfallen. Zum Vergleich: Alpenverein aktiv rechnet mit
10 m (in Italien mit dem Datensatz TINITALY).

Ist der Höhendienst nicht erreichbar, bleibt die Karte an diesen Stellen einfach grau.

### Startrichtungen — die Windrose

Sobald die Art **Startplatz** gewählt ist, erscheint im Formular
eine **Windrose mit acht Feldern** (N, NO, O, SO, S, SW, W, NW, im Uhrzeigersinn ab Norden
oben). Jedes angetippte Feld heißt: bei diesem Wind lässt sich hier starten. Nochmal
antippen nimmt die Richtung wieder weg, mehrere gleichzeitig sind der Normalfall. Unter der
Windrose steht die aktuelle Auswahl noch einmal als Text. Gespeichert wird sie zusammen mit
dem Ort über *Ort speichern* beziehungsweise *Änderungen speichern*.

Die gewählten Richtungen stehen danach im Kartensymbol, im Kästchen, das
beim Zeigen auf den Punkt in der Karte aufgeht, und im Infofeld des Orts. Über dieselbe
Windrose lässt sich im Filter suchen, wo bei einer bestimmten Richtung gestartet werden kann. Wird ein Ort auf **Landeplatz**,
**Groundhandling** oder **Alpin** umgestellt, verschwindet die Windrose und die Richtungen werden beim
Speichern geleert — dort gibt es keine Startrichtung.

Fehlt die Spalte `dirs` in der Datenbank noch, steht an der Stelle der Windrose ein Hinweis,
und alles andere funktioniert unverändert weiter.

Flüge merken sich den Ort über seine `id`, nicht über den Namen. Ein umbenannter oder
verschobener Ort ändert sich deshalb sofort überall mit, auch in alten Flügen — es geht
nichts verloren und nichts muss nachgetragen werden.

Wird die **Art** so geändert, dass sie nicht mehr zu vorhandenen Flügen passt (etwa ein
Startplatz, der nur noch Landeplatz sein soll, obwohl er in Flügen als Start steht), kommt
eine Rückfrage. Sagst du ja, bleiben die alten Flüge unverändert; der Ort steht dort weiter
drin und ist nur bei neuen Flügen an dieser Stelle nicht mehr in der Auswahl.

### Höhe über dem Meer

Jeder Ort hat eine **Höhe über dem Meer**. Sie wird nicht eingetippt, sondern aus den
Koordinaten berechnet und in der Spalte `elev` der Tabelle `places` gespeichert — zusammen
mit Name, Art und Koordinaten. Sie steht damit auch in der Sicherung und im JSON-Export.

- Im **Kästchen am Kartenpunkt** steht sie hinter der Art des Orts.
- Beim **Anlegen und Bearbeiten** steht unter den Koordinaten „Höhe: etwa 1.412 m über dem
  Meer.“ — sie ändert sich sofort mit, wenn der Ort in der Karte verschoben wird.

Wann sie geschrieben wird:

- **Neuer Ort:** beim Speichern, passend zur angeklickten Stelle.
- **Verschobener Ort:** beim Speichern neu berechnet, passend zur neuen Stelle.
- **Nur umbenannt oder Art geändert:** die Höhe bleibt, wie sie war.
- **Orte von früher:** beim nächsten Laden werden alle Orte ohne Höhe in *einer* Anfrage
  nachgetragen; eine kurze Meldung sagt, bei wie vielen. Danach steht die Höhe fest in der
  Datenbank und wird nicht mehr abgefragt.
- **Nach einem Wechsel des Höhenmodells:** einmalig werden *alle* Höhen neu berechnet und
  die alten, gröberen Werte überschrieben — ebenfalls mit einer kurzen Meldung. Danach
  passiert das nicht wieder. Woran das Flugbuch erkennt, ob das schon gelaufen ist, merkt
  es sich im Browser; auf einem zweiten Gerät läuft es deshalb noch einmal, mit demselben
  Ergebnis.

Die Zahl kommt von [Open Topo Data](https://www.opentopodata.org/), kostenlos und ohne
Schlüssel. Gefragt werden **zwei Höhenmodelle nacheinander**:

1. **`eudem25m`** — das europäische Modell mit **25-Meter-Raster**. Für die Alpen das
   genaueste, das ohne Anmeldung zu haben ist.
2. **`srtm30m`** — 30-Meter-Raster, weltweit. Springt überall dort ein, wo das europäische
   Modell nichts weiß, also außerhalb Europas. Es ist dieselbe Grundlage, aus der die
   Höhenlinien der Topo-Karte gezeichnet sind — Zahl und Karte passen damit zusammen.

Trotzdem steht „etwa“ dabei: Ein 25-Meter-Raster mittelt das Gelände über 25 Meter. Auf
einem schmalen Grat kommt die Höhe deshalb eher zu niedrig heraus, in einer Mulde zu hoch.
**Genauer wird sie vor allem dadurch, dass du beim Setzen des Punktes weit hineinzoomst** —
bei Zoomstufe 10 entspricht ein Bildpunkt rund 100 Metern im Gelände, und an einem steilen
Hang sind das schnell 50 Höhenmeter Unterschied.

Der kostenlose Dienst erlaubt **100 Punkte pro Anfrage, eine Anfrage pro Sekunde und
1000 pro Tag**. Das Flugbuch hält den Sekundenabstand von selbst ein. Weil jede Höhe nur
einmal geholt und dann in der Datenbank gespeichert wird, ist das Tageslimit auch bei
vielen Orten kein Thema.

Ist der Dienst gerade nicht erreichbar, etwa ohne Netz, bleibt das Feld leer und wird beim
nächsten Laden nachgetragen; in derselben Sitzung wird nicht dauernd neu gefragt. Bei einem
nur umbenannten Ort bleibt die alte Höhe erhalten. Solange die Spalte `elev` in Supabase
fehlt, zeigt das Flugbuch die Höhe trotzdem an, merkt sie sich aber nur im Browser, statt
sie zu speichern.

## Der Reiter „Ausrüstung“

Zwei Listen nebeneinander: **Schirme** und **Gurtzeuge**. Oben in jeder Liste ein Feld für
den Namen und ein Knopf zum Hinzufügen; bei Schirmen lässt sich gleich die **Schirmklasse**
mit auswählen. Derselbe Name darf in einer Liste nur einmal vorkommen.

Zu jedem Teil steht daneben, bei wie vielen Flügen es dabei war und wie viel Flugzeit
zusammenkommt. Die Klasse eines Schirms lässt sich in der Liste jederzeit umstellen und
wird sofort gespeichert.

Löschen geht mit dem **Papierkorb** am Zeilenende (mit etwas Abstand zum Rest) — nur, wenn kein Flug mehr dieses Teil verwendet, und immer mit
Rückfrage. Weil Flüge den **Namen** speichern (siehe „Datenbank“), gibt es kein Umbenennen:
ein umbenanntes Teil wäre für die alten Flüge ein anderes.

## Der Reiter „Statistik“

Links das **Säulenbild** mit den zwölf Monaten, rechts die **Auswertung**: Art des Flugs,
Startplätze, Schirme und Gurtzeuge, jeweils mit Anzahl und Summe. Geordnet ist jede Liste
**nach der Anzahl der Flüge — das meiste ganz oben**; bei gleicher Anzahl steht die längere
Zeit weiter oben.

### Was die Säulen zeigen

Über dem Bild steht ein **Umschalter mit zwei Feldern**:

| Feld | Säulen zeigen |
| --- | --- |
| **Flüge** (Vorgabe) | wie viele Flüge in diesem Monat stehen |
| **Flugzeit** | wie viel Zeit in diesem Monat in der Luft war |

**Über jeder Säule steht ihr Wert** — die Anzahl als Zahl, die Flugzeit als `h:mm`. Monate
ohne Flug bleiben leer und zeigen nur einen dünnen Strich, damit das Bild ruhig bleibt. Die
höchste Säule füllt das Bild aus, alle anderen stehen im Verhältnis dazu; zum Vergleichen
zwischen zwei Jahren also immer auf die Zahlen schauen, nicht auf die Höhe. Zeigt man auf
eine Säule, nennt die Infozeile beides zusammen — zum Beispiel „Juli: 3 Flüge, 5:20 h“.

Die Wahl bleibt beim Jahreswechsel stehen und gilt, bis sie umgestellt wird oder die Seite
neu geladen wird; gemerkt wird sie nicht.

Oben rechts im Säulenbild steht die **Jahresauswahl**. Sie kennt jedes Jahr, aus dem ein
Flug im Flugbuch steht, und dazu — sobald es mehr als eines ist — **„alle Jahre“**.
Vorgewählt ist das neueste Jahr.

**Die Auswahl gilt für den ganzen Reiter**: Säulenbild, der Satz darunter und die
Auswertung rechts zeigen immer denselben Zeitraum. Welcher das gerade ist, steht klein
in der Überschrift der Auswertung. Die Kennzahlenleiste ganz oben bleibt davon unberührt —
sie zeigt weiter das laufende Jahr und die Gesamtsumme.

Groundhandling zählt wie überall nicht als Flugzeit: Es steht nicht im Säulenbild und nicht
im Satz darunter, in der Auswertung erscheint es aber als eigene Art des Flugs.

## Schrift und Farben

Die kleinen Beschriftungen in Großbuchstaben (über Feldern, Spalten und Kennzahlen) sind
11 Pixel groß, das Grau für Nebensachen ist `#55667A`. Beides wurde im Dezember 2026 etwas
größer bzw. dunkler, damit es auch draußen in der Sonne lesbar bleibt. Die winzigen
Legenden direkt auf der Karte sind davon ausgenommen.

## Festgelegte Regeln

Diese Entscheidungen sind bewusst getroffen. Nicht ohne Rückfrage ändern:

- **Groundhandling zählt nicht zur Flugzeit.** Eigene Kennzahl, nicht im Monatsprofil,
  nicht in der Flugzahl. Grund: offizielle Flugbücher zählen es nicht als Luftzeit.
- **Aufstiegszeit zählt nicht zur Flugzeit.** Gleicher Grund.
- Bei `kind = 'gh'` wird nur *ein* Ort erfasst; er steht in `start_place`, `land_place` bleibt leer.
- Höhenmeter und Aufstiegsdauer gibt es nur bei „zu Fuß“. Wer Auto oder Bahn wählt,
  bei dem werden beide Felder ausgeblendet und beim Speichern geleert.
- **Jede Angabe darf leer bleiben, auch Datum, Orte und Dauer.** Ein Flug wird immer
  gespeichert und kann später ergänzt werden. Leere Werte lassen die Zelle in der
  Flugtabelle einfach leer, und Flüge ohne Datum stehen ganz oben. In der Statistik
  fallen sie heraus, sobald ein bestimmtes Jahr gewählt ist — sie gehören ja zu keinem.
  Bei „alle Jahre“ zählen sie mit; im Säulenbild können sie trotzdem nirgends stehen,
  was der Satz darunter dann dazusagt.
- **Vor jedem Löschen kommt eine Rückfrage.** Ausnahmslos.
- Reminder hängen fest am Flug. Es gibt keine eigenständigen Reminder.
- Kommentare und Reminder sind tagebuchlang. In der Flugtabelle steht dafür nur ein
  kleiner Knopf, der ganze Text steht im Reiter „Reminder“ und im Detailfenster.

## Sicherung

Der Gratis-Tarif von Supabase hat **keine automatischen Sicherungen**.
Der Reiter „Sicherung" lädt das komplette Flugbuch als JSON herunter und kann es
wieder einlesen. Das ist die einzige Absicherung gegen Datenverlust —
entsprechend vorsichtig damit umgehen.

Der CSV-Export ist zum Auswerten in Excel gedacht, **nicht** zum Wiederherstellen.

## Web-App „Wolkenatlas“

Seit November 2026 lässt sich die Seite wie eine App auf den Home-Bildschirm legen — nach
dem Vorbild von SISOSIG: **eine Website, eine Adresse, ein Code.** Im Browser bleibt alles,
wie es war; als App kommen eigenes Symbol, der Name *Wolkenatlas*, Vollbild ohne
Adresszeile und ein Start ohne Netz dazu.

**Installieren**

- **iPhone (Safari):** Seite öffnen → unten das **Teilen-Symbol** (Quadrat mit Pfeil nach
  oben) → **„Zum Home-Bildschirm“** → **„Hinzufügen“**.
- **Android (Chrome):** Seite öffnen → oben rechts **⋮** → **„App installieren“** (bei
  manchen Handys „Zum Startbildschirm hinzufügen“) → **„Installieren“**.

Beim ersten Öffnen der App einmal anmelden — App und Safari haben am iPhone getrennte
Speicher, die Anmeldung aus Safari gilt in der App nicht.

**Logo:** ein Pixelbild. Der Gleitschirm ist eine Wolke aus weißen Pixeln mit
unterschiedlicher Deckkraft (von ganz weiß bis 40 Prozent), ihre Unterkante ist gewölbt
wie die Kappe eines Schirms. Darunter hängt der Pilot: **ein einziges pinkes Pixel**
(`#F2557F`). Dunkler Hintergrund in der Tintenfarbe der Seite (`#15202B`). Raster 21 × 21;
die Karte der Pixel steht als Kommentar oben in `icons/logo.svg`, jedes Pixel ist dort ein
eigenes Rechteck. Aus dieser Datei sind alle Symbole gerechnet (`icons/icon-192.png`,
`icons/icon-512.png`, `icons/icon-maskable-512.png` mit etwas mehr Rand für den runden
Zuschnitt bei Android, `apple-touch-icon.png` fürs iPhone, `favicon.svg` und
`icons/favicon-32.png` für den Browser-Reiter). Wer das Logo ändert, muss die PNG-Dateien
neu erzeugen. Das Logo steht auch klein vor dem Namen in der Kopfzeile und groß über
der Anmeldung. (Die erste Fassung im Nov. 2026 war eine glatte Vektor-Wolke mit Leinen
und Strichmännchen; der Besitzer wollte dieselbe Idee als Pixelbild.)

**Abkürzung (nur Android):** Langes Drücken aufs App-Symbol bietet **„S.o.S.“** an — die App
öffnet dann gleich den S.o.S.-Reiter (Adresse mit `?sos`).

**Ohne Netz** — gilt nur in der App, nicht im Browser:

- Der **Hintergrund-Helfer** (`sw.js`) speichert die Seite, die Programmteile (Leaflet von
  unpkg.com, supabase-js von esm.sh) und **jedes angesehene Kartenstück** (OpenTopoMap und
  die Höhenkacheln der Geländefarben; höchstens 4000, nach 30 Tagen erneuert). Wer ein
  Gebiet vorher einmal in den gebrauchten Zoomstufen anschaut, hat es am Berg auch ohne
  Empfang. Bewusst **kein „Gebiet herunterladen“**: OpenTopoMap verbietet Massen-Downloads.
- Die **Daten** (Flüge, Orte, Ausrüstung) legt die Seite nach jedem Laden als Kopie im Handy
  ab (`localStorage`, Schlüssel `wolkenatlas-offline`). Startet die App ohne Netz — oder
  kommt bei schwachem Empfang nach 8 Sekunden keine Anmeldung bzw. nach 12 Sekunden keine
  Daten —, zeigt sie diese Kopie mit einem **gelben Streifen** oben: „Ohne Netz · Stand … ·
  nur ansehen, nichts speichern“ und dem Knopf **Neu laden**. Kommt das Netz zurück, steht
  dort „Netz wieder da“ und der Knopf wird dunkel.
- **Ohne Netz wird nichts gespeichert.** Wer trotzdem auf Speichern drückt, bekommt die
  Meldung „Ohne Netz wird nichts gespeichert …“; was im Formular steht, bleibt stehen.
- Der Reiter **S.o.S.** liegt ohnehin nur im Handy und funktioniert ohne Netz ganz normal.
- **Abmelden** löscht die Kopie im Handy.
- **Mit Netz verhält sich alles wie die Website**: Seite und Daten kommen immer zuerst
  frisch aus dem Netz, der Speicher ist nur Ersatz. Wichtig, weil der Helfer bei Android
  nach der Installation auch für die Website in Chrome gilt.

Bei einer grundlegenden Änderung am Helfer `VERSION` oben in `sw.js` hochzählen — dann
werden die alten Speicher beim nächsten Start gelöscht. Kommt ein neuer Kartendienst dazu,
muss er in `istKartenstueck` in `sw.js` ergänzt werden, sonst wird er nicht gespeichert.

## Offene Ideen

- Orte nach Gebiet oder Region gruppieren
- Vom Infofeld direkt zu den Flügen an diesem Ort springen
- Bei sehr vielen Orten dicht beieinander: Punkte zusammenfassen
- IGC-Dateien importieren (Vario/XCTrack), damit Flugzeit und Koordinaten automatisch entstehen
- Reminder abhaken können
- Höhenmeter-Feld nur bei Hike & Fly einblenden
- Gelände genauer: TINITALY (10 m, frei) für Südtirol aufbereiten und als eigene Höhenkacheln ablegen
