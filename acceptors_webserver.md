# Webserver-Acceptor
This is the most basic Acceptor, that just accepts connections on the specified Port like a normal Webserver would, hence the name.

## Setup
### CLI
To enable the Webserver-Acceptor simply pass `--webserver {port}` as an extra argument when starting Tunneload.

## TLS
To enable TLS for this acceptor, all you need to do is add `.tls` at the end of the arguments and they will then only apply to the TLS-Version, for example `--webserver` becomes `--webserver.tls`.