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
- GameStart
- qrCodeSend( string uid1, string uid2 );
- gameDataSend( Hashmap|pieceID, Base64ImageData| data );
- pieceScanned( pieceID -> int );
- penaltyStart
- penaltyEnd


## App / Server

### App to Server
- getImage( string imageID )
- getGameState
- ready
- register
- questionAnswered( int questionID, int answerID )

### Server to App
- registered( boolean success )
- image( string imageID, string base64Image )
- gameState( string gameName, string teamName, string[] imageIDs )
- showImageScreen( string imageID )
- showQuestionScreen( string question, Hashmap<int, string> answerMap )
- showQuestionScreenResult( int userAnswer, int correctAnswer )
- puzzleFinished( boolean isWinning )
- gameStart