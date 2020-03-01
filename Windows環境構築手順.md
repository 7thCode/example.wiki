# Windows環境構築手順

### 内容
node.jsのインストール  
mongodbのインストール  
mongodbのパス設定  
nodeとnpmとmongodb のインストール確認   
express-generator のインストールや動作確認  

### Node.js

https://nodejs.org/en/

PowerShellから確認。

node のインストール確認
```bash
> node –v 
v12.13.1
```

・npm のインストール確認
```bash
> npm –v
6.12.1
```

*奇数バージョンは開発テスト用のため、常に偶数バージョンをインストールすること 

### MongoDB

https://www.mongodb.com/download-center/community?jmp=nav

インストールに時間がかかる。 プログレスバー後、もうちょっとのところから 10 分程度?気長に待つ。

mongodb のパスを通す。  
このサイトの真ん中より下らへん。  
サイトは 4.0 だけど、現在は 4.2 なので気をつける。  

https://it-blue-collar-dairy.com/mongodb-install/   

いるかわからないけど、とりあえず再起動しておく。  
  
PowerShellから確認。

MongoDBのインストール確認 
```bash
> mongo
MongoDB shell version v4.2.3
> exit
```

### express-generator

PowerShellから。  
ウェブサーバの雛形を作ってくれる"express-generator"をインストールして、ウェブサーバを立ち上げる。
##### インストール
```bash
> npm install express-generator -g  
> express --version  
 4.16.1  
```

##### 作成
作業ディレクトリに移動(作成)する。
```bash
> express ex
```

##### ライブラリ
作業ディレクトリ以下に新たなプロジェクト"ex"ディレクトリが作成される。
npmでライブラリをインストール。
```bash
> cd ex
> npm install
```

##### 起動
サーバー起動
```bash
> node bin/www
```

##### 確認
ブラウザで 127.0.0.1:3000 にアクセスする。
下の表示がでれば OK!

使ってる好きなエディタでソースの確認。
VSCodeで全然OK。

### 実行ポリシーがないと言われたときの対処法

https://www.atmarkit.co.jp/ait/articles/0805/16/news139.html