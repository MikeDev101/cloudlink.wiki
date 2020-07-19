# How to use Server.py

Server.py is a standalone program that can run out-of-the-box, ready to go with a "batteries included" philosophy.

Simply run the program (double clicking the file on windows, or running from the terminal).

## Server not working?
It's probably a issue with your python environment. Try installing `asyncio` and `websockets` using `pip3`. Also try checking `json` for good measure. If that's not fixing the problem, try checking for a program that might be using port 3000, and either (A) close the program or (B) change the 'PORT' variable to a valid, available port on the host machine.

## Exposing the server to the web

At this time, the server.py script doesn't have forwarding features, instead it listens for requests on port 3000 and handles them. To expose the server.py to the world wide web, use (A) a reverse proxy, or (B) port forward the server's IP on port 3000 on your router/modem.

### The easy route | Reverse proxy method (I would recommend ngrok)
1. Download ngrok for your OS/Distro.
2. Authenticate your client.
3. Run the command:`ngrok tcp 3000` or `./ngrok tcp 3000`.
4. Share the IP with other cloudlink users.
5. ???
6. Profit?

### The annoying route | Router/Modem port forward method
1. Open your router/modem's website. (Typically 192.168.1.1, or in some cases 10.0.0.1)
2. Find and identify the IP of the host machine running the server.py program.
3. Open your port forwarding settings (might be under the advanced settings menu)
4. Add the IP of the host machine running server.py under port 3000.
5. ???
6. Profit?

NOTICE: Some routers/modems don't feature port forwarding settings because either (A) the router/modem doesn't support it, or (B) your ISP doesn't allow port forwarding. Always be aware of your ISP's terms and conditions before continuing this route.