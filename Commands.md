# Commands

## Befehle
Hier werden all einzelnen Befehle genauer definiert.

**Register**

Registriert sich beim Server als ein bestimmter Client-Typ.

Message Data:
- ClientType ("Mobile", "Unity", "Configurator")


**Ready**

Dieser Befehl teilt dem Server mit, dass der Client alle benötigten Daten für das Spiel
empfangen hat und bereit ist.


**Pause**

Dieser Befehl wird an alle Clients geschickt, wenn das Spiel pausiert wird.
Dies kann passieren, wenn ein Client die Verbindung zum Server verliert.


**GameStart**

Dieser Befehl teilt den Clients mit, dass das Spiel gestartet ist.
GameStart wird auch gesendet, wenn ein pausiertes Spiel fortgeführt wird.

## Unity / Server

### Unity to Server
- Register
- puzzleFinished();
- Ready

### Server to Unity
- YesIAmThere( string name );
- Pause
- GAME_START(long time);
- SHOW_QR( string uid1, string uid2 );
- IMAGE( int imageID, int order, string base64Image )
- ( Hashmap|pieceID, Base64ImageData| data );
- PART_UNLOCKED(int imageID)
- SOLVE_PUZZLE(List<Int> imageIDs)
- penaltyStart
- penaltyEnd


## App / Server

### Voll epischer QR-Code für den Login

[protocols]   
eth::http://172.16.48.45:4711   
[clientID]   
0dda1398-a293-11e4-89d3-123b93f75cba   

### App to Server
- GET_IMAGE( string imageID )
- ANSWERED_QUESTION( int answerID )

### Server to App
- registered( boolean success )
- IMAGE( int imageID, int order, string base64Image )
- gameState( string gameName, string teamName, string[] imageIDs )
- SHOW_IMAGE_SCREEN( int imageID )
- SHOW_QUESTION( int questionID, string questionText, Hashmap<int, string> answerMap )
- ANSWER_CORRECT( bool correctAnswer, int correctAnswer )
- PUZZLE_FINISHED () #Gibt an, dass der Client alle Teile gescanned hat
- GAME_FINISHED (bool isWinning)