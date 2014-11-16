# Applikationsdaten

* Application Message (appMsg): Object
  * Message Type (msgType): Enum
  * Message Data (msgData): Object

## Beispiele



Eine Message an die Applikation senden:

    {
        [...]
        "appMsg":
        {
            "msgType": "Register",
            "msgData":
            {
               "clientType": 0
            }
        },
        [...]
    }