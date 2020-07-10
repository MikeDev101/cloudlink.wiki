# If you can't read, or know how to use ScratchBlocks in general, you shouldn't be here anyway.
Go view some tutorials on how to use the basics of Scratch... then come back here.

![explanation_made_in_ms_paint_lol](https://u.cubeupload.com/MikeDEV/new.jpg)

# Socket Data
The socket data block is a reporter block, which returns the data stream's value. It can output letters, numbers, special characters and more.
To use the socket data block, simply have the engine connected to the server and the server's data will update this block's value. You can put this into a if/else, variable, while command, etc.

# Status
The status block is a reporter block, which returns the engine's status. It outputs a value in this table of values.
| Code | Details |
|----------------|----------------|
| Ready | The default value when the engine starts up. |
| Connected | Returned if the engine is OK and the connection to the server is alive. |
| Disconnected, OK | Returned if the engine is OK and the connection to the server has been safely terminated. |
| Disconnected, ERR | Returned if there was an error in the engine, or if there was an error with the server/during disconnect/etc. |

# Connected?
The connected? block is a boolean, which returns true/false if the engine is connected to a server or not. This should be self-explanatory.

# Connect to []
The connect to [] block is a command block, which begins the engine's connection to a server. Put in a valid ws:// or wss:// url into the text input box and run the block. If the connection is successful, the status block will return "Connected" and the "Connected" boolean will return "true". If it fails to connect, the status block will return "Disconnected, ERR" and the "Connected" boolean will return "false".

# Send []
The send [] block is a command block, which sends data over a live connection to a server. This block's text input box can support letters, numbers, special characters and more. As long as the data inside of this block is less than a megabyte in size, it will send quickly and easily. The only limit to this block is the limits on how much data can be passed through the websocket connection, which is currently ~9.22 Exabytes.