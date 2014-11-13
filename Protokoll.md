# Aufbau

## Format

Das gesamte Protokoll baut auf JSON-Objekten auf.

## Netzwerk-Daten

Eine Message besteht aus folgenden Teilen:
* Sequence ID (seqID): Int32
* Connection ID (connID): Int32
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

## Beispiele
Client registrieren (Client -> Server):
    
    {   
        "seqID": 1456,
        "connID": 2,
        "flags":
        {
            "register": true,
            "clientType": 0
        },
        "checkSum": "643..."
    }

Meldung bestätigen (Server -> Client):

    {
        "seqID": 1456,
        "connID": 2,
        "flags":
        {
            "ack": true
        },
        "checkSum": "643..."
    }


Eine Message an die Applikation senden:

    {
        "seqID": 1457,
        "connID": 2,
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
        "connID": 2,
        "flags":
        {
            "close": true
        },
        "checkSum": "645..."
    }