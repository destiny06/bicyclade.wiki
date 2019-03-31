List of messages a client can send to the server.  
  
Format:
  
ACTION_NAME (param1,param2,param3):  
param1 (subParam1, subparam2...)  
param2...  

List of possible actions:  
* OPEN_SOCKET (none)  
* CLOSE_SOCKET (none)  
* JOIN_GAME (Player)  
Player (name)  
* PUT_OFFERING_MARKER (Player, Offering)  
Player (colour)  
Offering (god, price)