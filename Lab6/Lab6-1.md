## Lab6 Kubernetes Install 

**時間:60分**

**目的:**

このラボを完了すると、次のことができるようになります。  
•	kubeadmを使用したkubernetesクラスターのインストール

**Notices:**

•	cp NodeはDocker Labで使っていたVMなのでDocker Install済みです。  
•	Worker NodeはDocker Installから実施します。  

  
<br>
<br>

## Task1<br>Kubernetes Cluster cp Node Setup  

**1) rootにスイッチします**
```
$ sudo -i
[sudo] password for student:
#
```

**2) swap を無効化していない場合は、無効化してください。クラウドプロバイダーは、swap をイメージ内で無効化しています。**
```
# swapoff -a
```

**3) 必要なカーネルモジュールが利用可能になるよう、ロードします。**
```
# modprobe overlay
# modprobe br_netfilter

```

**4) Kernel のネットワークを、必要なトラフィックを許可するように更新します。**
```
# cat << EOF | tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```

**5) 変更が現在のカーネルでも利用されるようにします。**
```
# sysctl --system


* Applying /etc/sysctl.d/10-console-messages.conf ...
kernel.printk = 4 4 1 7
* Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
* Applying /etc/sysctl.d/10-kernel-hardening.conf ...
kernel.kptr_restrict = 1
< 省略 >
```

**6) 通常はこのタイミングでコンテナランタイム（containerd）のインストールが必要ですが、前の演習でインストール済みなので設定変更のみを行います**
```
# containerd config default | tee /etc/containerd/config.toml

# sed -e 's/SystemdCgroup = false/SystemdCgroup = true/g' -i /etc/containerd/config.toml

# systemctl restart containerd

```


**7) aptのパッケージ一覧を更新し、Kubernetesのaptリポジトリを利用するのに必要なパッケージをインストールします。**
```
# apt-get install curl apt-transport-https vim git wget gnupg2 software-properties-common apt-transport-https ca-certificates socat -y
```

**8) Kubernetesパッケージリポジトリーの公開署名キーをダウンロードします。**
```
# curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | sudo gpg --dearmor \
-o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
 
```

**9) 適切なKubernetes aptリポジトリを追加します。このリポジトリは、Kubernetes 1.31用のパッケージのみであることに注意してください。**
```
# echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list

```

**10) 記述したリポジトリを更新します。これにより、新しく追加したリポジトリ情報をダウンロードするようになります。**
```
# apt-get update

Hit:1 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal InRelease
Hit:2 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-updates InRelease
Hit:3 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-backports InRelease
Hit:5 http://security.ubuntu.com/ubuntu focal-security InRelease
Get:4 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [9383 B]
Get:6 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 Packages [50.9 kB]
Fetched 60.3 kB in 1s (41.7 kB/s)
Reading package lists... Done

```
[apt-get updateでエラーが出た場合](https://gitlab.com/hpe-education-japan/docker-and-kubernetes-1.31/-/blob/master/Lab6/labfiles/apt-get-lock-error.md?ref_type=heads)

<br>

**11) kubeadm, kubelet, kubectl ソフトウェアをインストールします。**
```
# apt-get -y install kubelet=1.31.1-1.1 kubeadm=1.31.1-1.1 kubectl=1.31.1-1.1

Reading package lists... Done
Building dependency tree
Reading state information... Done
...
```

**12) バージョンを固定します**
```
# apt-mark hold kubelet kubeadm kubectl

kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
```

**13) Kubernetes Clusterを構成します。**
```
# kubeadm init --kubernetes-version=1.31.1 --pod-network-cidr=192.168.0.0/16

[init] Using Kubernetes version: v1.31.1
[preflight] Running pre-flight checks
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action in beforehand using 'kubeadm config images pull'
W0327 11:03:01.787934   45481 checks.go:835] detected that the sandbox image "registry.k8s.io/pause:3.6" 
<省略>

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of the control-plane node running the following command on each as root:

  kubeadm join k8scp:6443 --token cxup0p.34rm64ihjyphxshp \
        --discovery-token-ca-cert-hash sha256:e34b162092f0d687da6c714885cbcf9d7592d68848a4782edf3a9555b4d44b09 \
        --control-plane --certificate-key 79e68b2a4cdbeb639cf1d9a2af8f076cf4d1263c246b7dc37e3dc49b116298cd

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If necessary, you can use
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join k8scp:6443 --token cxup0p.34rm64ihjyphxshp \
        --discovery-token-ca-cert-hash sha256:e34b162092f0d687da6c714885cbcf9d7592d68848a4782edf3a9555b4d44b09

```
この後実施するコマンドが表示されています。また、最後に表示されるJoinコマンドをメモしておいてください。ワーカーノードの追加で使用します。
<br>

