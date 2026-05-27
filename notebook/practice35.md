# EXPERIMENT KUBERNETES

## REFERENCES

https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs

https://www.youtube.com/watch?v=31zmixfHqyY&list=PLn6POgpklwWo6wiy2G3SjBubF6zXjksap

## PRACTICE #35 - KUBERNETES - KIND - UBUNTU 24

[![Kubernetes](img/kubernetes.webp "Kubernetes")](https://kubernetes.io)1
[![Kind](img/kind.webp "Kind")](https://kind.sigs.k8s.io)0
[![Ubuntu](img/ubuntu.webp "Ubuntu")](https://ubuntu.com)24

```bash
$ kubectl explain cronjobs --output=plaintext-openapiv2
|...|

$ kubectl explain cronjobs.spec --output=plaintext-openapiv2
|...|
```

```bash
$ kubectl create cronjob alpine --dry-run=client --image=alpine:latest --output=yaml \
--schedule='* * * * *' -- sleep 30 | yq '.spec.jobTemplate.metadata.labels.cronjob-name = "alpine"' |
kubectl-neat | tee cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: alpine
spec:
  jobTemplate:
    metadata:
      labels:
        cronjob-name: alpine
      name: alpine
    spec:
      template:
        spec:
          containers:
          - command:
            - sleep
            - "30"
            image: alpine:latest
            name: alpine
          restartPolicy: OnFailure
  schedule: '* * * * *'

$ kubeconform -verbose cronjob.yaml
cronjob.yaml - CronJob alpine is valid

$ kubectl apply --filename=cronjob.yaml
cronjob.batch/alpine created

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     0        <none>          9s

$ kubectl get jobs --label=cronjob-name=alpine
No resources found in default namespace.

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     1        4s              18s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS    COMPLETIONS   DURATION   AGE
alpine-29665319   Running   0/1           6s         6s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        35s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     0        45s             59s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     1        5s              79s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        69s
alpine-29665320   Running    0/1           9s         9s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        96s
alpine-29665320   Complete   1/1           34s        36s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     0        46s             2m

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     1        7s              2m21s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        2m9s
alpine-29665320   Complete   1/1           34s        69s
alpine-29665321   Running    0/1           9s         9s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        2m35s
alpine-29665320   Complete   1/1           34s        95s
alpine-29665321   Complete   1/1           34s        35s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     0        45s             2m59s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     1        1s              3m15s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665319   Complete   1/1           33s        3m6s
alpine-29665320   Complete   1/1           34s        2m6s
alpine-29665321   Complete   1/1           34s        66s
alpine-29665322   Running    0/1           6s         6s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665320   Complete   1/1           34s        2m36s
alpine-29665321   Complete   1/1           34s        96s
alpine-29665322   Complete   1/1           34s        36s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     False     1        11s             4m14s

$ kubectl patch cronjob alpine --patch='{"spec" : {"suspend" : true}}'
cronjob.batch/alpine patched

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     True      1        27s             4m30s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     True      0        47s             4m40s

$ kubectl get cronjobs.batch alpine
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
alpine   * * * * *   <none>     True      0        96s             5m39s

$ kubectl get jobs --selector=cronjob-name=alpine
NAME              STATUS     COMPLETIONS   DURATION   AGE
alpine-29665321   Complete   1/1           34s        4m22s
alpine-29665322   Complete   1/1           34s        3m22s
alpine-29665323   Complete   1/1           33s        2m22s

$ kubectl delete --filename=cronjob.yaml
cronjob.batch "alpine" deleted from default namespace

$ rm --verbose cronjob.yaml
removed 'cronjob.yaml'
```

&nbsp;

`-`

[![Monster](https://avatars.githubusercontent.com/u/47848582?s=96&v=4 "Boo!")](../README.md)
