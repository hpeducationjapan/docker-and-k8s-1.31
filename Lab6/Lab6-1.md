## Lab6 Kubernetes Install 

**時間:60分**

**目的:**

このラボを完了すると、次のことができるようになります。  
•	kubeadmを使用したkubernetesクラスターのインストール

**Notices:**

•	Master NodeはDocker Labで使っていたVMなのでDocker Install済みです。  
•	Worker NodeはDocker Installから実施します。  

  
<br>
<br>

## Task1<br>Kubernetes Cluster Master Node Setup  

**1) rootにスイッチします**
```
student@cp:~$ sudo -i
[sudo] password for student:
root@cp:~#
```

**2) swap を無効化していない場合は、無効化してください。クラウドプロバイダーは、swap をイメージ内で無効化しています。**
```
root@cp:~# swapoff -a
```

**3) モジュールが利用可能になるよう、ロードします。**
```
root@cp:~# modprobe overlay
root@cp:~# modprobe br_netfilter

```

**4) Kernel のネットワークを、必要なトラフィックを許可するように更新します。復帰文字の後もコマンドが続くことを示すため、シェ
ルが大なり記号 (>) を付加することに注意して下さい。**
```
root@cp:~# cat << EOF | tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```

**5) 変更が現在のカーネルでも利用されるようにします。**
```
root@cp:~# sysctl --system


* Applying /etc/sysctl.d/10-console-messages.conf ...
kernel.printk = 4 4 1 7
* Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
* Applying /etc/sysctl.d/10-kernel-hardening.conf ...
kernel.kptr_restrict = 1
< 省略 >
```

**6) ソフトウェアのインストールに必要な鍵をインストールします**
```
root@cp:~# sudo mkdir -p /etc/apt/keyrings

root@cp:~# curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

root@cp:~# echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


```

**7) 通常はこのタイミングでcontainerdのInstallが必要ですが、このVMはInstall済みなので設定変更のみを行います**
```
root@cp:~# containerd config default | tee /etc/containerd/config.toml

root@cp:~# sed -e 's/SystemdCgroup = false/SystemdCgroup = true/g' -i /etc/containerd/config.toml

root@cp:~# systemctl restart containerd


Reading package lists... Done
Building dependency tree
Reading state information... Done
The following packages were automatically installed and are no longer required:
< 省略 >


```


**8) Kubernetes 用に新しいリポジトリを追加します。/etc/apt/sources.list.d/kubernetes.list を作成して1行追加します。**
```
root@cp:~# vim /etc/apt/sources.list.d/kubernetes.list

deb http://apt.kubernetes.io/ kubernetes-xenial main
```
[kubernetes.list](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab5/labfiles/kubernetes.list)


**9) パッケージ用に GPG キーを追加します**
```
root@cp:~# curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -

OK

```

**10) 記述したリポジトリを更新します。これにより、新しく追加したリポジトリ情報をダウンロードするようになります。**
```
root@cp:~# apt-get update

Hit:1 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal InRelease
Hit:2 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-updates InRelease
Hit:3 http://ap-northeast-1.ec2.archive.ubuntu.com/ubuntu focal-backports InRelease
Hit:5 http://security.ubuntu.com/ubuntu focal-security InRelease
Get:4 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [9383 B]
Get:6 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 Packages [50.9 kB]
Fetched 60.3 kB in 1s (41.7 kB/s)
Reading package lists... Done

```

**11) kubeadm, kubelet, kubectl ソフトウェアをインストールします。頻繁にリリースされているので、コマンドラインでイコールサイン (=) とバージョン情報を省けば、最新のリリースをインストールできます。ここではバージョン1.26.1を指定します。**
```
root@cp:~# apt-get install -y kubeadm=1.26.1-00 kubelet=1.26.1-00 kubectl=1.26.1-00

Reading package lists... Done
Building dependency tree
Reading state information... Done
...
```

**12) バージョンを固定します**
```
root@cp:~# apt-mark hold kubelet kubeadm kubectl

kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
```

**13) 7hostsファイルのsetXX-masterにk8scpエイリアスを追加します**
```
root@cp:~# vi /etc/hosts

例：
10.0.0.30       set99-master k8scp
```

**14) kubaadm-config.yamlを作成します。kubernetesVersionはインストールしたkubeadmのバージョンと同じにします。**
```
root@cp:~# vi kubeadm-config.yaml
```
[kubaadm-config.yaml](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab5/labfiles/%23%20vi%20kubaadm-config.yaml)

