# K8s-Traefik-Configurator
Loads all the Configuration from Kubernetes CRDs used by Traefik.

## Setup
### CLI
To enable the Kubernetes-Traefik-Configurator simply pass `kube.traefik` as an extra argument when starting Tunneload.

## Behaviour
### Problems
This Configurator attempts to load all the CRDs related to Traefik-Configuration. However the internal structure and the Feature-Set of Tunneload is different to Traefik, which can sometimes cause Problems with incorrect parsing of Configurations or missing Configurations.

## Purpose
This Configurator is mainly supposed to be used as a temporary bridge/solution when switching from Traefik to Tunneload.