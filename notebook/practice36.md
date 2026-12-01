# EXPERIMENT KUBERNETES

## REFERENCES

https://github.com/kubernetes/ingress-nginx  
https://kind.sigs.k8s.io/docs/user/ingress

https://www.youtube.com/watch?v=FPTGQQ0naHY&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap  
https://www.youtube.com/watch?v=s--UYSEc5Pk&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap

## PRACTICE #36 - KUBERNETES - KIND - UBUNTU 24

[![Kubernetes](img/kubernetes.webp "Kubernetes")](https://kubernetes.io)1
[![Kind](img/kind.webp "Kind")](https://kind.sigs.k8s.io)0
[![Ubuntu](img/ubuntu.webp "Ubuntu")](https://ubuntu.com)24

```bash
$ cat >kustomization.yaml <<EOF
patches:
- patch: |-
    - op: add
      path: /spec/template/spec/nodeSelector/node-role.kubernetes.io~1control-plane
      value: ''
  target:
    kind: Deployment
    name: ingress-nginx-controller
    namespace: ingress-nginx
resources:
- https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
EOF

$ kubectl apply --kustomize=.
namespace/ingress-nginx created
serviceaccount/ingress-nginx created
serviceaccount/ingress-nginx-admission created
role.rbac.authorization.k8s.io/ingress-nginx created
role.rbac.authorization.k8s.io/ingress-nginx-admission created
clusterrole.rbac.authorization.k8s.io/ingress-nginx unchanged
clusterrole.rbac.authorization.k8s.io/ingress-nginx-admission unchanged
rolebinding.rbac.authorization.k8s.io/ingress-nginx created
rolebinding.rbac.authorization.k8s.io/ingress-nginx-admission created
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx unchanged
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx-admission unchanged
configmap/ingress-nginx-controller created
service/ingress-nginx-controller created
service/ingress-nginx-controller-admission created
deployment.apps/ingress-nginx-controller created
job.batch/ingress-nginx-admission-create created
job.batch/ingress-nginx-admission-patch created
ingressclass.networking.k8s.io/nginx unchanged
validatingwebhookconfiguration.admissionregistration.k8s.io/ingress-nginx-admission configured

$ kubectl wait pods --for=condition=ready \
--namespace=ingress-nginx --selector=app.kubernetes.io/component=controller
pod/ingress-nginx-controller-5db8bc667-2qvdj condition met
```

```bash
$ kubectl explain ingresses --output=plaintext-openapiv2
|...|

$ kubectl explain ingresses.spec --output=plaintext-openapiv2
|...|

$ kubectl explain ingresses.spec.rules --output=plaintext-openapiv2
|...|

$ kubectl explain ingresses.spec.rules.http --output=plaintext-openapiv2
|...|

$ kubectl explain ingresses.spec.rules.http.paths --output=plaintext-openapiv2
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
pod/nginx-76fc9dc656-89f25
pod/nginx-76fc9dc656-8tct2
pod/nginx-76fc9dc656-c2jjs

$ kubectl expose deployment nginx --port=8080 --target-port=80
service/nginx exposed

$ kubectl get services nginx --output=wide
NAME    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE   SELECTOR
nginx   ClusterIP   10.96.111.33   <none>        8080/TCP   25s   app=nginx

$ curl --connect-timeout 5 --fail --show-error --silent 10.96.111.33:8080
curl: (7) Failed to connect to 10.96.111.33 port 8080 after 1 ms: Couldnʼt connect to server

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.111.33:8080
nginx-76fc9dc656-8tct2

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.111.33:8080
nginx-76fc9dc656-c2jjs

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.111.33:8080
nginx-76fc9dc656-89f25

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --show-error --silent 10.96.111.33:8080

$ kubectl create ingress nginx --dry-run=client --output=yaml --rule=nginx.localhost/=nginx:8080 |
kubectl-neat | tee ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx
spec:
  rules:
  - host: nginx.localhost
    http:
      paths:
      - backend:
          service:
            name: nginx
            port:
              number: 8080
        path: /
        pathType: Exact

$ kubectl apply --filename=ingress.yaml
ingress.networking.k8s.io/nginx created

$ kubectl get ingresses.networking.k8s.io nginx
NAME    CLASS    HOSTS             ADDRESS   PORTS   AGE
nginx   <none>   nginx.localhost             80      18s

$ host nginx.localhost
nginx.localhost has address 127.0.0.1
nginx.localhost has IPv6 address ::

docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --ipv6 --show-error --silent nginx.localhost
curl: (7) Failed to connect to nginx.localhost port 80 after 0 ms: Could not connect to server

$ docker exec cluster-control-plane \
curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-8tct2

$ curl --connect-timeout 5 --fail --ipv6 --show-error --silent nginx.localhost
curl: (7) Failed to connect to nginx.localhost port 80 after 0 ms: Couldnʼt connect to server

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-c2jjs

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-89f25

$ curl --connect-timeout 5 --fail --ipv4 --show-error --silent nginx.localhost
nginx-76fc9dc656-8tct2

$ kubectl logs --namespace=ingress-nginx --selector=app.kubernetes.io/name=ingress-nginx
|...|

$ kubectl delete --filename=ingress.yaml
ingress.networking.k8s.io "nginx" deleted from default namespace

$ kubectl delete services nginx
service "nginx" deleted from default namespace

$ kubectl delete deployments.apps nginx
deployment.apps "nginx" deleted from default namespace

$ rm --verbose ingress.yaml
removed 'ingress.yaml'
```

```bash
$ kubectl delete namespaces ingress-nginx
namespace "ingress-nginx" deleted

$ rm --verbose kustomization.yaml
removed 'kustomization.yaml'
```

&nbsp;

`-`

[![Monster](https://avatars.githubusercontent.com/u/47848582?s=96&v=4 "Boo!")](../README.md)
