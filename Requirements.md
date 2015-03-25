# Requirements

#### Definition

* **Story**: Eine vollständig spielbare Geschichte.
* **Package**: Ein eigenständiger spielbarer Teil einer Story.
* **Client**: Ein Gerät das in der Lage ist eine Story abzuspielen.

## Client (UI, Logik, Sensoren)
###UI
###Logik
* Content einlesen
  * Contentformat definieren
  * maximale Contentgröße definieren
***

* Metadaten auslesen
* Metadaten anzeigen
* Historie speichern
  * Ablegeformat definieren
***

  * Speicherdaten definieren
***

  * Lokaler Speicher oder auf einen Server speichern?
* Video abspielen
  * Format definieren
***

  * Codec definieren
***

  * Bildfequenz definieren
***

  * Auflösung definieren
***

* GPS Status prüfen
* GPS-Signal ermitteln
  * welche Genauigkeit?
***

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

## Historie
* Die Story muss in Abschnitte unterteilt sein
* Die Abschnitte müssen eindeutig identifizierbar sein
* Die Abschnitte müssen eine Status haben (z.B. offen, abgeschlossen, fehlgeschlagen, Alternative gewählt, in Bearbeitung)
* Für einen Abschnitt muss festlegbar sein welcher Abschnitt/e vorher welchen Status erreicht haben muss.
