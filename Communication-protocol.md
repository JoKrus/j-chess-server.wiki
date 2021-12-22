## How to communicate with the server?

## General information to sending messages
A message consists of 2 parts, a header that contains the length of the main content and the main content.
So an xml that consists of 189 bytes will send first a signed integer (4 bytes that contain the length) and directly after that the xml encoded as utf-8.

This should only be relevant to you if you plan to implement your own communication library and should find guidance in both, the java and python implementation.

### General overview
The server provides an [xsd schema](https://github.com/JoKrus/j-chess-server/blob/master/src/main/resources/xsd/jChessMessage.xsd) that serves as base to communicate with it. Valid clients should be able to send and receive messages that are valid in context of this standard.

#### Login
The general procedure is as follows. The client creates a socket that connects to the running instance of the server and sends a LoginMessage containing the name of the client.
If this is successful, the server will send a LoginReplyMessage containing an id for the client that should be transmitted in every message.

#### Heartbeats
During the time that you are connected, the server will send you HeartBeat messages. These should be received at all times but do not require a response of some kind.

#### MatchFound
After a match is found, you will receive a MatchFoundMessage containing the id of the match, the name of the enemy and the format of this match.
The format contains information about the type of the match (is it a win x games match or a match with a fixed amount of games), the amount to win/play and time control rules.

#### GameStart
A game start message will be sent to both players, containing the name of the player that plays with the white pieces.

#### AwaitMove
Now the fun begins. If the server sends you this message, your action is needed. You will have the current position on the chess board as [FEN notation](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation), the last move played and the current time of you and your opponent as values that you can use to make a decision on which move to play.

#### Move
You found the perfect move? Now it is time for you to transmit this to the server. A move message consists of one element. The MoveData.
MoveData is itself an object that consists out of 3 elements.
* from (square that the unit starts moving from)
* to (square that the unit moves to)
* promotionUnit (if you move a pawn to the end of the board, use this element to tell the server to which piece the pawn should promote Q=queen, R=rook, B=bishop, N=Knight)
##### Castling
If you want to castle your king and rook, you need to transmit the move of the king. so e.g. from=e1, to=c1 to castle queenside as white.

#### RequestDraw
If the game contains more than 50 moves played without a pawn pushed forward or without a piece taken, you can send this message instead of a Move message to end the game in a draw.

#### GameOver
After a game is over, a GameOver message is sent by the server. If it is a draw, isDraw is set to true and winner is empty. Otherwise isDraw is false and winner contains the AI name of the winner.
pgn contains a report of the game in the [Portable Game Notation](https://en.wikipedia.org/wiki/Portable_Game_Notation) with all moves played and some meta data about the game. 

As move notation the [long algebraic notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)#Long_algebraic_notation) format is used. 
Not the standard SAN!

#### MatchStatus
Afterwards, you receive a MatchStatus message that summarizes the match state for you, containing the total score for both players.

#### MatchOver
The last message of a match is the MatchOver message. It also contains the match status and the match format again. There is also a field for statistics which is currently left empty.

#### Finished a match

If your client ran through all of this, congrats, you played a successful game of chess on j-chess! Just wait until the matchmaking service finds a new match for your client!


## Sequence diagram
Here is a basic overview over the protocol if every message is valid all the time.

![Overview of protocol](https://cdn.jsdelivr.net/gh/jokrus/j-chess-server/documentation/j_chess_server_communication_success.svg)