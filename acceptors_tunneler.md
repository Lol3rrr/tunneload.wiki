# Tunneler-Acceptor
Allows Tunneload to accept Connections/Requests that are forwarded from the external Tunneler Server

## Setup
### Prerequisite
* An Instance of the Tunneler-Server running

### CLI
To enable the Tunneler-Acceptor simply pass `--tunneler` as an extra argument when starting Tunneload.

## Options
Key | Default | Description
--- | --- | ---
--tunneler | disabled | Enables the Tunneler-Acceptor
--tunneler.key | $HOME/.tunneler/key | The File where the Tunneler-Key is stored
--tunneler.addr | localhost | The Address of the Tunneler-Server
--tunneler.port | 8081 | The Port the Client should bind to on the Tunneler-Server

## TLS
To enable TLS for this acceptor, all you need to do is add `.tls` at the end of the arguments and they will then only apply to the TLS-Version, for example `--tunneler` becomes `--tunneler.tls`.