# Lab1<br>Docker Install

**時間:20分**

**目的:**

Docker EngineのInstallを行います。  
studentユーザーでdockerコマンドが使用できるようにGroupに追加します。  
Installの詳細は以下を参照して下さい。  

https://docs.docker.com/engine/install/


**Notices:**

使用するUbuntuサーバーのログイン方法はインストラクターから提供します。  



**1) 各自アサインされたユーザーでUbuntuサーバーにログインします**

**2) Ubuntu OSをアップデートします**

```
$  sudo apt-get update  

```

**3) DockerをInstallします**

```
$  sudo apt-get install -y docker.io
```

**4) Installの確認をします**

```
$ sudo docker run --rm hello-world

```
**5) studentユーザーをdockerグループへ追加します**

```
$ sudo usermod -aG docker $USER
```

**6) ログアウト後ログインし直します**

```
$ exit
```

**7) studentユーザーでdockerコマンドを確認します**

```
$ docker run --rm hello-world
```

**8) 更にdockerコマンドを確認してみましょう**

```
$ docker run --rm docker/whalesay cowsay boo
$ docker run --rm chuanwen/cowsay
```


以上でこのタスクは終了です。