**9) Clusterを構成します。ログを保存するためteeを利用します。**
```
# kubeadm init --config=kubeadm-config.yaml --upload-certs | tee kubeadm-init.out

[init] Using Kubernetes version: v1.21.1
[preflight] Running pre-flight checks
        [WARNING IsDockerSystemdCheck]: detected "cgroupfs" as the Docker cgroup driver. The recommended driver is "systemd". Please follow the guide at https://kubernetes.io/docs/setup/cri/
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action in beforehand using 'kubeadm config images pull'
[certs] Using certificateDir folder "/etc/kubernetes/pki"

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

  kubeadm join k8scp:6443 --token 46fq07.eaiu2i7dnh8aq4zw \
        --discovery-token-ca-cert-hash sha256:a396a9d25724a67aae636bc55d83e9e11c337bbc6bce41ac950e6aa6bc0f845a \
        --control-plane --certificate-key 8b384f7e5ff1df7212afa31c9114992c995c24ca64e7575fbf8639e97f4da106

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If necessary, you can use
kubeadm init phase upload-certs --upload-certs to reload certs afterward.

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join k8scp:6443 --token 46fq07.eaiu2i7dnh8aq4zw \
        --discovery-token-ca-cert-hash sha256:a396a9d25724a67aae636bc55d83e9e11c337bbc6bce41ac950e6aa6bc0f845a
```
この後実施するコマンドが表示されています。また、最後に表示されるJoinコマンドをメモしておいてください。ワーカーノードの追加で使用します。
<br>

**10) rootユーザーから抜けます**
```
# exit

logout
```

**11) studentアカウントでクラスター管理ができるように設定を行います。これはログに含まれています。**
```
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**12) Calicoネットワークプラグインの設定ファイルをダウンロードします**
```
$ wget https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/raw/master/Lab6/labfiles/calico.yaml


--2023-02-13 14:45:32--  https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/raw/master/Lab6/labfiles/calico.yaml
Resolving gitlab.com (gitlab.com)... 172.65.251.78, 2606:4700:90:0:f22e:fbec:5bed:a9b9
Connecting to gitlab.com (gitlab.com)|172.65.251.78|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 235185 (230K) [text/plain]
Saving to: ‘calico.yaml’

calico.yaml                      [==========================>] 229.67K  1.25MB/s    in 0.2s

2023-02-13 14:45:34 (1.25 MB/s) - ‘calico.yaml’ saved [235185/235185]
```

**13) calicoをインストールします**
```
$ kubectl apply -f calico.yaml

configmap/calico-config created
customresourcedefinition.apiextensions.k8s.io/bgpconfigurations.crd.projectcalico.org created
...
serviceaccount/calico-kube-controllers created
Warning: policy/v1beta1 PodDisruptionBudget is deprecated in v1.21+, unavailable in v1.25+; use policy/v1 PodDisruptionBudget
poddisruptionbudget.policy/calico-kube-controllers created
```

**14) Podが1/1で起動している事を確認します。全て起動するまで数分待つかもしれません。**
```
$ kubectl get pods --all-namespaces

NAMESPACE     NAME                                      READY    STATUS      RESTARTS   AGE
kube-system   calico-kube-controllers-5d995d45d6-g2qzw  1/1      Running     0          45s
kube-system   calico-node-8rhbc                         1/1      Running     0          45s
kube-system   coredns-558bd4d5db-llmt5                  1/1      Running     0          8m44s
kube-system   coredns-558bd4d5db-p8dck                  1/1      Running     0          8m44s
kube-system   etcd-set99-master                         1/1      Running     0          8m58s
kube-system   kube-apiserver-set99-master               1/1      Running     0          8m58s
kube-system   kube-controller-manager-set99-master      1/1      Running     0          8m58s
kube-system   kube-proxy-qhcvb                          1/1      Running     0          8m44s
kube-system   kube-scheduler-set99-master               1/1      Running     0          8m58s
```

**15) NodeがReadyである事を確認します**
```
$ kubectl get nodes

NAME           STATUS   ROLES                  AGE    VERSION
set99-master   Ready    control-plane,master   10m    v1.21.1
```

**16) bashの自動補完機能を設定します**
```
$ sudo apt-get install bash-completion -y

Reading package lists... Done
Building dependency tree
Reading state information... Done
bash-completion is already the newest version (1:2.10-1ubuntu1).
bash-completion set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
```

**17) ログアウトしてログインし直します**
```
$ source <(kubectl completion bash)
$ echo "source <(kubectl completion bash)" >> $HOME/.bashrc

自動補完の確認をしましょう
kubectl des<Tab> n<Tab><Tab>
```
<br>
<br>

以上でマスターノードのセットアップが完了しました。  
<br>
[Next](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab6/Lab6-2.md)
