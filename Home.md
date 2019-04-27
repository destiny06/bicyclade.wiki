Format for the possibles messages between server and client:
  
ACTION_NAME (param1,param2,param3):  
param1 (subParam1, subparam2...)  
param2...  

General principles:  

_When a server receives a client command, if the command is OK, it echoes it back to the client._  
_Otherwise, a generic error message is sent back._