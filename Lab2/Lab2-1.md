# Lab2 Task1<br>コンテナとイメージの操作

**時間:60分**

**目的:**

このラボを完了すると、次のことができるようになります。  
•	起動停止などのコンテナ操作  
•	イメージの表示などの操作やイメージのコミット、バックアップ  
<br>
<br>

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
