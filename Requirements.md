# Requirements

#### Definition

* **Story**: Eine vollständig spielbare Geschichte.
* **Abschnitt**: Ein eigenständiger spielbarer Teil einer Story.
* **Client**: Ein Gerät das in der Lage ist eine Story abzuspielen.
* **Content oder Story**: Beschreibt einen Graph, der gerichtete Kanten hat.
* **Weg**: Ein Weg des Graphen, der gerade gespielt wird.
* **Player**: Player ist die App um ein Content einzulesen und ein Weg des Contents spielen zu können.
* **Metadaten**:
1. Story-Metadaten
Größe, Inhalt
2. Content-Metadaten
Referenzen auf Videos und Bildern, Erreichbarkeit, Ob Punkte
internetfähig
* **Szene/Abschnitt**: Ist eine Ansammlung von Features, Anchors (Trigger), Visual Assets und eventuell mehrere Interaktionen.
* **Historie**: Nach jeder abgeschlossenen Szene wird der Weg und die Interaktionen der Szene abgespeichert. Eine Szene gilt als abgeschlossen, sofern der Interaktionsbaum abgeschlossen ist.
* **Position**: Eine Position ist als Kreis definiert, mit einem Längen- und Breitengrad.
* **Richtung**: Blickfeld der Kamera

#### IDE

* IDE muss für Windows und Linux vorhanden sein
* Syntaxhilighting, Codeergänzung sowie Projektverwaltung soll vorhanden sein
* IDE soll die Programmiersprache Java sowie Entwicklung für Android unterstützen
* Entwicklungsumgebung soll kostenlos verfügbar sein
* Webentwicklung soll unterstützt werden
* Evtl. Android Studio, Eclipse, IntelliJ (Für Studenten kostenlos)

## Client (UI, Logik, Sensoren)
###UI
Es soll folgende Activities geben:
 
**Startbildschirm**
   * Zum einblenden von Logos und laden von Ressourcen
 
**Storys spielen**
   * Es werden Storys angezeigt mit Metadaten, ein Button führt zum "Store", in dem neue Inhalte angezeigt werden
   * Installierte Storys können gespielt werden
   * Installierte Storys können gelöscht werden
 
**Store**
   * Neue Storys können runtergeladen werden (optional: Die Runterlade- Optionen können hier eingestellt werden(Alles laden, nur kritische Inhalte laden, on Demand ))
 
**Während dem Abspielen des Contents:** 
   * Das Menü kann mit wischen nach rechts (optional) oder per Button eingeblendet werden.
   * Hinweise können eingeblendet werden. (in welche Richtung, Entfernung...)
   * Antwort- Buttons können eingeblendet werden für die Beantwortung von Quizfragen
 


###Logik
* Content einlesen
  * Contentformat definieren
  * _maximale Contentgröße definieren_
* Metadaten auslesen
* Metadaten anzeigen
* Historie speichern
  * _Ablegeformat definieren_
  * _Speicherdaten definieren_
  * Lokaler Speicher oder auf einen Server speichern?
* Video abspielen
  * _Format definieren_
  * _Codec definieren_
  * _Bildfequenz definieren_
  * _Auflösung definieren_
* GPS Status prüfen
* GPS-Signal ermitteln
  * _welche Genauigkeit?_
* Position bestimmen
  * Position als Punkt?
  * Position als Kreis?
  * Position als Polygon?
* Bilder aufnehmen
* Bilder/Objekte erkennen
  * Müssen Referenzbilder gespeichert werden?
  * Wird dies lokal oder über einen Server gemacht?
* Livebild der Kamera wiedergeben
* Ankerpunkte erkennen
  * Wird dies lokal oder über einen Server gemacht?
* Bilder/Videos an Ankerpunkte platzieren
* Übersicht über verfügbare Stories anzeigen
* Story herunterladen
  * gesamte Story auf einmal
  * Story “on the fly” (nach-)laden
* WLAN-Status prüfen
* Mobile Daten prüfen
* Uhrzeit ermitteln
* Landkarten anzeigen?
* Laufrichtung bestimmen?
* Richtung in die das Gerät zeigt bestimmen (Kompass)?
* Beschleunigung ermitteln?
* Geschwindigkeit ermitteln?
* Kompass anzeigen?
* Touchgesten erkennen
* Quizfragen?

###Sensoren
Es müssen folgende Daten erfasst werden:
* **Position**(GPS-Daten)
* **Richtung**(vlt. unnötig)
* **Bilderfassung**(kontinuierlich)
* **Neigungswinkel**(vlt. unnötig)

## Server (Downloadkonzept)

##### [REST API](http://de.wikipedia.org/wiki/Representational_State_Transfer) für den Client

* Liste aller Storys und zugehörigen Packages
* Story downloadbar
* Packages downloadbar

Client entscheidet wie die Story und dazugehörigen Packages gedownloadet werden.

##### [REST API](http://de.wikipedia.org/wiki/Representational_State_Transfer) für den Server

* Eine neue Story anlegen. (hochladen)
* Eine Story aktualisieren. (überschreiben)
* Eine Story löschen.

##### Datenkonzept

* Für jede Story und Package wird ein Ordner angelegt.

Entwurf Datenstruktur (muss an Content Struktur angepasst werden)

* data
  * story01
    * metadata.json
    * package01
      * metadata.json

## Content Structure

## Content Erstellung

* Buttons sollten erstellt werden
* Story enthält mehrere Abschnitte
* POI (+ Target Image wählbar)
* Augmentation wählbar
  * Text
  * Image
  * Video

