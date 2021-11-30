## Task2<br>Deployment  

**1) Deploymentのマニフェストを作成します。Nginxイメージを使ってレプリカ数を3にします。**
```
master:~$ vi deployment.yaml
```
[deployment.yaml](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab8/labfiles/deployment.yaml)

**2) Deploymentを作成します**
```
master:~$ kubectl apply -f deployment.yaml

deployment.apps/frontend created
```

**3) 作成されたDeploymentとReplicaSetとPodの状態を確認します。名前をみてみましょう。**
```
master:~$ kubectl get deployment

master:~$ kubectl get rs

NAME                  DESIRED   CURRENT   READY   AGE
frontend-66b6c48dd5   3         3         3       8s

master:~$ kubectl get pods

NAME                        READY   STATUS    RESTARTS   AGE
frontend-66b6c48dd5-2ncxr   1/1     Running   0          5s
frontend-66b6c48dd5-dv992   1/1     Running   0          5s
frontend-66b6c48dd5-vj2wf   1/1     Running   0          5s
```

**4) Deploymentでもスケールを変更できます**
```
master:~$ kubectl scale deployment frontend --replicas=4

deployment.apps/frontend scaled

master:~$ kubectl get pods

NAME                        READY   STATUS    RESTARTS   AGE
frontend-66b6c48dd5-2ncxr   1/1     Running   0          6m35s
frontend-66b6c48dd5-dv992   1/1     Running   0          6m35s
frontend-66b6c48dd5-m8bkh   1/1     Running   0          7s
frontend-66b6c48dd5-vj2wf   1/1     Running   0          6m35s
```

**5) Deploymentが管理しているReplicaSetを使ってスケールサイズを変更してみます**
```
master:~$ kubectl scale rs frontend-66b6c48dd5 --replicas=3

replicaset.apps/frontend-66b6c48dd5 scaled
```

**6) コマンドは実行されましたが、Podの数を見てみましょう。Pod Nameの変化も確認してみて下さい。**
```
master:~$ kubectl get pods

NAME                        READY   STATUS    RESTARTS   AGE
frontend-66b6c48dd5-2ncxr   1/1     Running   0          8m58s
frontend-66b6c48dd5-dv992   1/1     Running   0          8m58s
frontend-66b6c48dd5-vj2wf   1/1     Running   0          8m58s
frontend-66b6c48dd5-xddzb   1/1     Running   0          76s
```
<br>
何がおこったのでしょうか。  
ReplicaSetはPod数を3に戻すように1つのPodを削除しました。DaemonSetはPod数を4に保とうとするので、ReplicaSetのreplicas設定を4にもどしました。  

**7) Deploymentでレプリカ数を3に戻します**
```
master:~$ kubectl scale deployment frontend --replicas=3

deployment.apps/frontend scaled
```

**1) コンテナイメージを更新してみます。現在のコンテナイメージを確認します。**
```
master:~$ kubectl get deployments.apps -o wide

NAME       READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES         SELECTOR
frontend   3/3     3            3           16m   nginx        nginx:1.14.2   app=nginx

master:~$ kubectl get rs -o wide

NAME                  DESIRED   CURRENT   READY   AGE   CONTAINERS   IMAGES         SELECTOR
frontend-66b6c48dd5   3         3         3       17m   nginx        nginx:1.14.2   app=nginx,pod-template-hash=66b6c48dd5

master:~$ kubectl describe pod frontend-66b6c48dd5-2ncxr

Name:         frontend-66b6c48dd5-2ncxr
Namespace:    default
...
    Image:          nginx:1.14.2
...
```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```

**1) **
```

```
