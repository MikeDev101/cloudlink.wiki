# Socket Data (Global)
This reporter block returns the data received from the server whenever someone uses the "send thing (global)" block. 

# Socket Data (Private)
This reporter block returns the data received from the server whenever someone uses the "send thing to a user (private)" block. This only works if you have set a username on the server, and that the other end has a username set as well.

# Status
The status block is a reporter block, which returns the engine's status. It outputs a value in this table of values.
| Code | Details |
|----------------|----------------|
| Ready | The default value when the engine starts up. |
| Connected | Returned if the engine is OK and the connection to the server is alive. |
| Disconnected, OK | Returned if the engine is OK and the connection to the server has been safely terminated. |
| Disconnected, ERR | Returned if there was an error in the engine, or if there was an error with the server/during disconnect/etc. |

# Connected Users
This reporter block returns a primitive array list containing all of the users connected to the server. Your username will be added to the list when you use the "set name as my username" block.

# My username
This reporter block returns the current username set for your client on the server. This value is written once every server connection, so pick a nice username before running the "set [a name] as my username" block.

# Connected?
The connected? block is a boolean, which returns true/false if the engine is connected to a server or not. This should be self-explanatory.

# Connect to [ws://localhost:3000/]
This command block begins establishing a connection to the defined websocket server in the url box. Simply input a valid CloudLink server URL using the wss:// protocol and run the block. Please note that this block will run the next block regardless of how long it takes to connect, or if it connects at all. If you want your code to wait until the server connects, or until the connection attempt fails, use a if/else block with:

`
wait until <<Connected?> or <(Status) = "Disconnected, ERR">>;
if <Status = "Disconnected, ERR"> {
Say [Oops! We failed to connect.] for [3] seconds;
} else {
Say [Connected!] for [3] seconds;
};
`

# Send [thing] (Global)
This command block sends data inserted into the text box into the global data stream. This block will update the value of the "Socket Data (Global)" reporter on all clients connected to the server. This block can accept strings, numbers, and special characters without restrictions.

# Send [thing] to [a user] (Private)
This command block sends data inserted into the text box into the defined username's private data stream. This block will update the value of the "Socket Data (Private)" reporter on the defined client connected to the server. Like it's global counterpart, it also accepts strings, numbers, and special characters without restrictions. This block only works if you have set a username with the "set [a name] as my username" block and that the other end has set a username for themselves as well.

# Set [a name] as my username
This command block binds a username inserted into the text box to your client and adds the name to the "Connected users" reporter list. By running this block, this enables private data streams on your client, until you disconnect. You won't be able to access the private data streams unless you define a username for your client.