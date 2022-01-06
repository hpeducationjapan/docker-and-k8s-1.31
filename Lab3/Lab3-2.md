## Task2<br>Dockerfile命令を使う  

Base Imageにalpineを使い、Build時に実行イメージhelloを作成して、コンテナ実行時にイメージを起動するコンテナイメージを作成します。  

**1) 新しくビルド用ディレクトリを作成します**
```
$ cd ~
$ mkdir hello
$ cd hello
```

**2) hello.cを作成します**
```
$ vi hello.c
```

[hello.c](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/hello.c)
<br>

**3) Dockerfileを作成します**
```
$ vi Dockerfile
```
[Dockerfile](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/labfiles/Dockerfile_4.yaml)
<br>

**4) イメージをビルドします**
```
$ docker image build -t hello:v1 .

Sending build context to Docker daemon  3.072kB
Step 1/5 : FROM alpine:3.9
3.9: Pulling from library/alpine
31603596830f: Pull complete
Digest: sha256:414e0518bb9228d35e4cd5165567fb91d26c6a214e9c95899e1e056fcd349011

(41/41) Installing alpine-sdk (1.0-r0)
Executing busybox-1.29.3-r10.trigger
Executing ca-certificates-20191127-r2.trigger
OK: 182 MiB in 53 packages
Removing intermediate container 0268b1d3f703
 ---> 3d817b4d97ff
Step 3/5 : COPY hello.c /app/
 ---> 143a3d577645
Step 4/5 : RUN gcc -Wall /app/hello.c -o /app/hello
 ---> Running in 63ad45a316b5
Removing intermediate container 63ad45a316b5
 ---> 037385db1e52
Step 5/5 : CMD /app/hello
 ---> Running in 5291021e3a96
Removing intermediate container 5291021e3a96
 ---> 1708bb6e541a
Successfully built 1708bb6e541a
Successfully tagged hello:v1
```

**5) イメージを確認します**
```
$ docker image ls hello:v1

REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
hello        v1        1708bb6e541a   2 minutes ago   187MB
```

**6) コンテナの動作を確認します**
```
$ docker container run --rm hello:v1

Hello, world!
```
<br>
[Next](https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/Lab3/Lab3-3.md)

