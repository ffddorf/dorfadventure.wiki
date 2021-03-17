## Jitsi on Kubernetes

- basically works
- question is how UDP works on Ingress
- Nginx ingress controller can handle that [see docs](https://kubernetes.github.io/ingress-nginx/user-guide/exposing-tcp-udp-services/)

## Work Adventure

- 2 patches submitted to upstream
- patches from rC3 arrived upstream as well
- production-ready docker-compose file [here](https://github.com/thecodingmachine/workadventure/blob/develop/contrib/docker/docker-compose.prod.yaml)
- things look way better now :)

## Kubernetes Cluster

- base image for K3OS with Packer
- will try to automate K3OS installation via ISO
- cluster creation and join should work with cloud-init
- cert-manager for certificate lifecycle
- question is how to distribute credentials for deployment

## Roadmap

- one repository on GitHub that contains:
  - Terraform code to create the K8S cluster
  - Dynamic configuration of the Terraform K8S provider
  - Deployments of all our services with that provider
- everybody can create PRs to change the provisioning/deployment
- no SSH needed ;)
- begin with a Hello World deployment
- when Hello World works, add WA and Jitsi deployments

## Ideas
 
- for now, everything is stateless - no worries about storage and databases
- though login and monitoring will need some kind of storage
- keycloak might be cool for logins, or maybe [gotrue](https://github.com/netlify/gotrue)
