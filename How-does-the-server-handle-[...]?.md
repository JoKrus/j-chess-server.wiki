## How does the server handle chess rules?

In general the rules as can be found in the [FIDE rules](https://www.fide.com/FIDE/handbook/LawsOfChess.pdf) are supposed to be followed as closely as possible.
In regards to piece movement, they are followed 1 to 1. If you can find a position in which a piece does not behave according to these rules, please submit an issue with a fen notation and the intended move you think should be working.

Article 5 is where j-chess deviates a bit from the FIDE rules.
* 5.1.b and 5.2.c are not implemented at all.
* 5.2.d is not optional, if the same postion appeared three times, the game will end as a draw
* 5.2.e is followed but extended with the rule that after 75 moves, the game will end in a draw forcefully.

## How does the server handle bad inputs?

During log in, each client has three tries to send a correct message. During that period, the client will receive an AcceptMessage if the Login is faulty or a LoginReply message if it is successful.

During matches, if a client should transmit an illegal message, makes an illegal move or claims a draw when it was not allowed, the 'game' (not the complete match!) will be decided in favor of the opponent.


# Important note!

Chess rules specify that a person that is unable to win by itself (e.g. only left with a king) can not win a match. This is usually applied if the other person runs out of time or performs an illegal move. This is not true in j-chess. If the opponent misplays or runs out of time, the player will win the game. So giving up should not be the right call at any point in the match since there is always a chance to win.

