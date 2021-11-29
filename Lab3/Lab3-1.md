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

**2) Dockerfileを作成します**
```
$ vi Dockerfile
```
[https://gitlab.com/hpe-education-japan/docker_and_kubernetes/-/blob/master/labfiles/Dockerfile_1.yaml]


**2) **

**2) **

**2) **
**2) **

**2) **

**2) **

**2) **

**2) **

**2) **

**2) **

**2) **

**2) **
