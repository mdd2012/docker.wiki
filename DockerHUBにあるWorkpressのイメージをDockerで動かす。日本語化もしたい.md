### やってみたいこと
- DockerでWordPressを動かしてみたい。
- できれば日本語化したい。
- 手元のDockerで動けば、BlueMIxのコンテナでも動くんでわ?

### その他
- メモリーをどの程度食うのか? BlueMixがフリートライアルになったとして維持可能?

### 参考URL
http://www.vincentina.net/?p=4358
Docker Hub Registryを使ってみる

http://www.slideshare.net/mookjp/dockerword-press
DockerでWordPressサイトを開発してみよう

---
# VagrantのCentOS6.5イメージにDockerいれてみる
## 参考URL
http://qiita.com/gillax/items/6f864e7c21c6a3e4173b
「CentOS 6.7にdocker-engine 1.7をインストールする」...6.5だけどまぁ、いいか
## インストール手順
まずは、yum update
☆けっこう時間が掛かる。
```
$ sudo yum update
```
つづいてリポジトリを登録らしい。
```
$ cat > docker.repo <<-EOF
> [dockerrepo]
> name=Docker Repository
> baseurl=https://yum.dockerproject.org/repo/main/centos/6
> enabled=1
> gpgcheck=1
> gpgkey=https://yum.dockerproject.org/gpg
> EOF
[vagrant@localhost ~]$
[vagrant@localhost ~]$ ls -l
合計 4
-rw-rw-r--. 1 vagrant vagrant 155 11月 30 14:16 2015 docker.repo
```
でけた。
```
[vagrant@localhost ~]$ cat docker.repo
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/6
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
```
できたルファイルを移動。
```
[vagrant@localhost ~]$ sudo mv docker.repo /etc/yum.repos.d/
[vagrant@localhost ~]$
```
あとは、Dockerをインストールらしい。
```
[vagrant@localhost ~]$ sudo yum install -y docker-engine
読み込んだプラグイン:fastestmirror
インストール処理の設定をしています
Loading mirror speeds from cached hostfile
 * base: www.ftp.ne.jp
 * extras: www.ftp.ne.jp
 * updates: www.ftp.ne.jp
dockerrepo                                                                     | 2.9 kB     00:00     
dockerrepo/primary_db                                                          | 3.3 kB     00:00     
依存性の解決をしています
--> トランザクションの確認を実行しています。
---> Package docker-engine.x86_64 0:1.7.1-1.el6 will be インストール
--> 依存性の処理をしています: libcgroup のパッケージ: docker-engine-1.7.1-1.el6.x86_64
--> 依存性の処理をしています: xz のパッケージ: docker-engine-1.7.1-1.el6.x86_64
--> トランザクションの確認を実行しています。
---> Package libcgroup.x86_64 0:0.40.rc1-16.el6 will be インストール
---> Package xz.x86_64 0:4.999.9-0.5.beta.20091007git.el6 will be インストール
--> 依存性解決を終了しました。

依存性を解決しました

======================================================================================================
 パッケージ           アーキテクチャ
                                    バージョン                                リポジトリー       容量
======================================================================================================
インストールしています:
 docker-engine        x86_64        1.7.1-1.el6                               dockerrepo        4.5 M
依存性関連でのインストールをします。:
 libcgroup            x86_64        0.40.rc1-16.el6                           base              129 k
 xz                   x86_64        4.999.9-0.5.beta.20091007git.el6          base              137 k

トランザクションの要約
======================================================================================================
インストール         3 パッケージ

総ダウンロード容量: 4.8 M
インストール済み容量: 20 M
パッケージをダウンロードしています:
(1/3): docker-engine-1.7.1-1.el6.x86_64.rpm                                    | 4.5 MB     00:02     
(2/3): libcgroup-0.40.rc1-16.el6.x86_64.rpm                                    | 129 kB     00:00     
(3/3): xz-4.999.9-0.5.beta.20091007git.el6.x86_64.rpm                          | 137 kB     00:00     
------------------------------------------------------------------------------------------------------
合計                                                                  1.8 MB/s | 4.8 MB     00:02     
warning: rpmts_HdrFromFdno: Header V4 RSA/SHA1 Signature, key ID 2c52609d: NOKEY
Retrieving key from https://yum.dockerproject.org/gpg
Importing GPG key 0x2C52609D:
 Userid: "Docker Release Tool (releasedocker) <docker@docker.com>"
 From  : https://yum.dockerproject.org/gpg
rpm_check_debug を実行しています
トランザクションのテストを実行しています
トランザクションのテストを成功しました
トランザクションを実行しています
  インストールしています  : xz-4.999.9-0.5.beta.20091007git.el6.x86_64                            1/3
  インストールしています  : libcgroup-0.40.rc1-16.el6.x86_64                                      2/3
  インストールしています  : docker-engine-1.7.1-1.el6.x86_64                                      3/3
  Verifying               : libcgroup-0.40.rc1-16.el6.x86_64                                      1/3
  Verifying               : xz-4.999.9-0.5.beta.20091007git.el6.x86_64                            2/3
  Verifying               : docker-engine-1.7.1-1.el6.x86_64                                      3/3

インストール:
  docker-engine.x86_64 0:1.7.1-1.el6                                                                  

依存性関連をインストールしました:
  libcgroup.x86_64 0:0.40.rc1-16.el6           xz.x86_64 0:4.999.9-0.5.beta.20091007git.el6          

完了しました!
[vagrant@localhost ~]$ docker -v
Docker version 1.7.1, build 786b29d
```
を、入った。デーモン登録とDockerの起動実施。
```
vagrant@localhost ~]$ sudo chkconfig docker on
[vagrant@localhost ~]$ sudo service docker start
Starting cgconfig service:                                 [  OK  ]
Starting docker:	                                   [  OK  ]
[vagrant@localhost ~]$
```
sudoしないとdockerコマンドがつかえないので、dockerグループにvagrantユーザーを追加。一度ログオフしたら、docker psが動いた。
```
[vagrant@localhost ~]$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[vagrant@localhost ~]$ docker ps
Get http:///var/run/docker.sock/v1.19/containers/json: dial unix /var/run/docker.sock: permission denied. Are you trying to connect to a TLS-enabled daemon without TLS?
[vagrant@localhost ~]$ sudo usermod -aG docker vagrant
[vagrant@localhost ~]$ exit
logout
Connection to 127.0.0.1 closed.
mac : $ vagrant ssh
Last login: Mon Nov 30 14:06:26 2015 from 10.0.2.2
[vagrant@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[vagrant@localhost ~]$
```
ひとまず、HelloWorldらしい。ってcentosのイメージもってきてHelloWorldなのか??
```
[vagrant@localhost ~]$ docker run --rm centos echo 'hello world'
Unable to find image 'centos:latest' locally
latest: Pulling from centos
47d44cb6f252: Pull complete
168a69b62202: Pull complete
812e9d9d677f: Pull complete
4234bfdd88f8: Pull complete
ce20c473cd8a: Pull complete
Digest: sha256:c96eeb93f2590858b9e1396e808d817fa0ba4076c68b59395445cb957b524408
Status: Downloaded newer image for centos:latest
hello world
[vagrant@localhost ~]$
```
---
# とりあえず、Vagrantのスナップショットをとっておく
スナップショットのリストを見てみて.... なんか 2 つしか取ってなくてガッカリ感高いけども...
```
$ vagrant snapshot list
Listing snapshots for 'default':
   Name: 20151127-install (UUID: ea274310-4a7b-4ebb-8e26-e5b03630c847)
      Name: 20151127-chef-install (UUID: 38142e6f-f91f-4d71-9afa-e68f2172c9a1) *
```
とりあえず、スナップショットとるぜ
```
$ vagrant snapshot take 20151130-docker-install
Taking snapshot 20151130-docker-install
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Snapshot taken. UUID: d30c0321-dd85-4fd5-96f0-d2c2a2e97c52
$ vagrant snapshot list
Listing snapshots for 'default':
   Name: 20151127-install (UUID: ea274310-4a7b-4ebb-8e26-e5b03630c847)
      Name: 20151127-chef-install (UUID: 38142e6f-f91f-4d71-9afa-e68f2172c9a1)
         Name: 20151130-docker-install (UUID: d30c0321-dd85-4fd5-96f0-d2c2a2e97c52) *

$
```
スナップショット取れた。
---
# DockerHUBからWordPressイメージとか持ってきて動かす
