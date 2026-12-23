## Docker and Kubernetes Lab

---
## Lab1 Docker Install

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab1/Lab1.md?ref_type=heads


<br>  

---
## Lab2-Task1 コンテナとイメージの操作


https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab2/Lab2-1.md?ref_type=heads

## Lab2-Task2 既存のコンテナに接続する

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab2/Lab2-2.md?ref_type=heads

## Lab2-Task3 イメージを操作する

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab2/Lab2-3.md?ref_type=heads

<br>  

---
## Lab3-Task1 Dockerfileを使ったイメージビルドとレイヤー、キャッシュの確認

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab3/Lab3-1.md?ref_type=heads

## Lab3-Task2 Dockerfileを使う

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab3/Lab3-2.md?ref_type=heads

## Lab3-Task3 httpdを起動する

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab3/Lab3-3.md?ref_type=heads

<br>  

---
## Lab4-Task1 名前付きボリュームの作成

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab4/Lab4-1.md?ref_type=heads

## Lab4-Task2 匿名ボリューム、名前付きボリューム、外部ボリューム

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab4/Lab4-2.md?ref_type=heads

<br>  

---
## Lab5-Task1 Private Networkの管理

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab5/Lab5-1.md?ref_type=heads

## Lab5-Task2 ポートを開放する

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab5/Lab5-2.md?ref_type=heads

<br>  

---
## Lab6-Task1 Kubernetes Cluster Controlplane Node Setup

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab6/Lab6-1.md?ref_type=heads

## Lab6-Task1 Kubernetes Cluster Worker Node Setup

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab6/Lab6-2.md?ref_type=heads

<br>  

---
## Lab7-Task1 Podの作成とLabel設定

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab7/Lab7-1.md?ref_type=heads

<br>  

---
## Lab8-Task1 ReplicaSet

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab8/Lab8-1.md?ref_type=heads

## Lab8-Task2 Deployment

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab8/Lab8-2.md?ref_type=heads

## Lab8-Task3 DaemonSet

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab8/Lab8-3.md?ref_type=heads

<br>  

---
## Lab9-Task1 emptyDirを使ったPod内コンテナのファイル共有

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab9/Lab9-1.md?ref_type=heads

## Lab9-Task2 hostpathを使う

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab9/Lab9-2.md?ref_type=heads

<br>  

---
## Lab10-Task1 Serviceを作成する

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab10/Lab10-1.md?ref_type=heads


<br>  

---
## Lab11-1 Task1 Example Voting Appをデプロイする

https://github.com/hpeducationjapan/docker-and-k8s-1.31/blob/master/Lab11/Lab11-1.md



<br>
<br>
<br>

## 演習環境への接続

演習環境は、Cloud VMインスタンスにSSH接続してご利用頂きます。  
TeraTermやPuTTYなどSSHクライアントとなるアプリケーションをご用意ください。  
接続先のIPアドレスは講師よりお伝えします。  


SSH接続にあたり、お送りした以下のファイルを使用します。  
・[秘密鍵ファイル](./key1.zip)   
　　-「key1.pem」  
　　-「key1.ppk」  

2台のLinuxサーバー(setX-cpとsetX-worker）にTeraTermやPuTTYなどでSSH接続を行ってください。  

＜補足＞  
SSH接続時、  
studentユーザーで、鍵を使用した認証を行いますが、  
studentユーザーのパスワードは「password」です。  
sudo -i でrootユーザーになりかわるときにも、  
「password」を入力します。  


＜TeraTermの場合＞  

TeraTermを実行  
  ホスト:各受講者ごとのグローバルIPアドレスを指定  
　サービス  
　 ●SSH  
  [OK]  
  セキュリティ警告 [続行]  

　指定されたユーザー名と取得した秘密鍵ファイルを用いてログイン  
　ユーザ名：student  
  ●RSA/DSA/ECDSA/ED25519鍵を使う  
　[秘密鍵] 入手した「key1.pem」を指定  
　[OK]  


＜PuTTYの場合＞  

PuTTYを実行  
 左側Category:  
  Session  
   Host Name:各受講者ごとのグローバルIPアドレスを指定  
　 Port:22  

 左側Category:  
  Connection  
　 SSH 
<br>

