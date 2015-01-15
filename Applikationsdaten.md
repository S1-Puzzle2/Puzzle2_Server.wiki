# Applikationsdaten

* Application Message (appMsg): Object
  * Client ID (clientID): String
  * Message Type (msgType): String
  * Message Data (msgData): Object

Die Application Message wird als Base64-String über das Netzwerk versendet.
Dadurch muss der Netzwerk-Stack das appMsg-Objekt nicht auslesen und
kann den Base64-String an die Applikations-Schicht weitergeben.

Wenn nun die Netzwerkverbindung verschlüsselt wird, wird nur der Base64-String verschlüsselt
und nicht der gesamte Netzwerk-Traffic.

## Message Type

Alle verfügbaren Nachricht-Typen sind hier verfügbar: [Commands](https://github.com/S1-Puzzle2/Puzzle2_Server/wiki/Commands)

## Message Data

Mittels dem Message-Type wird der Typ der Nachricht festgelegt.
Alle Daten, welche diese Nachricht benötigt, werden dann im Message Data-Objekt mitgesendet.

## Beispiele



Eine Message an die Applikation senden:


    "appMsg":
    {
        "clientID": "blablablub
        "msgType": "Register",
        "msgData":
        {
           "clientType": "REGISTER"
        }
    }