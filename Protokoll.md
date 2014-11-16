# Aufbau

## Format

Das gesamte Protokoll baut auf JSON auf.
Ein Packet besteht aus den Packet-Daten und den Applikations-Daten.
Terminiert wird ein Packet mit dem Null ('\0') Byte.

## Netzwerk-Daten

Näheres zu den Netzwerkdaten unter [Netzwerkdaten](https://github.com/S1-Puzzle2/Puzzle2_Server/wiki/Netzwerkdaten).

Eine Message besteht aus folgenden Teilen:
* Sequence ID (seqID): Int32
* Client ID (clientID): Int32
* Checksum (checkSum): String
* Flags: Object
  * Registrieren (register): Boolean
  * ClientType (clientType): Enum ('Unity', 'Mobile', 'Configurator')
        Wird nur benötigt, wenn ein neuer Client registriert wird
  * Verbindung trennen (close): Boolean
  * Bestätigen (ack): Boolean
* Application Message (appMsg): Object
  * Message Type (msgType): Enum
  * Message Data (msgData): Object

## Netzwerk-Daten Beispiele
Client registrieren (Client -> Server):
    
    {   
        "seqID": 1456,
        "clientID": 2,
        "checkSum": "643..."
    }

Meldung bestätigen (Server -> Client):

    {
        "seqID": 1456,
        "clientID": 2,
        "flags":
        {
            "ack": true
        },
        "checkSum": "643..."
    }


Eine Message an die Applikation senden:

    {
        "seqID": 1457,
        "clientID": 2,
        "appMsg":
        {
            "msgType": "Ready",
            "msgData":
            {
                [...]
            }
        },
        "checkSum": "832..."
    }

Verbindung auflösen:

    {   
        "seqID": 1458,
        "clientID": 2,
        "flags":
        {
            "close": true
        },
        "checkSum": "645..."
    }