**14) rootユーザーから抜けます**
```
# exit

logout
```

**15) studentアカウントでクラスター管理ができるように設定を行います。これはログに含まれています。**
```
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**16) Calicoネットワークプラグインをインストールします。**
```
$ kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml


namespace/tigera-operator created
customresourcedefinition.apiextensions.k8s.io/bgpconfigurations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/bgpfilters.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/bgppeers.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/blockaffinities.crd.projectcalico.org created
<省略>

```
```
$ kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/custom-resources.yaml


installation.operator.tigera.io/default created
apiserver.operator.tigera.io/default created
```

**17) calicoがインストールされるまで待ちます。以下のように表示されればOKです。数分待つかもしれません。**
```
$ kubectl get pods -n calico-system


NAME                                       READY   STATUS    RESTARTS   AGE
calico-kube-controllers-6844bf45cd-s2jpt   1/1     Running   0          81s
calico-node-7j8sc                          1/1     Running   0          81s
calico-typha-57b68cf564-vdzf9              1/1     Running   0          81s
csi-node-driver-9b8cw                      2/2     Running   0          81s

※ STATUSがRunninになっている
※ 確認できたら Ctrl/C で抜けてください。

```

**18) Podが1/1で起動している事を確認します。**
```
$ kubectl get pods --all-namespaces

NAMESPACE          NAME                                       READY   STATUS    RESTARTS   AGE
calico-apiserver   calico-apiserver-7f7b87cc54-6t9sd          1/1     Running   0          15m
calico-apiserver   calico-apiserver-7f7b87cc54-njkht          1/1     Running   0          15m
calico-system      calico-kube-controllers-6844bf45cd-s2jpt   1/1     Running   0          15m
calico-system      calico-node-7j8sc                          1/1     Running   0          15m
calico-system      calico-typha-57b68cf564-vdzf9              1/1     Running   0          15m
calico-system      csi-node-driver-9b8cw                      2/2     Running   0          15m
kube-system        coredns-7c65d6cfc9-rld4b                   1/1     Running   0          15m
kube-system        coredns-7c65d6cfc9-sxpx9                   1/1     Running   0          15m
kube-system        etcd-set0-cp                               1/1     Running   1          15m
kube-system        kube-apiserver-set0-cp                     1/1     Running   1          15m
kube-system        kube-controller-manager-set0-cp            1/1     Running   0          15m
kube-system        kube-proxy-p62hh                           1/1     Running   0          15m
kube-system        kube-scheduler-set0-cp                     1/1     Running   1          15m
tigera-operator    tigera-operator-76c4976dd7-c75lj           1/1     Running   0          15m
```

**19) NodeがReadyである事を確認します**
```
$ kubectl get nodes

NAME      STATUS   ROLES           AGE   VERSION
set0-cp   Ready    control-plane   16m   v1.31.1
```

**20) bashの自動補完機能を設定します**
```
$ sudo apt-get install bash-completion -y

Reading package lists... Done
Building dependency tree
Reading state information... Done
bash-completion is already the newest version (1:2.10-1ubuntu1).
bash-completion set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
```

**21) ログアウトしてログインし直します。その後以下を実行します。**
```
$ exit

$ source <(kubectl completion bash)
$ echo "source <(kubectl completion bash)" >> $HOME/.bashrc

自動補完の確認をしましょう
kubectl des<Tab> n<Tab><Tab>
```
<br>
<br>

以上でコントロールプレーンノードのセットアップが完了しました。  
<br>

[Next](https://gitlab.com/hpe-education-japan/docker-and-kubernetes-1.31/-/blob/master/Lab6/Lab6-2.md)  

[Top](https://gitlab.com/hpe-education-japan/docker-and-kubernetes-1.31)  


