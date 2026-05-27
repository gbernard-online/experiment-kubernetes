# EXPERIMENT KUBERNETES

## REFERENCES

https://kubernetes.io/docs/concepts/workloads/controllers/job

https://www.youtube.com/watch?v=quvkAK9Ui_M&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap

## PRACTICE #34 - KUBERNETES - KIND - UBUNTU 24

[![Kubernetes](img/kubernetes.webp "Kubernetes")](https://kubernetes.io)1
[![Kind](img/kind.webp "Kind")](https://kind.sigs.k8s.io)0
[![Ubuntu](img/ubuntu.webp "Ubuntu")](https://ubuntu.com)24

```bash
$ kubectl explain jobs --output=plaintext-openapiv2
|...|

$ kubectl explain jobs.spec --output=plaintext-openapiv2
|...|
```

```bash
$ kubectl create job alpine --dry-run=client --image=alpine:latest --output=yaml -- sleep 60 |
kubectl-neat | tee job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: alpine
spec:
  template:
    spec:
      containers:
      - command:
        - sleep
        - "60"
        image: alpine:latest
        name: alpine
      restartPolicy: Never

$ kubeconform -verbose job.yaml
job.yaml - Job alpine is valid

$ kubectl apply --filename=job.yaml
deployment.apps/apache created

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/1           7s         7s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS    RESTARTS   AGE
alpine-vhp9f   1/1     Running   0          12s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-vhp9f   0/1     Completed   0          68s

$ kubectl get jobs.batch alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   1/1           67s        83s

$ kubectl delete jobs.batch alpine
job.batch "alpine" deleted from default namespace

$ rm --verbose job.yaml
removed 'job.yaml'
```

```bash
$ kubectl create job alpine --dry-run=client --image=alpine:latest --output=yaml -- sleep 60 |
yq 'with(.spec; .completions = 9 | .parallelism = 3 | .ttlSecondsAfterFinished = 60)' |
kubectl-neat | tee job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: alpine
spec:
  completions: 9
  parallelism: 3
  template:
    spec:
      containers:
      - command:
        - sleep
        - "60"
        image: alpine:latest
        name: alpine
      restartPolicy: Never

$ kubeconform -verbose job.yaml
job.yaml - Job alpine is valid

$ kubectl apply --filename=job.yaml
job.batch/alpine created

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/9           14s        14s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS    RESTARTS   AGE
alpine-k5gfq   1/1     Running   0          29s
alpine-rdggr   1/1     Running   0          29s
alpine-rqm79   1/1     Running   0          29s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      1 cluster-worker-green
      1 cluster-worker-red
      1 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   3/9           75s        75s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-4r4bm   1/1     Running     0          27s
alpine-5dnsp   1/1     Running     0          27s
alpine-k5gfq   0/1     Completed   0          91s
alpine-ngz9p   1/1     Running     0          27s
alpine-rdggr   0/1     Completed   0          91s
alpine-rqm79   0/1     Completed   0          91s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      2 cluster-worker-green
      2 cluster-worker-red
      2 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   6/9           2m15s      2m15s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-4r4bm   0/1     Completed   0          87s
alpine-5dnsp   0/1     Completed   0          87s
alpine-d95cr   1/1     Running     0          23s
alpine-k5gfq   0/1     Completed   0          2m31s
alpine-ngz9p   0/1     Completed   0          87s
alpine-r4mgf   1/1     Running     0          23s
alpine-rdggr   0/1     Completed   0          2m31s
alpine-rqm79   0/1     Completed   0          2m31s
alpine-z5jzz   1/1     Running     0          23s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName | sort | uniq --count
      3 cluster-worker-green
      3 cluster-worker-red
      3 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   3/12          85s        85s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-48m26   0/1     Completed   0          2m55s
alpine-6bj4q   0/1     Completed   0          111s
alpine-7szcf   0/1     Completed   0          108s
alpine-9bjn9   0/1     Completed   0          2m52s
alpine-cjgfb   0/1     Completed   0          3m59s
alpine-n4554   0/1     Completed   0          3m59s
alpine-nl7tz   1/1     Running     0          48s
alpine-tw5hs   0/1     Completed   0          2m54s
alpine-vxb27   1/1     Running     0          48s
alpine-xlwnh   0/1     Completed   0          3m59s
alpine-xxpjq   0/1     Completed   0          111s
alpine-z2dml   1/1     Running     0          44s

$ kubectl get jobs.batch alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   12/12         4m19s      4m21s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      3 cluster-worker-green
      3 cluster-worker-red
      3 cluster-worker-yellow

$ kubectl get jobs.batch
No resources found in default namespace.

$ kubectl get pods --selector=job-name=alpine
No resources found in default namespace.

$ rm --verbose job.yaml
removed 'job.yaml'
```

```bash
$ kubectl create job alpine --dry-run=client --image=alpine:latest --output=yaml -- sleep 60 |
yq 'with(.spec; .completions = 9 | .parallelism = 3 | .ttlSecondsAfterFinished = 60)' |
kubectl-neat | tee job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: alpine
spec:
  completions: 9
  parallelism: 3
  template:
    spec:
      containers:
      - command:
        - sleep
        - "60"
        image: alpine:latest
        name: alpine
      restartPolicy: Never
  ttlSecondsAfterFinished: 60

$ kubeconform -verbose job.yaml
job.yaml - Job alpine is valid

$ kubectl apply --filename=job.yaml
job.batch/alpine created

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/9           14s        14s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS    RESTARTS   AGE
alpine-k5gfq   1/1     Running   0          29s
alpine-rdggr   1/1     Running   0          29s
alpine-rqm79   1/1     Running   0          29s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      1 cluster-worker-green
      1 cluster-worker-red
      1 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   3/9           75s        75s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-4r4bm   1/1     Running     0          27s
alpine-5dnsp   1/1     Running     0          27s
alpine-k5gfq   0/1     Completed   0          91s
alpine-ngz9p   1/1     Running     0          27s
alpine-rdggr   0/1     Completed   0          91s
alpine-rqm79   0/1     Completed   0          91s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      2 cluster-worker-green
      2 cluster-worker-red
      2 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   6/9           2m15s      2m15s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-4r4bm   0/1     Completed   0          87s
alpine-5dnsp   0/1     Completed   0          87s
alpine-d95cr   1/1     Running     0          23s
alpine-k5gfq   0/1     Completed   0          2m31s
alpine-ngz9p   0/1     Completed   0          87s
alpine-r4mgf   1/1     Running     0          23s
alpine-rdggr   0/1     Completed   0          2m31s
alpine-rqm79   0/1     Completed   0          2m31s
alpine-z5jzz   1/1     Running     0          23s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName | sort | uniq --count
      3 cluster-worker-green
      3 cluster-worker-red
      3 cluster-worker-yellow

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   3/12          85s        85s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-48m26   0/1     Completed   0          2m55s
alpine-6bj4q   0/1     Completed   0          111s
alpine-7szcf   0/1     Completed   0          108s
alpine-9bjn9   0/1     Completed   0          2m52s
alpine-cjgfb   0/1     Completed   0          3m59s
alpine-n4554   0/1     Completed   0          3m59s
alpine-nl7tz   1/1     Running     0          48s
alpine-tw5hs   0/1     Completed   0          2m54s
alpine-vxb27   1/1     Running     0          48s
alpine-xlwnh   0/1     Completed   0          3m59s
alpine-xxpjq   0/1     Completed   0          111s
alpine-z2dml   1/1     Running     0          44s

$ kubectl get jobs.batch alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   12/12         4m19s      4m21s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      3 cluster-worker-green
      3 cluster-worker-red
      3 cluster-worker-yellow

$ kubectl get jobs.batch
No resources found in default namespace.

$ kubectl get pods --selector=job-name=alpine
No resources found in default namespace.

$ rm --verbose job.yaml
removed 'job.yaml'
```

```bash
$ kubectl create job alpine --dry-run=client --image=alpine:latest --output=yaml -- sleep 60 |
yq 'with(.spec; .completions = 3 | .completionMode = "Indexed"  | .ttlSecondsAfterFinished = 60)' |
kubectl-neat | tee job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: alpine
spec:
  completionMode: Indexed
  completions: 3
  template:
    spec:
      containers:
      - command:
        - sleep
        - "60"
        image: alpine:latest
        name: alpine
      restartPolicy: Never
  ttlSecondsAfterFinished: 60

$ kubeconform -verbose job.yaml
job.yaml - Job alpine is valid

$ kubectl apply --filename=job.yaml
job.batch/alpine created

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/3           8s         8s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS    RESTARTS   AGE
alpine-0-4nspp   1/1     Running   0          31s

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   1/3           67s        67s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS      RESTARTS   AGE
alpine-0-4nspp   0/1     Completed   0          82s
alpine-1-xns6k   1/1     Running     0          18s

$ kubectl get jobs.batch alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   2/3           2m13s      2m13s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS      RESTARTS   AGE
alpine-0-4nspp   0/1     Completed   0          2m30s
alpine-1-xns6k   0/1     Completed   0          86s
alpine-2-jdhn4   1/1     Running     0          22s

$ kubectl get jobs.batch alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   3/3           3m12s      3m16s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      3 cluster-worker-green

$ kubectl get jobs.batch
No resources found in default namespace.

$ kubectl get pods --selector=job-name=alpine
No resources found in default namespace.

$ rm --verbose job.yaml
removed 'job.yaml'
```

&nbsp;

`-`

[![Monster](https://avatars.githubusercontent.com/u/47848582?s=96&v=4 "Boo!")](../README.md)
