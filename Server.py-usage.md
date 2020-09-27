# How to use Server.py

Server.py is a standalone program that can run out-of-the-box, and you can connect to it locally through ws://127.0.0.1:3000/, or through a reverse proxy service.

Simply run the program (double-clicking the file on windows, or running from the terminal) and (A) connect through localhost or (B) connect to it through your reverse proxy of choice.

## Server not working?
It's probably an issue with your python environment. Try installing `asyncio` and `WebSockets` using `pip3`. Also, try checking `JSON` for good measure. If that's not fixing the problem, try checking for a program that might be using port 3000, and either (A) close the program or (B) change the 'PORT' variable to a valid, available port on the host machine.

## Exposing the server to the web
Currently, CloudLink can only work using reverse proxy services such as pagekite or ngrok.

1. Download ngrok/pagekite for your OS/Distro.
2. Authenticate your client.
3. Run your service of choice by running an https proxy, connected to localhost:3000.
4. Share the IP with other CloudLink users.