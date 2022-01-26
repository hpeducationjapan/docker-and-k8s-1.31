## Task3<br>httpdを起動する  

Base Imageにcentosを使い、Build時にhttpdをインストールしてコンテナ実行時にhttpdを起動するコンテナイメージを作成します。  

**1) 新しくビルド用ディレクトリを作成します**
```
$ cd ~
$ mkdir httpd
$ cd httpd
```

**2) Dockerfileを作成します**
```
$ vi Dockerfile
```
[Dockerfile](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/Dockerfile_5.yaml)
<br>

**3) イメージをビルドします**
```
$ docker image build -t my_httpd .

Sending build context to Docker daemon  2.048kB
Step 1/4 : FROM centos:latest
latest: Pulling from library/centos
a1d0c7532777: Pull complete
Digest: sha256:a27fd8080b517143cbbbab9dfb7c8571c40d67d534bbdee55bd6c473f432b177

Complete!
Removing intermediate container 94d513288c9a
 ---> 4aece80dfcaf
Step 4/4 : CMD ["/usr/sbin/httpd" , "-D" , "FOREGROUND"]
 ---> Running in 9d5b30a40df8
Removing intermediate container 9d5b30a40df8
 ---> 2ec73fcf873a
Successfully built 2ec73fcf873a
Successfully tagged my_httpd:latest
```

**4) コンテナを起動します**
```
$ docker run -d --rm -p 80:80 my_httpd

e31390bc16e936d114661296b36bbb7211a91c55e150104dd1003640110eb44f
```

**5) ブラウザから演習用VMの外部IPアドレスにアクセスします**
```
http://< VMの外部IPアドレス>
```
![Lab3-1](/uploads/15ffd1dd6d6c4c7c50452f00acaef260/Lab3-1.jpg)

**6) ホームディレクトリに戻っておきましょう。また、作成したコンテナを削除しておきましょう。**
```
$ cd ~
$ docker container rm -f $(docker ps -aq)
```

<br>
<br>
以上でこのラボは終了です。
