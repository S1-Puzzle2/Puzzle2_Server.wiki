# Netzwerkdaten

Eine Message besteht aus folgenden Teilen:
* Sequence ID (seqID): Int32
* Flags: Object
  * Verbindung trennen (close): Boolean
  * Bestätigen (ack): Boolean
* Checksum (checkSum): Long
* Null-Byte: Byte

Die Checksumme ist der CRC32 des gesamten JSON-Objektes exklusive der Checksumme selbst und dem Null-Byte.
Jedes Netzwerpacket wird mit einem Null-Byte abgeschlossen.

## Beispiele
Client sendet Packet (Client -> Server):
    
    {   
        "seqID": 1456,
        "appMsg" : {
            [...]
        }
        "checkSum": 143
    }

Meldung bestätigen (Server -> Client):

    {
        "seqID": 1456,
        "flags":
        {
            "ack": true
        },
        "checkSum": 45734
    }

Verbindung auflösen:

    {   
        "seqID": 1458,
        "flags":
        {
            "close": true
        },
        "checkSum": 178902
    }