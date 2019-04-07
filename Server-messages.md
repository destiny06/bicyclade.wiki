### List of possible messages a server can send to the clients.  

* START_GAME (PlayerList)  
PlayerList (name, colour)  
_The order of the list defines the order to play the first offering phase_  
* UPDATE_COINS (Player)
Player (name, colour, coins)
* ERROR (error)

_When a server receives a client command, if the command is OK, it echoes it back to the client._  
_Otherwise, a generic error message is sent back._

### List of messages defined in "Client messages" a Server can broadcast after receving it from a client:

PUT_OFFERING_MARKER  
CHAT  
JOIN_GAME