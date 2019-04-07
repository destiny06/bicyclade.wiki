### List of possible messages a server can send to the clients.  

* JOIN_GAME (Player)  
Player (name, colour)  
* START_GAME (PlayerList)  
PlayerList (:name, colour)  
_The order of the list defines the order to play the first offering phase_  
* UPDATE_COINS (Player)
Player (name, colour, coins)

### List of messages defined int "Client messages" a Server can send with identical parameters:

PUT_OFFERING_MARKER  
SET_NAME  
CHAT