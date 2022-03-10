# Notes 2022-03-09

## Working with Helm

Requirement is a running minikube with fluxCD installed.

We start with playing around with Helm and without Flux to switch to Flux later.

Install Helm first: https://helm.sh/docs/intro/install/

`helm repo` is used to add an existing helm repository.

We want to install Grafana as an example which is available at https://github.com/grafana/helm-charts .

`helm repo add grafana https://grafana.github.io/helm-charts` adds the repository.

`helm install my-release grafana/grafana` does the deployment.

`helm status my-release` show the status of the deployed helm chart.

~~~
╭─lix@sleepingcat ~ 
╰─$ helm status my-release     
NAME: my-release
LAST DEPLOYED: Wed Mar  9 18:55:04 2022
NAMESPACE: default
STATUS: deployed
REVISION: 1
NOTES:
1. Get your 'admin' user password by running:

   kubectl get secret --namespace default my-release-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

2. The Grafana server can be accessed via port 80 on the following DNS name from within your cluster:

   my-release-grafana.default.svc.cluster.local

   Get the Grafana URL to visit by running these commands in the same shell:

     export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=my-release" -o jsonpath="{.items[0].metadata.name}")
     kubectl --namespace default port-forward $POD_NAME 3000

3. Login with the password from step 1 and the username: admin
#################################################################################
######   WARNING: Persistence is disabled!!! You will lose your data when   #####
######            the Grafana pod is terminated.                            #####
#################################################################################
~~~

Then we tried the port forward as described and were able to conect to the Grafana Dashboard via a Webbrowser.

We can use `helm upgrade my-release grafana/grafana --set image.tag="8.4.3"` to update the image version to 8.4.3.
We picked this value from the `values.yaml` for this Helm Chart.

We changed the port-forward from referencing the Pod to referencing the Service and retried to connect via the Webbrowser.
Beware, we now have to map the port 80, as the Service is listening on that port.

`helm uninstall my_release` removes Grafana from our minikube.

## Deploying Helm via Flux

See https://fluxcd.io/docs/components/helm/

Create a HelmRepository
https://fluxcd.io/docs/components/source/helmrepositories/#spec-examples

We wrote a new Yaml file `grafana.yaml` to install Grafana via Flux.

~~~
---
apiVersion: v1
kind: Namespace
metadata:
  name: grafana
---
apiVersion: source.toolkit.fluxcd.io/v1beta1
kind: HelmRepository
metadata:
  name: grafana
  namespace: grafana
spec:
  url: https://grafana.github.io/helm-charts
  interval: 10m
---
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: grafana
  namespace: grafana
spec:
  interval: 5m
  chart:
    spec:
      chart: grafana
      version: "6.24.1"
      sourceRef:
        kind: HelmRepository
        name: grafana
        namespace: grafana
      interval: 1m
  upgrade:
    remediation:
      remediateLastFailure: true
  test:
    enable: true
  values:
    image:
      tag: "8.4.3"
~~~


