## Task2<br>Kubernetes Cluster Worker Node Setup  

**1) ワーカーノードにログインしてrootにスイッチします**
```
worker:~$ sudo -i
[sudo] password for student:
```

**2) OSをアップデートします**
```
worker:~# apt-get update && apt-get upgrade -y

※キーボード選択画面が表示された場合、矢印キー、Tabキーを使って選択してください。
※clud.cfgに関する質問が表示されたらDefaultを選択（そのままenter）を選択してください。
以下のような表示です。

Configuration file '/etc/cloud/cloud.cfg'
 ==> Modified (by you or by a script) since installation.
 ==> Package distributor has shipped an updated version.
   What would you like to do about it ?  Your options are:
    Y or I  : install the package maintainer's version
    N or O  : keep your currently-installed version
      D     : show the differences between the versions
      Z     : start a shell to examine the situation
 The default action is to keep your current version.
*** cloud.cfg (Y/I/N/O/D/Z) [default=N] ?  <==default

```

**3) コントロールプレーンノードと同様の手順で必要なソフトウェア及びcontainerdをインストールします。**
```
worker:~# apt install curl apt-transport-https vim git wget gnupg2 \
software-properties-common ca-certificates uidmap -y

worker:~# swapoff -a

worker:~# modprobe overlay

worker:~# modprobe br_netfilter

worker:~# cat << EOF | tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF


worker:~# sysctl --system

worker:~# mkdir -p /etc/apt/keyrings

worker:~# curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
| sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

worker:~# echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


worker:~# apt-get update && apt-get install containerd.io -y

worker:~# containerd config default | tee /etc/containerd/config.toml

worker:~# sed -e 's/SystemdCgroup = false/SystemdCgroup = true/g' \
-i /etc/containerd/config.toml

worker:~# systemctl restart containerd


```

**4) aptのパッケージ一覧を更新し、Kubernetesのaptリポジトリを利用するのに必要なパッケージをインストールします。**
```
worker:~# apt-get install curl apt-transport-https vim git wget gnupg2 \
software-properties-common apt-transport-https ca-certificates socat -y
```

**5) Kubernetesパッケージリポジトリーの公開署名キーをダウンロードします。**
```
worker:~# curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

```
**6) 適切なKubernetes aptリポジトリを追加します**
```
 worker:~# echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list

```
**7) 記述したリポジトリを更新します**
```
worker:~# apt-get update

Hit:1 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal InRelease
Hit:2 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-updates InRelease
Hit:3 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-backports InRelease
Hit:5 http://security.ubuntu.com/ubuntu focal-security InRelease
Get:4 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [9383 B]
Get:6 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 Packages [50.9 kB]
Fetched 60.3 kB in 1s (41.7 kB/s)
Reading package lists... Done
```

**8) kubeadm, kubelet, kubectl ソフトウェアをインストールします**
```
worker:~# apt-get -y install kubelet=1.31.1-1.1 kubeadm=1.31.1-1.1 kubectl=1.31.1-1.1

Reading package lists... Done
Building dependency tree
Reading state information... Done
...
```

**9) バージョンを固定します**
```
worker:~#  apt-mark hold kubelet kubeadm kubectl

kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
```

**10) コントロールプレーンノード設定時に表示されたJoinコマンドを実行します**
```
worker:~# kubeadm join 160.251.173.228:6443 --token 01kitn.7tph1zpzgzniemah \
        --discovery-token-ca-cert-hash sha256:cfa4caab073ab7372d4133f310c2879432376e8963a81a1f8a8399a9e986f131


[preflight] Running pre-flight checks
[preflight] Reading configuration from the cluster...
[preflight] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
[kubelet-check] The kubelet is healthy after 500.789627ms
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap

This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.

```

**11) rootユーザーから抜けます**
```
worker:~# exit

logout
```

**12) コントロールプレーンノードに戻りクラスターノードが追加されてReadyになっている事を確認します。数分待つかもしれません。**
```
cp:~$ kubectl get nodes

NAME           STATUS   ROLES                  AGE    VERSION
set99-cp       Ready    control-plane,cp       35m    v1.31.1
set99-worker   Ready    <none>                 75s    v1.31.1
```

**13) この後の演習のためTaintを削除します**
```
cp:~$ kubectl describe node | grep -i taint

Taints:             node-role.kubernetes.io/cp:NoSchedule
Taints:             <none>

cp:~$ kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule-

node/set99-cp untainted
error: taint "node-role.kubernetes.io/control-plane:NoSchedule" not found

cp:~$ kubectl describe node | grep -i taint

Taints:             <none>
Taints:             <none>
```

**14) セットアップは完了しました。動作確認しましょう。**
```
cp:~$ kubectl run whaleme --image=docker/whalesay --restart=Never --rm -it  -- sh -c "cowsay Hello!"

 ________
< Hello! >
 --------
    \
     \
      \
                    ##        .
              ## ## ##       ==
           ## ## ## ##      ===
       /""""""""""""""""___/ ===
  ~~~ {~~ ~~~~ ~~~ ~~~~ ~~ ~ /  ===- ~~~
       \______ o          __/
        \    \        __/
          \____\______/


最初の実行時に以下が表示されたらEnterキーで抜けて再度実行してみてください。
If you don't see a command prompt, try pressing enter.


cp:~$ kubectl run whaleme --image=docker/whalesay --restart=Never --rm -it  -- sh -c "cowsay -f elephant Hello!"
cp:~$ kubectl run whaleme --image=docker/whalesay --restart=Never --rm -it  -- sh -c "cowsay -f dragon-and-cow Hello!"
```
<br>
<br>
以上でこのラボは終了です。  

<br>

[Top](https://gitlab.com/hpe-education-japan/docker-and-kubernetes-1.31)
