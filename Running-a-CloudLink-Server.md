**Work in progress!**

# Getting started
To get started with a CloudLink server, you'll need to grab the latest version from this repo. Go to the `code` tab in this repo, go to the `code` menu on the right, and click on `Download ZIP`. After that, extract the ZIP file to a convenient location.

![downloading-the-latest-version.png](https://user-images.githubusercontent.com/12957745/229155580-4bc0197f-e530-453a-a1e3-c2f7ca294367.png)

# Server basics
Below is an example of setting up a barebones server. This implements the CL4 protocol and Scratch cloud variables protocol. When connecting to the server, it will only allow you to connect on the same machine on `ws://127.0.0.1:3000`.

You can make the server CL4 exclusive by commenting out all `scratch` mentions, or you can make a ready-to-go, self-hosted cloud variable server by commenting out all mentions of `clpv4`.

```python
# Import the server
from cloudlink import server

# Import protocols
from cloudlink.server.protocols import clpv4, scratch

# Instantiate the server object
server = server()

# Set logging level
server.logging.basicConfig(
    level=server.logging.INFO # See python's logging library for details on logging levels.
)

# Load protocols
clpv4 = clpv4(server)
scratch = scratch(server)

# Start the server!
server.run(ip="127.0.0.1", port=3000)
```

## Securing your server
If you plan on hosting a server for the public, it is recommended to enable SSL for secure websockets. Simply generate an SSL certificate and private key pair using any tool of your choosing (I recommend using Let's Encrypt CertBot), and call upon `server.enable_ssl`. Once SSL support is enabled, you will connect to the server using `wss://your.server.hostname:port/`. You will no longer be able to connect to the server using insecure websockets.

```python
server.enable_ssl(certfile="cert.pem", keyfile="privkey.pem")
```

## Reconfiguring your server
There are various configuration settings you can change.

### `server.max_clients`
Integer, Default: -1 (Unlimited).

Set this value to an integer number to limit the maximum number of clients that can connect, regardless of protocol. Leaving the default value, -1, will allow as many clients as (reasonably) possible.

### `clpv4.warn_if_multiple_username_matches`
Boolean, Default: True.

If True, the server will warn users if they are resolving multiple clients for a username search.

### `clpv4.enable_motd`
Boolean, Default: False.

If True, whenever a client sends the handshake command or whenever the client's protocol is identified, the server will send the Message-Of-The-Day from whatever value motd_message is set to.

### `clpv4.motd_message`
String, Default: Blank string.

If enable_mod is True, this string will be sent as the server's Message-Of-The-Day.

### `clpv4.real_ip_header`
String, Default: None.

If you use CloudLink behind a tunneling service or reverse proxy, set this value to whatever IP address-fetching request header to resolve valid IP addresses. When set to None, it will utilize the host's incoming network for resolving IP addresses.

Examples include:
* `x-forwarded-for`
* `cf-connecting-ip`

# Expanding functionality
CloudLink server comes with support for extending its functionality through decorators and classes. A collection of these various decorator functions are referred to as "extensions" or "plugins".

## Adding a new command
Adding this chunk of code to your basic server (before calling `server.run`) will implement a new command, `foo`. To execute this command, connect to the server and send `{"cmd": "foo"}`. Each extension to the server must be an asyncio coroutine. 

```python
# Example command - client sends { "cmd": "foo" } to the server, this function will execute
@server.on_command(cmd="foo", schema=clpv4.schema)
async def foobar(client, message):
    print("Foobar!")
```

## 