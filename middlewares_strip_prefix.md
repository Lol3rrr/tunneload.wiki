# Strip-Prefix Middleware
This is used to remove a given Prefix of a request before forwarding it to the specified Service

## Setup
This will create a simple StripPrefix Middleware with the Name `Example-Strip-Prefix` that will remove the Prefix `/test/path/`
### File-Configurator
    middleware:
      - name: Example-Strip-Prefix
        RemovePrefix: /test/path/

### Kubernetes-Traefik-Configurator
    apiVersion: traefik.containo.us/v1alpha1
    kind: Middleware
    metadata:
      name: Example-Strip-Prefix
    spec:
      stripPrefix:
        prefixes:
          - /test/path/

## Behaviour
This middleware will remvoe the specified Prefix from every Request it is applied to, as long as the Request-Path matches the prefix. 
However it will still preserve some basic structure
### Preserved Struture:
* All Paths will still have a leading `/`
  * Removing `/path/` from `/path/test` will produce the path `/test`