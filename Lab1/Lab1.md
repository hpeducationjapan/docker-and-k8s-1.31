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

latest: Pulling from library/hello-world
2db29710123e: Pull complete
Digest: sha256:2498fce14358aa50ead0cc6c19990fc6ff866ce72aeb5546e1d59caac3d0d60f
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
```
**5) studentユーザーをdockerグループへ追加します**

```
$ sudo usermod -aG docker $USER
```

**6) ログアウト後ログインし直します**

```
$ exit
```

**7) studentユーザーでdockerコマンドを確認します。出力が変った事を確認しましょう。**

```
$ docker run --rm hello-world

Hello from Docker!
```

**8) 更にdockerコマンドを確認してみましょう**

```
$ docker run --rm docker/whalesay cowsay boo
$ docker run --rm chuanwen/cowsay
```


以上でこのタスクは終了です。

[Next](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab2/Lab2-1.md)
