# Basic-Auth Middleware
This allows you to restrict access to any route using HTTP's Basic-Auth

## Setup
This will create a simple BasicAuth Middleware with the Name `Example-BasicAuth` with the `user` and `password`

### Generate User:Password combo using htpasswd
You first need to generate the Username:Password combo using htpasswd by running `htpasswd -nb user password`  
which will print out `user:$apr1$zlVriJPg$iGORacf71bVP5DzV89rW11` in this case

### File-Configurator
    middleware:
      - name: Example-BasicAuth
        BasicAuth: user:$apr1$zlVriJPg$iGORacf71bVP5DzV89rW11

### Traefik-Configurator
For Traefik, we will need to create a seperate Secret in this case to store the username-password combo, which then also needs to be base64 encoded. To do this you can modify the previous command used to generate the combo by adding `| openssl base64` to the end like so `htpasswd -nb user password | openssl base64`

#### Secret-Config
    apiVersion: v1
    kind: Secret
    metadata:
      name: authsecret
      namespace: default
    data:
      users: dXNlcjokYXByMSRibW5LVWNXQSQ0Z2F0QzJTa3E5Uy9RZnptbE9SM0owCgo=

#### Middleware-Config
    apiVersion: traefik.containo.us/v1alpha1
    kind: Middleware
    metadata:
      name: Example-BasicAuth
    spec:
      basicAuth:
        secret: authsecret

## Behaviour
This middleware will not intercept any Request going to the routes it is applied to and will check if the needed authorization headers are set on the request. If they are not, the request will be stopped before being forwarded to the target service and instead will respond with an Authentication Response that prompts the requesting side for the correct Username and password combo.