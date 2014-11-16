# Netzwerkdaten

Eine Message besteht aus folgenden Teilen:
* Sequence ID (seqID): Int32
* Client ID (clientID): Int32
* Checksum (checkSum): String
* Flags: Object
  * Verbindung trennen (close): Boolean
  * Bestätigen (ack): Boolean

# Netzwerk-Daten Beispiele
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