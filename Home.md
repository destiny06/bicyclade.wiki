Format for the possibles messages between server and client:
  
ACTION_NAME (param1,param2,param3):  
param1 (subParam1, subparam2...)  
param2...  

General principles:  

_When a server receives a client command, if the command is OK, it echoes it back to the client._  
_Otherwise, a generic error message is sent back._
_For some (successfull) messages, the message is broadcasted to the other clients._  

_We play games of 3 players only for now_

_Every player is aware of the coins of the other players_