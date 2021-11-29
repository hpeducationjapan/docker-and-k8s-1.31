## Lab3 

**時間:30分**

**目的:**

このラボを完了すると、次のことができるようになります。  
•	Dockerfileを使ったコンテナイメージのビルド  
•	イメージのレイヤーとキャッシュを使う  
<br>
<br>

## Task1<br>Dockerfileを使ったイメージビルドとレイヤー、キャッシュの確認  

**1) ここまでに作成したコンテナとイメージを削除します**
```
$ docker container stop $(docker ps -aq) 
$ docker system prune -af
```

**2) イメージビルド用のディレクトリを作成します**
```
$ mkdir build
$ cd build
```

**3) コピー時に参照するファイルを作成します**
```
$ echo data1 > file1
$ echo data2 > file2
```

**4) Dockerfileを作成します**
```
$ vi Dockerfile
```
[Dockerfile](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/Dockerfile_1.yaml)

**5) イメージをビルドします**
```
$ docker image build .

Sending build context to Docker daemon  3.072kB
Step 1/3 : FROM scratch
 --->
Step 2/3 : MAINTAINER "your_name"
 ---> Running in 28bb0c9a9baf
Removing intermediate container 28bb0c9a9baf
 ---> 240507c7d7ce
Step 3/3 : COPY file1 /
 ---> 44a30131cf90
Successfully built 44a30131cf90
```

**6) 作成されたイメージを確認します。名前とTAGが<none>になっています。これがダングリングイメージです。**
```
$ docker image ls

REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
<none>       <none>    44a30131cf90   29 seconds ago   6B
```

**7) 再度イメージをビルドします。今回はTAGを指定します。各Stepでキャッシュが使われたか確認してください。処理時間が早くなった事も確認できます。**
```
$ docker image build -t image:v1 .

Sending build context to Docker daemon  3.072kB
Step 1/3 : FROM scratch
 --->
Step 2/3 : MAINTAINER "your_name"
 ---> Using cache
 ---> 240507c7d7ce
Step 3/3 : COPY file1 /
 ---> Using cache
 ---> 44a30131cf90
Successfully built 44a30131cf90
Successfully tagged image:v1
```

**8) イメージを確認します。キャッシュされたレイヤーを使用してTAGが設定されました。**
```
$ docker image ls

REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
image        v1        44a30131cf90   2 minutes ago   6B
```

**9) Dockerfileを変更します。COPY file2 /　を追加します。**

[Dockerfile](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/Dockerfile_2.yaml)
<br>

**10) イメージをビルドします。別のTAG名を指定します。キャッシュが使われているか確認します。**
```
$ docker image build -t image:v2 .

Sending build context to Docker daemon  4.096kB
Step 1/4 : FROM scratch
 --->
Step 2/4 : MAINTAINER "your_name"
 ---> Using cache
 ---> 240507c7d7ce
Step 3/4 : COPY file1 /
 ---> Using cache
 ---> 44a30131cf90
Step 4/4 : COPY file2 /
 ---> 61ab0af3f2ba
Successfully built 61ab0af3f2ba
Successfully tagged image:v2
```

**11) イメージのレイヤーを確認します。COPY命令ごとに2つのレイヤーが作成されています。**
```
student@set0-master:~/build$ docker history image:v2

IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
61ab0af3f2ba   2 minutes ago    /bin/sh -c #(nop) COPY file:79aff6515b2deefa…   6B
44a30131cf90   10 minutes ago   /bin/sh -c #(nop) COPY file:a571a1ecca02bdbc…   6B
240507c7d7ce   10 minutes ago   /bin/sh -c #(nop)  MAINTAINER "your_name"       0B
```

**12) COPY命令を1つにするようにDockerfileを変更します**

[Dockerfile](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/Dockerfile_3.yaml)
<br>

**13) イメージをビルドします。ステップが少なくなっている事を確認します。キャッシュについても確認します。**
```
$ docker image build -t image:v3 .

Sending build context to Docker daemon  4.096kB
Step 1/3 : FROM scratch
 --->
Step 2/3 : MAINTAINER "your_name"
 ---> Using cache
 ---> 240507c7d7ce
Step 3/3 : COPY file* /
 ---> 50856b864e06
Successfully built 50856b864e06
Successfully tagged image:v3
```

**14) 作成されたイメージのレイヤーを確認します**
```
$ docker image history image:v3

IMAGE          CREATED              CREATED BY                                      SIZE      COMMENT
50856b864e06   About a minute ago   /bin/sh -c #(nop) COPY multi:e35ffe6c1c0bb20…   12B
240507c7d7ce   15 minutes ago       /bin/sh -c #(nop)  MAINTAINER "your_name"       0B
```
<br>
<br>
[Next](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/Lab3-2.md)
