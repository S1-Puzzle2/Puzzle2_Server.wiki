# Applikationsdaten

* Application Message (appMsg): Object
  * Player ID (playerID): String
  * Message Type (msgType): Enum
  * Message Data (msgData): Object

Die Message-Data enthält alle notwendigen Daten für den entsprechenden Message-Type.

## Beispiele



Eine Message an die Applikation senden:

    {
        [...]
        "appMsg":
        {
            "playerID": "blablablub",
            "msgType": "Register",
            "msgData":
            {
               "clientType": 0
            }
        },
        [...]
    }