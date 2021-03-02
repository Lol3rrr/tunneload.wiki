# Ingress-Configurator
Loads the Route-Configurations from the Kubernetes Ingress ressource

## Setup
### CLI
To enable the Kubernetes-Ingress-Configurator simply pass `--kube.ingress` as an extra argument when starting Tunneload.

#### Options
Key | Default | Description
--- | --- | ---
--kube.ingress | disabled | Enables the Ingress-Configurator
--kube.ingress.priority {new priority} | 100 | The Default priority assigend to all Routes loaded from the Ingress-Configurator

## Behaviour
### Priority
As there is no way to store or load any priority related information using Ingress-Routes, this Configurator assigns all Routes the same default priority, which is set to 100 by default but can be changed using the `--kube.ingress.priority {new priority}` CLI flag.