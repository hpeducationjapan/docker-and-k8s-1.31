# Lab1<br>Docker Install

**時間:30分**

**目的:**

Docker EngineのInstallを行います。  
studentユーザーでdockerコマンドが使用できるようにGroupに追加します。  
Installの詳細は以下を参照して下さい。  

https://docs.docker.com/engine/install/


**Notices:**

使用するUbuntuサーバーのログイン方法はインストラクターから提供します。  



**1) 各自アサインされたユーザーでUbuntuサーバーにログインします**

**2) 使用するリポジトリをInstallします**

```
$  sudo apt-get update  
$  sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release

```


**3) DockerオフィシャルのGPGキーを追加します**

```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

**4) 追加のRepositoryをセットします**

```
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```
**5) Docker EngineをInstallします**

```
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```

**6) Installの確認をします**

```
$ sudo docker run --rm hello-world
```

**7) studentユーザーをdockerグループへ追加します**

```
$ sudo usermod -aG docker $USER
```

**8) ログアウトして、ログインし直します**

**9) studentユーザーでdockerコマンドを確認します**

```
$ sudo docker run --rm hello-world
```

**10) 更にdockerコマンドを確認してみましょう**

```
$ docker run --rm docker/whalesay cowsay boo  
$ docker run --rm chuanwen/cowsay
```


以上でこのタスクは終了です。
