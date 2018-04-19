# Requirements
* Server will provide redundant persistent backup of public key rotation events
* Server will store one time pad encrypted private key rotation blobs for recovery
* Build client library for using the service. Should handle validating from multiple servers
* Client is responsible for broadcasting updates to all servers
* Servers can be configured to relay updates to other registered servers using RAET or Server Sent Events
* Project will be open source
* Project should be pypi compatible
* Server will have an admin UI
* Server will have a client UI