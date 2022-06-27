## Task3<br>Apacheを起動する  

Base ImageにUbuntuを使い、Build時にApacheをインストールしてコンテナ実行時にhttpdを起動するコンテナイメージを作成します。  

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
Step 1/4 : FROM ubuntu:latest
 ‐‐‐> 27941809078c
Step 2/4 : MAINTAINER "your_name"
 ‐‐‐> Using cache
 ‐‐‐> 928ac1ce6862
Step 3/4 : RUN apt‐get update && apt‐get install ‐y apache2
 ‐‐‐> Running in d7a96c219f57
‐‐‐> 893d809671ad
…
Step 4/4 : CMD ["apachectl", "‐D", "FOREGROUND"]
 ‐‐‐> Running in 74adf509a98e
Removing intermediate container 74adf509a98e
 ‐‐‐> 227a6998b568
Successfully built 227a6998b568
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
![Lab3-1-2](/uploads/d1b1ea738f5942643cb4e8b95be4f2bc/Lab3-1-2.png)

**6) ホームディレクトリに戻っておきましょう。また、作成したコンテナを削除しておきましょう。**
```
$ cd ~
$ docker container rm -f $(docker ps -aq)
```

<br>
<br>
以上でこのラボは終了です。
