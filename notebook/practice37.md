# EXPERIMENT KUBERNETES

## REFERENCES

https://gateway-api.sigs.k8s.io/reference/api-types/gateway  
https://gateway-api.sigs.k8s.io/reference/api-types/httproute  
https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway  
https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-crd

https://www.youtube.com/watch?v=7Rr_mtpzQGA&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap  
https://www.youtube.com/watch?v=Y2piUwxXiJQ&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap

## PRACTICE #37 - KUBERNETES - KIND - UBUNTU 24

[![Kubernetes](img/kubernetes.webp "Kubernetes")](https://kubernetes.io)1
[![Kind](img/kind.webp "Kind")](https://kind.sigs.k8s.io)0
[![Ubuntu](img/ubuntu.webp "Ubuntu")](https://ubuntu.com)24

```bash
$ helm repo add traefik https://traefik.github.io/charts
"traefik" has been added to your repositories

$ kubectl get customresourcedefinitions.apiextensions.k8s.io

$ helm show readme traefik/traefik | fgrep --max-count=1 gateway-api
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml

$ kubectl apply \
--filename=https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
customresourcedefinition.apiextensions.k8s.io/backendtlspolicies.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/gatewayclasses.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/gateways.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/grpcroutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/httproutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/listenersets.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/referencegrants.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/tcproutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/tlsroutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/udproutes.gateway.networking.k8s.io created
validatingadmissionpolicy.admissionregistration.k8s.io/safe-upgrades.gateway.networking.k8s.io created
validatingadmissionpolicybinding.admissionregistration.k8s.io/safe-upgrades.gateway.networking.k8s.io created

$ kubectl get customresourcedefinitions.apiextensions.k8s.io --output=name
customresourcedefinition.apiextensions.k8s.io/backendtlspolicies.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/gatewayclasses.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/gateways.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/grpcroutes.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/httproutes.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/listenersets.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/referencegrants.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/tcproutes.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/tlsroutes.gateway.networking.k8s.io
customresourcedefinition.apiextensions.k8s.io/udproutes.gateway.networking.k8s.io

$ cat >values.yaml <<EOF
nodeSelector:
  node-role.kubernetes.io/control-plane: ""
tolerations:
- effect: NoSchedule
  key: node-role.kubernetes.io/control-plane
  operator: Exists
EOF

$ helm install traefik traefik/traefik --create-namespace --namespace=traefik \
--set=gateway.enabled=true --set=gateway.listeners.web.namespacePolicy.from=All \
--set=gateway.listeners.web.port=80 --set=gateway.listeners.web.protocol=HTTP \
--set=hostNetwork=true --set=ports.web.port=80 --set=ports.websecure.port=443 \
--set=providers.kubernetesGateway.enabled=true --set=service.enabled=false --values=values.yaml --wait
NAME: traefik
LAST DEPLOYED: Tue Dec  1 20:28:10 2026
NAMESPACE: traefik
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
traefik with docker.io/traefik:v3.8.0 has been deployed successfully on traefik namespace!

ℹ️ Gateway API CRDs are not shipped with this chart. Install or update them before deploying Traefik:
  kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.ya
ml

$ helm list --namespace=traefik --output=json | jq
[
  {
    "name": "traefik",
    "namespace": "traefik",
    "revision": "1",
    "updated": "2026-12-01 20:28:10.493220217 +0100 CET",
    "status": "deployed",
    "chart": "traefik-43.0.0",
    "app_version": "v3.8.0"
  }
]

$ kubectl get gateways.gateway.networking.k8s.io traefik-gateway --namespace=traefik --output=yaml |
kubectl-neat
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  annotations:
    meta.helm.sh/release-name: traefik
    meta.helm.sh/release-namespace: traefik
  labels:
    app.kubernetes.io/instance: traefik-traefik
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: traefik
    app.kubernetes.io/version: v3.8.0
    helm.sh/chart: traefik-43.0.0
  name: traefik-gateway
  namespace: traefik
spec:
  gatewayClassName: traefik
  listeners:
  - allowedRoutes:
      namespaces:
        from: All
    name: web
    port: 80
    protocol: HTTP
```

```bash
$ kubectl explain httproutes --output=plaintext-openapiv2
|...|

$ kubectl explain httproutes.spec --output=plaintext-openapiv2
|...|

$ kubectl explain httproutes.spec.parentRefs --output=plaintext-openapiv2
|...|

$ kubectl explain httproutes.spec.rules --output=plaintext-openapiv2
|...|
```

```bash
$ kubectl create deployment nginx --image=nginx:alpine --replicas=3 \
-- sh -c "hostname | tee /usr/share/nginx/html/index.html && nginx -g 'daemon off;'"
deployment.apps/nginx created

$ kubectl annotate deployments.apps nginx kubernetes.io/change-cause=nginx:alpine
deployment.apps/nginx annotated

$ kubectl rollout history deployment nginx
deployment.apps/nginx
REVISION  CHANGE-CAUSE
1         nginx:alpine

$ kubectl get pods --output=name --selector=app=nginx
pod/nginx-76fc9dc656-687gx
pod/nginx-76fc9dc656-ndmbb
pod/nginx-76fc9dc656-wfnw

$ kubectl expose deployment nginx --port=8080 --target-port=80
service/nginx exposed

$ kubectl get services nginx --output=wide
NAME    TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE   SELECTOR
nginx   ClusterIP   10.96.2.11   <none>        8080/TCP   33s   app=nginx

$ curl --connect-timeout 5 --fail --show-error --silent 10.96.2.11:8080
curl: (7) Failed to connect to 10.96.2.11 port 8080 after 1 ms: Couldnʼt connect to server

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.2.11:8080
nginx-76fc9dc656-wfnwj

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.2.11:8080
nginx-76fc9dc656-687gx

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.2.11:8080
nginx-76fc9dc656-ndmbb

$ echo 'apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx
spec:
  hostnames:
  - nginx.localhost
  parentRefs:
  - name: traefik-gateway
    namespace: traefik
    sectionName: web
  rules:
  - backendRefs:
    - name: nginx
      port: 8080
    matches:
    - path:
        type: Exact
        value: /' | kubectl-neat | tee httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx
spec:
  hostnames:
  - nginx.localhost
  parentRefs:
  - name: traefik-gateway
    namespace: traefik
    sectionName: web
  rules:
  - backendRefs:
    - name: nginx
      port: 8080
    matches:
    - path:
        type: Exact
        value: /

$ kubectl apply --filename=httproute.yaml
httproute.gateway.networking.k8s.io/nginx created

$ kubectl get httproutes.gateway.networking.k8s.io
NAME    HOSTNAMES             AGE
nginx   ["nginx.localhost"]   22s

$ host nginx.localhost
nginx.localhost has address 127.0.0.1
nginx.localhost has IPv6 address ::

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --ipv6 --show-error --silent nginx.localhost
nginx-76fc9dc656-wfnwj

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-ndmbb

$ curl --connect-timeout 5 --fail --ipv6 --show-error --silent nginx.localhost
curl: (7) Failed to connect to nginx.localhost port 80 after 0 ms: Couldnʼt connect to server

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-c2jjs

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-ndmbb

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-wfnwj

$ kubectl delete --filename=httproute.yaml
httproute.gateway.networking.k8s.io "nginx" deleted from default namespace

$ kubectl delete services nginx
service "nginx" deleted from default namespace

$ kubectl delete deployments.apps nginx
deployment.apps "nginx" deleted from default namespace

$ rm --verbose httproute.yaml
removed 'httproute.yaml'
```

```bash
$ helm delete traefik --namespace=traefik
release "traefik" uninstalled

$ kubectl delete namespaces traefik
namespace "traefik" deleted

$ kubectl get customresourcedefinitions.apiextensions.k8s.io --output=json |
jq '.items[] | select(.spec.group == "traefik.io" or .spec.group == "hub.traefik.io") | .metadata.name' |
xargs --no-run-if-empty kubectl delete customresourcedefinitions.apiextensions.k8s.io

$ rm --verbose values.yaml
removed 'values.yaml'

$ kubectl delete \
--filename=https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml

$ helm repo remove traefik
"traefik" has been removed from your repositories
```

&nbsp;

`-`

[![Monster](https://avatars.githubusercontent.com/u/47848582?s=96&v=4 "Boo!")](../README.md)
