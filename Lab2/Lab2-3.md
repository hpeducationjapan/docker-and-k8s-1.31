## Task3<br>イメージを操作する  

**1) イメージリストの表示**
```
$ docker images

REPOSITORY        TAG        IMAGE ID       CREATED       SIZE
ubuntu            latest     ba6acccedd29   5 days ago    72.8MB
nginx             latest     87a94228f133   9 days ago    133MB
```

**2) イメージの削除。エラーがでる場合、コンテナで使用中なのでコンテナを削除しましょう。又は -f オプションで強制的に削除も可能です。**
```
$ docker image rm ubuntu

Untagged: ubuntu:latest
Untagged: ubuntu@sha256:626ffe58f6e7566e00254b638eb7e0f3b11d4da9675088f4781a50ae288f3322
Deleted: sha256:ba6acccedd2923aee4c2acc6a23780b14ed4b8a5fa4e14e252a23b846df9b6c1
Deleted: sha256:9f54eef412758095c8079ac465d494a2872e02e90bf1fb5f12a1641c0d1bb78b
```

**3) イメージの検索**
```
$ docker search library

NAME        DESCRIPTION                                        STARS     OFFICIAL   AUTOMATED
nginx       Official build of Nginx.                           15666     [OK]
ubuntu      Ubuntu is a Debian-based Linux operating sys…      12978     [OK]
mysql       MySQL is a widely used, open-source relation…      11556     [OK]
node        Node.js is a JavaScript-based platform for s…      10650     [OK]
redis       Redis is an open source key-value store that…      10055     [OK]
postgres    The PostgreSQL object-relational database sy…      10016     [OK]
...
```

**4) イメージ名を指定して検索してみます**
```
$ docker search ssh

NAME                 DESCRIPTION                                       STARS     OFFICIAL   AUTOMATED
panubo/sshd          Minimal Alpine Linux Docker container with s…     61        [OK]
jenkinsci/ssh-slave  A Jenkins SSH Slave docker image                  44        [OK]
kroniak/ssh-client   Little docker image based on alpine with ssh…     38        [OK]
jenkins/ssh-slave    A Jenkins slave using SSH to establish conne…     37        [OK]
vieux/sshfs          sshfs docker volume plugin                        29
```
参考：ImageのTagまで表示したい時はcurlコマンドでREST APIを使って取得できます。  
```
$ curl https://registry.hub.docker.com/v1/repositories/ubuntu/tags

[{"layer": "", "name": "latest"}, {"layer": "", "name": "10.04"}, {"layer": "", "name": "12.04"},
```

**5) イメージをダウンロードします**
```
$ docker image pull fedora

Using default tag: latest
latest: Pulling from library/fedora
70fb9965a23f: Pull complete
Digest: sha256:9d71386ce04de67b68519d55ca3926cb960a7768d631e6d215eca69b6bb7c2a3
Status: Downloaded newer image for fedora:latest
docker.io/library/fedora:latest
```

**6) ダウンロードできたか確認します**
```
$ docker images

REPOSITORY        TAG        IMAGE ID       CREATED       SIZE
fedora            latest     0e58495b280f   2 weeks ago   178MB
```

**7) 参考：イメージをアップロードします。**
```
Docker Hubにアカウントを作成しておく必要があります。

$ docker login

Authenticating with existing credentials...
WARNING! Your password will be stored unencrypted in /home/student/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded

```

**8) 参考：ImageのTagを変更します。<ユーザー名>/<Image名>**
```
$ docker image tag fedora <ユーザー名>/fedora-new

$ docker images

REPOSITORY               TAG        IMAGE ID       CREATED       SIZE
<ユーザー名>/fedora-new   latest     0e58495b280f   2 weeks ago  178MB
```

**9) 参考：Docker Hubにpushします**
```
$ docker image push <ユーザー名>/fedora-new

Using default tag: latest
The push refers to repository [docker.io/<ユーザー名>/fedora-new]
b6d0e02fe431: Mounted from library/fedora
latest: digest: sha256:b1f95b4bf817417973513dff2fc70974f5f7792eb56506c8b992e49a98fe5c6d size: 529
```

**10) 参考：searchで確認してみます。ブラウザ経由でも確認してみましょう。**
```
$ docker search fedora-new

NAME                      DESCRIPTION   STARS     OFFICIAL   AUTOMATED
denat/fedora-new                        0
<ユーザー名>/fedora-new                  0
```

**11)イメージのsave/load  busybox imageをpullしておきます**
```
$ docker pull busybox

Using default tag: latest
latest: Pulling from library/busybox
Digest: sha256:f7ca5a32c10d51aeda3b4d01c61c6061f497893d7f6628b92f822f7117182a57
Status: Image is up to date for busybox:latest
docker.io/library/busybox:latest
```

**2) saveします**
```
$ docker image save busybox | gzip -c > busybox-save.tgz
```

**13) 作成されたtarファイルを確認してみます**
```
$ tar tvtf busybox-save.tgz

-rw-r--r-- 0/0  1456 2021-09-14 01:20 16ea53ea7c652456803632d67517b78a4f9075a10bfdc4fc6b7b4cbf2bc98497.json
drwxr-xr-x 0/0  0 2021-09-14 01:20 4775639832413f9c8c12a59a371ed1c5ae79cb5d743bb81266209c0620c4bf5b/
-rw-r--r-- 0/0  3 2021-09-14 01:20 4775639832413f9c8c12a59a371ed1c5ae79cb5d743bb81266209c0620c4bf5b/VERSION
-rw-r--r-- 0/0  1133 2021-09-14 01:20 4775639832413f9c8c12a59a371ed1c5ae79cb5d743bb81266209c0620c4bf5b/json
-rw-r--r-- 0/0  1454592 2021-09-14 01:20 4775639832413f9c8c12a59a371ed1c5ae79cb5d743bb81266209c0620c4bf5b/layer.tar
-rw-r--r-- 0/0  203 1970-01-01 00:00 manifest.json
-rw-r--r-- 0/0  90 1970-01-01 00:00 repositories
```

**14) busybox imageを削除します**
```
$ docker image rm -f busybox

Untagged: busybox:latest
Untagged: busybox@sha256:f7ca5a32c10d51aeda3b4d01c61c6061f497893d7f6628b92f822f7117182a57

```

**2) **
