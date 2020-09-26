# Socket Data (Global)
This reporter block returns the data received from the server whenever someone uses the "send thing (global)" block. 

# Socket Data (Private)
This reporter block returns the data received from the server whenever someone uses the "send thing to a user (private)" block. This only works if you have set a username on the server, and that the other end has a username set as well.

# Status
The status block is a reporter block, which returns the engine's status. It outputs a value in this table of values.
| Value | Details |
|----------------|----------------|
| 0 | Ready, OK |
| 1 | Establishing connection |
| 2 | Connected, OK |
| 3 | Disconnected OK |
| 4 | Disconnected, Server-side connection closed, Lost connection, or unable to establish a connection |

# Connected Users
This reporter block returns a primitive array list containing all of the users connected to the server. Your username will be added to the list when you use the "set name as my username" block.

# My username
This reporter block returns the current username set for your client on the server. This value is written once every server connection, so pick a nice username before running the "set [a name] as my username" block.

# Connected?
The "Connected?" block is a boolean, which returns true/false if the engine is connected to a server or not.

# Got New Data (Global)?
The "Got New Data (Global)?" block is a boolean, which returns true/false if the engine has got new data from the global data stream. This can be very useful for implementing wait commands for requests two/from a server. This value can be reset back to false by using the Reset Got New Data (Global) block.

# Got New Data (Private)?
The "Got New Data (Private)?" block is a boolean, which returns true/false if the engine has got new data from the private data stream. This can be very useful for implementing wait commands for requests two/from a server. This value can be reset back to false by using the Reset Got New Data (Private) block.

# Connect to [ws://localhost:3000/]
This command block begins establishing a connection to the defined WebSocket server in the URL box. Simply input a valid CloudLink server URL using the wss:// protocol and run the block. Please note that this block will run the next block regardless of how long it takes to connect, or if it connects at all. Use this block with the "connected?" boolean and the "status" reporter to detect if a connection is successful or not.

# Send [thing] (Global)
This command block sends data inserted into the text box into the global data stream. This block will update the value of the "Socket Data (Global)" reporter on all clients connected to the server. This block can accept strings, numbers, and special characters without restrictions.

# Send [thing] to [a user] (Private)
This command block sends data inserted into the text box into the defined username's private data stream. This block will update the value of the "Socket Data (Private)" reporter on the defined client connected to the server. Like it's global counterpart, it also accepts strings, numbers, and special characters without restrictions. This block only works if you have set a username with the "set [a name] as my username" block and that the other end has set a username for themselves as well.

# Set [a name] as my username
This command block binds a username inserted into the text box to your client and adds the name to the "Connected users" reporter list. By running this block, this enables private data streams on your client, until you disconnect. You won't be able to access the private data streams unless you define a username for your client.

# Reset Got New Data (Global)
This block resets the value of the "Got New Data (Global)?" reporter boolean.

# Reset Got New Data (Private)
This block resets the value of the "Got New Data(Private)?" reporter boolean. 

# Refresh User List
This block sends a request to the server, which causes the "Connected Users" list to be refreshed. This can be used to check for a live connection or to diagnose disconnects.