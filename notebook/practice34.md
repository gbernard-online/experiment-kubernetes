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
  ttlSecondsAfterFinished: 60

$ kubeconform -verbose job.yaml
job.yaml - Job alpine is valid

$ kubectl apply --filename=job.yaml
job.batch/alpine created

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/9           7s         7s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS    RESTARTS   AGE
alpine-gxlmp   1/1     Running   0          18s
alpine-pcswf   1/1     Running   0          18s
alpine-tl77j   1/1     Running   0          18s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      1 cluster-worker-green
      1 cluster-worker-red
      1 cluster-worker-yellow

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   3/9           67s        67s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-86hsk   1/1     Running     0          14s
alpine-gxlmp   0/1     Completed   0          78s
alpine-jr5sb   1/1     Running     0          14s
alpine-nvg9m   1/1     Running     0          14s
alpine-pcswf   0/1     Completed   0          78s
alpine-tl77j   0/1     Completed   0          78s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      2 cluster-worker-green
      2 cluster-worker-red
      2 cluster-worker-yellow

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   6/9           2m11s      2m11s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-86hsk   0/1     Completed   0          82s
alpine-bh82b   1/1     Running     0          17s
alpine-gxlmp   0/1     Completed   0          2m26s
alpine-jr5sb   0/1     Completed   0          82s
alpine-kslsx   1/1     Running     0          17s
alpine-nvg9m   0/1     Completed   0          82s
alpine-pcswf   0/1     Completed   0          2m26s
alpine-rqrzz   1/1     Running     0          17s
alpine-tl77j   0/1     Completed   0          2m26s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      3 cluster-worker-green
      3 cluster-worker-red
      3 cluster-worker-yellow

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   9/9           3m13s      3m16s

$ kubectl get pods --selector=job-name=alpine
NAME           READY   STATUS      RESTARTS   AGE
alpine-86hsk   0/1     Completed   0          2m23s
alpine-bh82b   0/1     Completed   0          78s
alpine-gxlmp   0/1     Completed   0          3m27s
alpine-jr5sb   0/1     Completed   0          2m23s
alpine-kslsx   0/1     Completed   0          78s
alpine-nvg9m   0/1     Completed   0          2m23s
alpine-pcswf   0/1     Completed   0          3m27s
alpine-rqrzz   0/1     Completed   0          78s
alpine-tl77j   0/1     Completed   0          3m27s

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   9/9           4m06s      4m09s

$ kubectl get jobs.batch --selector=job-name=alpine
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

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   0/3           8s         8s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS    RESTARTS   AGE
alpine-0-4nspp   1/1     Running   0          31s

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   1/3           67s        67s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS      RESTARTS   AGE
alpine-0-4nspp   0/1     Completed   0          82s
alpine-1-xns6k   1/1     Running     0          18s

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS    COMPLETIONS   DURATION   AGE
alpine   Running   2/3           2m13s      2m13s

$ kubectl get pods --selector=job-name=alpine
NAME             READY   STATUS      RESTARTS   AGE
alpine-0-4nspp   0/1     Completed   0          2m30s
alpine-1-xns6k   0/1     Completed   0          86s
alpine-2-jdhn4   1/1     Running     0          22s

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   3/3           3m12s      3m16s

$ kubectl get pods --output=yaml --selector=job-name=alpine | yq .items[].spec.nodeName |
sort | uniq --count
      3 cluster-worker-green

$ kubectl get jobs.batch --selector=job-name=alpine
NAME     STATUS     COMPLETIONS   DURATION   AGE
alpine   Complete   9/9           4m05s      4m10s

$ kubectl get jobs.batch --selector=job-name=alpine
No resources found in default namespace.

$ kubectl get pods --selector=job-name=alpine
No resources found in default namespace.

$ rm --verbose job.yaml
removed 'job.yaml'
```

&nbsp;

`-`

[![Monster](https://avatars.githubusercontent.com/u/47848582?s=96&v=4 "Boo!")](../README.md)
