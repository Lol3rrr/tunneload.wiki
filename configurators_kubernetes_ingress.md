# Ingress-Configurator
Loads the Route-Configurations from the Kubernetes Ingress ressource

## Setup
### CLI
To enable the Kubernetes-Ingress-Configurator simply pass the `--kube.ingress` as an extra argument when starting Tunneload.

## Behaviour
### Priority
As there is no way to store or load any priority related information using Ingress-Routes, the default Priority for Routes that were loaded
from this Configurator is 100. Right now there is no way to change this default value