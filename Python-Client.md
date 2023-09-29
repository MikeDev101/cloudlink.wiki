**Work in progress!**
This documentation is exclusively for the Python 0.2.0 client. 

# Client basics
Below is an example of setting up a barebones client.

```python
from cloudlink import client

# Initialize the client
client = client()
    
# Configure logging settings
client.logging.basicConfig(
    level=client.logging.DEBUG
)

# Start the client
client.run(host="ws://127.0.0.1:3000/")
```

## Securing your client
If you have a server that relies upon self-signed certificates, or utilizes some exotic certificate authority for SSL, you can call upon `client.enable_ssl`.

```python
client.enable_ssl(certfile="cert.pem")
```
