# Netzwerkdaten

Eine Message besteht aus folgenden Teilen:
* Sequence ID (seqID): Int32
* Client ID (clientID): Int32
* Flags: Object
  * Verbindung trennen (close): Boolean
  * Bestätigen (ack): Boolean
* Checksum (checkSum): String

Die Checksumme ist ein MD5 Hash des gesamten JSON-Objektes exklusive der Checksumme selbst und dem Null-Byte.

## Beispiele
Client sendet Packet (Client -> Server):
    
    {   
        "seqID": 1456,
        "clientID": 2,
        "appMsg" : {
            [...]
        }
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