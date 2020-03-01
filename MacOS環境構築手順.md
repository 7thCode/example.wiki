# MacOS環境構築手順

### 内容

xcodeのインストール  
nodebrew(node.jsバージョン管理ツール)のインストール  
nodebrewを使ったnode.jsのインストール  
homebrew(Mac用パッケージマネージャ)のインストール  
homebrewを使ったMongoのインストール  

### xcode

まず、なにかと使用するAppleの標準開発環境"xcode"をインストール。

```bash
$ xcode-select --install
```

### Node.js

Node.JSのインストールは２段階。
まずNode.JSのバージョン管理ツール"Nodebrew"をインストール。
その後Nodebrewで本体をインストール。
(Node.JSはバージョンアップが激しいため、バージョンアップを簡単に行えるよう。)
[nodebrew](https://github.com/hokaccha/nodebrew)
名前が似てるけど"Homebrew"とは一切関係がない。

#### Nodebrewのインストール

```bash
$ curl -L git.io/nodebrew | perl - setup
```

終了後にターミナルに表示されるPATHを.bashrcに追加し保存。
（以下、MacOS10.15以降では".bashrc"を".zshrc"と読み替えてください。)
```bash
$ nano .bashrc

export PATH=$HOME/.nodebrew/current/bin:$PATH
```

適用
```bash
$ source .bashrc
```

#### Node.JSのインストール
インストールできるNode.jsの最新バージョンを確認 
```bash
$ nodebrew ls-remote
```

Node.jsをインストール
```bash
$ nodebrew install-binary v12.16.0
```

*奇数バージョンは開発テスト用のため、常に偶数バージョンをインストールすること 

### homebrew

次にMac用の各種ソフトウェアをインストールできるパッケージマネージャ"Homebrew"をインストール。
[Homebrew公式](https://brew.sh/index_ja)

```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew doctor
Your system is ready to brew.
```

### MongoDB

homebrew経由でMongoDBをインストール
```bash
$ brew tap mongodb/brew
$ brew install mongodb-community
```

### express-generator

ウェブサーバの雛形を作ってくれる"express-generator"をインストールして、ウェブサーバを立ち上げる。

##### インストール

```bash
$ npm install express-generator -g  
$ express --version  
 4.16.1  
```

##### 作成
作業ディレクトリに移動(作成)する。
```bash
$ express ex
```

##### ライブラリ
作業ディレクトリ以下に新たなプロジェクト"ex"ディレクトリが作成される。
npmでライブラリをインストール。
```bash
$ cd ex
$ npm install
```

##### 起動
ウェブサーバー起動
```bash
$ node bin/www
```

##### 確認
ブラウザで 127.0.0.1:3000 にアクセスする。
下の表示がでれば OK!

使ってる好きなエディタでソースの確認。
VSCodeで全然OK。