**Optionen/Inputfields**

**Buttons**
* Button erstellen
* Button plazieren?
* Text einem Button zuordnen
* Schriftart/größe?

**Text**
* Labelname (unique & required)
* Value (required)
* Ziel
* Textfarbe
* Hintergrundfarbe
* Position (required)

**Image**
* Imagename (unique & required)
* Uploadfield (required) [Formate?]
* Ziel
* Größe [Fullscreen/Custom]
* Position (required wenn !Fullscreen)

**Video**
* Videoname (unique & required)
* Uploadfield (required) [Formate?]
* Größe [Fullscreen/Custom]
* Position (required wenn !Fullscreen)
* Optionen: Autostart oder manuell

**Bedinungen wählen**
* Ort der vorher erreicht sein muss
* Bilderkennung die vorher gemacht werden muss (Item)
* Abschnitts(-ID) muss vorhanden sein

## Historie
* Die Story muss in Abschnitte unterteilt sein
* Die Abschnitte müssen eindeutig identifizierbar sein
* Die Abschnitte müssen eine Status haben (z.B. offen, abgeschlossen, fehlgeschlagen, Alternative gewählt, in Bearbeitung)
* Für einen Abschnitt muss festlegbar sein welcher Abschnitt/e vorher welchen Status erreicht haben muss.
* Eventuell erspielte Gegenstände müssen in der Historie speicherbar sein.
* Laufende Storys müssen gespeichert und wieder aufgenommen werden können.

###Beispiel-Story
##Szene A:
Ort: Block Vier (48.780332, 9.172515)

Trigger für Sequenz:	Ansicht des Blocks von vorne

Mensch/Geist erscheint und erzählt:
“Da bist du ja endlich! Lange habe ich auf diesen Zeitpunkt gewartet. Die Legende sagt alle 500 Jahre kommt ein Auserwählter zur Kneipentour und stellt unter Beweis, dass er reinen Herzens ist. Glaubst du, du bist dieser Aufgabe gewachsen?”

Anwender antwortet über Buttons Ja/Nein

JA:
“So gehe zum Palast der Republik! Du wirst bereits erwartet!”

NEIN:
“Jetzt hab dich nicht so! Geh zum Palast der Republik und schau mal, was passiert…”

##Szene B:
Ort: Palast der Republik (48.779714, 9.174050)

Trigger:  Eingang im Bild

Student kommt raus und verschüttet sein Bier.
“Du musst es sein! Hilf mir! Ich habe eben mein gesamtes Hab & Gut verloren! Und ich weiß nicht mal wo! Es war entweder im Kap Tormentoso oder im OneTableClub. Ich kann leider nicht selbst suchen, da ich ein neues Bier holen muss. Ich warte hier so lang!”


##Szene C1:
Ort: Kap Tormentoso (48.779782, 9.174015)

Neben Eingang liegt Piratenzeug (Hut, Augenklappe,...). Eventuell “innere Stimme” die sagt, man soll wieder zum Palast der Republik.


##Szene C2:
Ort: OneTableClub (48.775659, 9.171824)
Vor der Tür liegt ein ziemlich gebrauchter Rucksack. Eventuell “innere Stimme” die sagt, man soll wieder zum PdR

##Szene D1:
Ort: Palast der Republik (48.779714, 9.174050)

PIRAT begrüßt dich:
“ARRRRRRRRRRR! Du hast es gefunden und mir wieder gebracht! Dafür erzähle ich dir von meinem Schatz! Er ist begraben unter einem riesigen braunen Block! Finde ihn und die Prophezeiung wird sich erfüllen!”

##Szene D2:
Ort: Palast der Republik (48.779714, 9.174050)

Student pöbelt dich an:
“Seh ich aus, wie ein Obdachloser?? Das ist nicht mein Rucksack!! Und du sollst der Auserwählte sein!?! Pah! Jetzt kann dich nur noch eines retten. Finde die Beste Bar in Stuttgart! Kleiner Tipp: Er ist die Nummer 1!”


##Szene E:
Ort: Block Vier (48.780332, 9.172515)

Geist:
“Du hast die Prophezeiung erfüllt. Durch deine Nächstenliebe und Hilfsbereitschaft hast du bewiesen, dass du der Auserwählte bist. Du willst sicher wissen, was jetzt passiert. Ich erklär es dir: Du wurdest auserwählt ...
... auserwählt die nächste Lokalrunde zu zahlen! Prost!”

## Hardware und Infrastruktur
###Tablet/Smartphone

* Betriebssystem 
 * Android
 * Ab Version 4.4(ungefähr 2 Jahre alt)
 * Optional ältere Versionen

* Sensoren
 * Kamera(Auflösung relevant?)
 * GPS
 * Beschleunigungsmesser(Erkennung hochkannt oder waagerecht)
 * Kompass(Optional(?), aber quasi Standard)
 * Gyroskop(Optional(?), aber quasi Standard)

* Ausstattung
 * Display 
   * >= 4 Zoll
    * Touchscreen
 * Prozessor/Ram
   * Sollte mit obiger Android Version nicht überfordert sein

###Server

* Front End
 * Hosting der Website zum Erstellen der Stories
 * Hosting einer Verwaltungssoftware(?)

* Back End
 * Speicherung der erstellten Stories
 * Download der Stories über die App

* REST-Unterstützung

Da die endgültigen Dimensionen schwer vorherzusagen sind, würde ich einen skalierbaren Webhoster empfehlen. Zum Beispiel:
* AWS(Amazon Web Services)
* Microsoft Azure
* Google Cloud Platform
