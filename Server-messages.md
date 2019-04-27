### List of possible messages a server can send to the clients.  

* START_GAME (PlayerList)  
PlayerList (name, colour)  
_The order of the list defines the order to play the first offering phase_  
* UPDATE_COINS (Player)
Player (name, colour, coins)
* ERROR (error)

### List of messages defined in "Client messages" a Server can broadcast after receving it from a client:

PUT_OFFERING_MARKER  
CHAT  
JOIN_GAME