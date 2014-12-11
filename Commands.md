# Commands

## Unity / Server

### Unity to Server
- AreYouThere
- register( ); -> ClientID im Netzwerkpacket
- puzzleFinished();
- ready();

### Server to Unity
- YesIAmThere( string name );
- pause();
- unpause();
- gameStart();
- qrCodeSend( string uid1, string uid2 );
- gameDataSend( Hashmap|pieceID, Base64ImageData| data );
- pieceScanned( pieceID -> int );
- penaltyTimeAdd( double time ) -> ClientID im Netzwerkpacket 