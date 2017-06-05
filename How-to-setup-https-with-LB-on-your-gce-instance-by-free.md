※ If you don't want the https access, please pass the step of certification. http access doesn't need certification!


# STEP1: [freenom.com](https://my.freenom.com/clientarea.php) からドメインを取る。
<img src="https://cloud.githubusercontent.com/assets/26864844/26477235/19b56286-41ff-11e7-99ff-77fb47c65832.png" width="813" height="500" />

<img src="https://cloud.githubusercontent.com/assets/26864844/26477270/6354ea38-41ff-11e7-97ef-2929ba022a20.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477288/8700051c-41ff-11e7-839b-1da2fa9a655d.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477299/98c6c36c-41ff-11e7-8e1e-9dd6d762fcaa.png" width="813" height="500" />

# STEP2: GCPでCECインスタンスを作成 
<img src="https://cloud.githubusercontent.com/assets/26864844/26477356/0b8ff5da-4200-11e7-80a7-213359a7204c.png" width="813" height="500" />

# STEP3: インスタンスグループを作成 
<img src="https://cloud.githubusercontent.com/assets/26864844/26477381/44bfdc94-4200-11e7-8950-df2a178380d8.png" width="813" height="500" />

# STEP4: Cloud DNSを作成 
<img src="https://cloud.githubusercontent.com/assets/26864844/26477412/81f80dc0-4200-11e7-8a07-089a49afde14.png" width="813" height="500" />

### レコードセットを追加. IPv4アドレスはさっき作ったインスタンスの外部IPアドレス
<img src="https://cloud.githubusercontent.com/assets/26864844/26477429/9bd1a9ea-4200-11e7-9807-2cab511725e1.png" width="813" height="500" />

# STEP5: 負荷分散を作成 
### バックエンドを作成
<img src="https://cloud.githubusercontent.com/assets/26864844/26477435/a8e9d558-4200-11e7-96ba-032429206276.png" width="813" height="500" />

### backendのinstance groupをさっき作ったものにする
<img src="https://cloud.githubusercontent.com/assets/26864844/26477446/c91c28d0-4200-11e7-95cc-a54813bb44bf.png" width="813" height="500" />

### ホストとバスのルールを作成
<img src="https://cloud.githubusercontent.com/assets/26864844/26477455/d2692c6c-4200-11e7-8513-72492b1d9c17.png" width="813" height="500" />

### フロントエンドの設定(静的IPアドレスを予約すること)
<img src="https://cloud.githubusercontent.com/assets/26864844/26477490/002397aa-4201-11e7-89a3-c7c81dfa0a63.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477495/0dd32690-4201-11e7-9eba-fc1c47542fa0.png" width="813" height="500" />

### 証明書を選択したいが、まだないので、新しいブラウザで次のstepに進む
<img src="https://cloud.githubusercontent.com/assets/26864844/26477505/1b4d15a6-4201-11e7-8a08-7848acca91c5.png" width="813" height="500" />

# STEP6: Let’s Encryptで証明書を作成
### 必要なnameserverをコピー
<img src="https://cloud.githubusercontent.com/assets/26864844/26477529/36e68bb2-4201-11e7-9e89-ee0552fad043.png" width="813" height="500" />

### STEP1で作ったdomainの設定でnameserversにpasteする
<img src="https://cloud.githubusercontent.com/assets/26864844/26477565/63444870-4201-11e7-8148-a8a40e5e2f72.png" width="813" height="500" />

### STEP2で作ったインスタンスにログインする
<img src="https://cloud.githubusercontent.com/assets/26864844/26477601/ae70ed62-4201-11e7-9c29-218150429874.png" width="813" height="500" />

#### サーバーなどインストール(ここはなんでもいい。テストするために、一応nginxを使った)
```
$ sudo apt-get update
$ sudo apt-get install nginx
```

#### 確認、インスタンスの外部IPアドレスでアクセスすると、以下の画面が表示される(*** 注意： httpでアクセスすること)
<img src="https://cloud.githubusercontent.com/assets/26864844/26477614/d72787b6-4201-11e7-909c-d268e3ad794c.png" width="813" height="500" />

### 続いて、gitをインストール (letsencryptをインストールするために)
```
$ sudo apt-get update
$ sudo apt-get install git
```

### letsencryptをgitからpull
```
$ git clone https://github.com/letsencrypt/letsencrypt
```

### 証明書を作成 (注意： please replace the ***ssltest.gq*** into your own name domain that you got at stpe1 )
```
cd letsencrypt
 ./letsencrypt-auto certonly --webroot -w /usr/share/nginx/html -d ssltest.gq 
(enter your email, press a press y)
```
### この画面が出てきたら、おめでとうございます！ 証明書ができた
<img src="https://cloud.githubusercontent.com/assets/26864844/26477743/b9e56bae-4202-11e7-8575-ccd94b0734c8.png" width="813" height="500" />

### This path is your certifacates' place
<img src="https://cloud.githubusercontent.com/assets/26864844/26477757/e505f9f2-4202-11e7-8f13-92598ff5212f.png" width="813" height="500" />

### Show them!
```
$ sudo ls /etc/letsencrypt/live/ssltest.gq/
```

### Then you will see like below.
<img src="https://cloud.githubusercontent.com/assets/26864844/26477776/042c5646-4203-11e7-96e7-bcd25b97fa96.png" width="813" height="500" />

### Show them, and copy them to STEP5　 where　you 詰まった.(新規証明書を作ってから、フロントエンドの設定で作ったものを選ぶ)
```
$ sudo cat /etc/letsencrypt/live/ssltest.gq/cert.pem
```
<img src="https://cloud.githubusercontent.com/assets/26864844/26477803/29f268b6-4203-11e7-957c-a2b0d7581b3c.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477815/3a4796fa-4203-11e7-9c30-9931ff9202d6.png" width="813" height="500" />

```
$ sudo cat /etc/letsencrypt/live/ssltest.gq/chain.pem
```
<img src="https://cloud.githubusercontent.com/assets/26864844/26477833/50c6cb4e-4203-11e7-8e90-8a763df10914.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477844/6264c806-4203-11e7-8d1a-5f2c3fb5770c.png" width="813" height="500" />

```
$ sudo cat /etc/letsencrypt/live/ssltest.gq/privkey.pem
```
<img src="https://cloud.githubusercontent.com/assets/26864844/26477876/91ad65d2-4203-11e7-92b2-1ba61bfdd407.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26477884/a4801c40-4203-11e7-8e8e-69c3dbdd675f.png" width="813" height="500" />

### Then, http(s)ロードバランサを作成
<img src="https://cloud.githubusercontent.com/assets/26864844/26477899/b40824e6-4203-11e7-975b-bf8ddd3fc99b.png" width="813" height="500" />

### now, you can access the instance with the urls below
```
http://35.185.152.10 
http://ssltest.gq/
```
<img src="https://cloud.githubusercontent.com/assets/26864844/26477955/1578fcdc-4204-11e7-9dac-4692e0cc220a.png" width="813" height="500" />


### ちょっと時間がたったら、 httpsでインスタンスをアクセスできるようになるはず。 
```
https://35.190.21.228/ (<- This is the static ip address which you registered at step5)
```
<img src="https://cloud.githubusercontent.com/assets/26864844/26478038/7e61e3a8-4204-11e7-800d-bff3788cb1e2.png" width="813" height="500" />
<img src="https://cloud.githubusercontent.com/assets/26864844/26478064/a438d686-4204-11e7-87a7-448bce66e97f.png" width="813" height="500" />


### over