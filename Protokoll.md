# Aufbau

## Format

Das gesamte Protokoll baut auf JSON-Objekten auf.

## Netzwerk-Daten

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
* Application Data (appData): Object
  * Command Type (cmdType): Enum
  * Command Data (cmdData): Object

## Beispiele
Client registrieren (Client -> Server):
    
    {   
        "seqID": 1456,
        "clientID": 2,
        "checkSum": "643...",
        "flags":
        {
            "register": true,
            "clientType": 0
        }
    }

Meldung bestätigen (Server -> Client):

    {
        "seqID": 1456,
        "clientID": 2,
        "checkSum": "643...",
        "flags":
        {
            "ack": true
        }
    }


Eine Message an die Applikation senden:

    {
        "seqID": 1457,
        "clientID": 2,
        "checkSum": "832...",
        "appData":
        {
            "cmdType": "Ready",
            "cmdData":
            {
                [...]
            }
        }
    }

Verbindung auflösen:

    {   
        "seqID": 1458,
        "clientID": 2,
        "checkSum": "645...",
        "flags":
        {
            "close": true
        }
    }