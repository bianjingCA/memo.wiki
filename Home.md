----
### [UbuntuにJava8環境構築](http://qiita.com/ayihis@github/items/01f95d5d465168043ae3)
```
$ sudo apt-get install openjdk-7-jdk
```
```
$ sudo add-apt-repository ppa:webupd8team/java
```
```
$ sudo apt-get update
```
```
$ sudo apt-get install oracle-java8-installer
```

```
$ java -version
java version "1.8.0_25"
Java(TM) SE Runtime Environment (build 1.8.0_25-b17)
Java HotSpot(TM) 64-Bit Server VM (build 25.25-b02, mixed mode)
```
```
$ sudo apt-get install oracle-java8-set-default
```

----
## [DockerのUbuntuコンテナにScala開発環境を構築](http://kabatin.hateblo.jp/entry/2016/02/25/192720)

### MySQLサーバのインストール
```
$ sudo apt-get install -y mysql-server
```

## mysqlサーバー起動
```
$ sudo service mysql start
```

----
```
$ sudo apt-get install -y wget
```

```
$ mkdir Activator
$ cd Activator
$ wget https://downloads.typesafe.com/typesafe-activator/1.3.7/typesafe-activator-1.3.7-minimal.zip
```
```
$ sudo apt-get install -y unzip
```

```
$ unzip typesafe-activator-1.3.7-minimal.zip
```

```
$ ls -al
drwxr-xr-x 3 root root    4096 Feb 25 06:18 ./
drwx------ 3 root root    4096 Feb 25 06:13 ../
drwxr-xr-x 2 root root    4096 Dec  2 20:27 activator-1.3.7-minimal/
-rw-r--r-- 1 root root 1056830 Dec  3 01:28 typesafe-activator-1.3.7-minimal.zip
```

```
$ cd activator-1.3.7-minimal
$ ls -al
drwxr-xr-x 2 root root    4096 Dec  2 20:27 .
drwxr-xr-x 3 root root    4096 Feb 25 06:18 ..
-rwxr--r-- 1 root root    9507 Dec  2 20:27 activator
-rw-r--r-- 1 root root 1213545 Dec  2 20:27 activator-launch-1.3.7.jar
-rwxr--r-- 1 root root    7342 Dec  2 20:27 activator.bat
```

```
$ pwd
/home/bian_jing/Activator/activator-1.3.7-minimal
```

```
$ env | grep PATH
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
```

```
$ export PATH=$PATH:/home/bian_jing/Activator/activator-1.3.7-minimal
```

```
$ env | grep PATH
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/home/bian_jing/Activator/activator-1.3.7-minimal
```

----
```
Add the activator script to your PATH and execute Activator

$ cd /opt/activator
$ export PATH=$PATH:/opt/activator
$ source ~/.bashrc
$ chmod a+x activator
$ ./activator
```
----

### 新規プロジェクトの作成
```
$ mkdir sampleapp
$ cd sampleapp
$ activator new <appname(省略可)> <apptype(省略可)>
# ひとまずは「activator new」のみで実行してみてください
```

```
Browse the list of templates: http://typesafe.com/activator/templates
Choose from these featured templates or enter a template name:
  1) minimal-akka-java-seed
  2) minimal-akka-scala-seed
  3) minimal-java
  4) minimal-scala
  5) play-java
  6) play-scala
(hit tab to see a list of all templates)
```

```
> play-scala
Enter a name for your application (just press enter for 'play-scala')

> sampleapp
OK, application "sampleapp" is being created using the "play-scala" template.

To run "sampleapp" from the command line, "cd sampleapp" then:
/root/Activator/sampleapp/sampleapp/activator run

To run the test for "sampleapp" from the command line, "cd sampleapp" then:
/root/Activator/sampleapp/sampleapp/activator test

To run the Activator UI for "sampleapp" from the command line, "cd sampleapp" then:
/root/Activator/sampleapp/sampleapp/activator ui
```

```
$ cd sampleapp
$ ls -al
-rw-r--r-- 1 root root     591 Feb 25 06:34 LICENSE
-rw-r--r-- 1 root root     148 Feb 25 06:34 README
-rwxr--r-- 1 root root    9507 Feb 25 06:34 activator
-rw-r--r-- 1 root root 1213545 Feb 25 06:34 activator-launch-1.3.7.jar
-rwxr--r-- 1 root root    7342 Feb 25 06:34 activator.bat
drwxr-xr-x 4 root root    4096 Feb 25 06:34 app
-rw-r--r-- 1 root root     472 Feb 25 06:34 build.sbt
drwxr-xr-x 2 root root    4096 Feb 25 06:34 conf
drwxr-xr-x 2 root root    4096 Feb 25 06:34 project
drwxr-xr-x 5 root root    4096 Feb 25 06:34 public
drwxr-xr-x 2 root root    4096 Feb 25 06:34 test
```

### アプリケーションの起動
```
$ activator run
・
・
・
--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)
```


----
#### nginxインストール
```
$ sudo apt-get update
$ sudo apt-get install nginx
```

### Change nginx setting file
```
$ sudo vim /etc/nginx/sites-available/default
```

```
......
# file but keep this around for reference. Or just disable in sites-enabled.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

server {
#       listen 80 default_server;    <------  コメントアウト!!!!
        listen [::]:80 default_server ipv6only=on;

        root /usr/share/nginx/html;
        index index.html index.htm;

        # Make site accessible from http://localhost/
        server_name localhost;

        location / {
......
```

### Create new conf file [参考](http://d.hatena.ne.jp/the-otakky/20120429/1335713110)
```
$ sudo  /etc/nginx/conf.d/instagram.conf 
```

```
server {
    listen 80;

    access_log /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log;

    location / {
        proxy_pass  http://localhost:9000;
    }
}
```

=======

```
$ activator flywayMigrate
```

```
$ activator flywayRepair
```