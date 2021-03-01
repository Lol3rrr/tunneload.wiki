# CORS Middleware
This is used to configure any CORS related stuff for your sites/rules

## Setup
This will create a simple CORS Middleware with the Name `Example-CORS`

### File-Configurator
    middleware:
      - name: Example-CORS
        CORS:
            origins:
                - http://localhost
            max_age: 132
            credentials: true
            methods:
                - GET
                - POST
            headers:
                - Authorization

### Kubernetes-Traefik-Configurator
*There is no way to diretly configure this Middleware using the Traefik-Bindings*

## Behaviour
This Middleware is supposed to handle all the CORS related needs, by being easy to configure and it then applies all the Headers and rules
accordingly for each Request that it is applied to.

## Structure
The CORS consists of several different parts that can be configured:
name | description
--- | ---
origins | A List of Origins that are allowed by this Middleware
max_age | Specifies the Max-Age Header, which tells the Client for how long this CORS response can be cached
credentials | Whether or not Credentials are allowed to be send in a CORS Request
methods | A List of Methods that are allowed by this Middleware
headers | A List of Headers that are allowed by this Middleware