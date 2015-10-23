## 目次
- [ミドルウェアのセットアップ](#ミドルウェアのセットアップ)
  - [各種開発ツールのインストール](#各種開発ツールのインストール)
  - [ファイアーウォールの設定](#ファイアーウォールの設定)
  - [ユーザーの追加](#ユーザーの追加)
  - [Rubyのインストール](#rubyのインストール)
- [エレコマのインストール](#エレコマのインストール)
  - [エレコマをダウンロード](#エレコマをダウンロード)
  - [依存するライブラリーをインストール](#依存するライブラリーをインストール)
  - [データベースの初期化](#データベースの初期化)
  - [管理者ユーザーの追加](#管理者ユーザーの追加)
  - [サンプルデータの追加](#サンプルデータの追加)
- [エレコマの起動](#エレコマの起動)

### ミドルウェアのセットアップ
#### 各種開発ツールのインストール
root ユーザーとしてマシンにログインした後、下記手順に従ってコマンドを入力してください。

```bash
# yum -y groupinstall "Base" "Development tools"
#
# yum -y install zlib-devel
# yum -y install openssl-devel
# yum -y install ncurses-devel
# yum -y install readline-devel
# yum -y install libffi-devel
# yum -y install sqlite-devel
#
# # Install Node.js (for the V8 JavaScript engine)
# yum -y install epel-release
# yum -y install nodejs
```

### ファイアーウォールの設定

HTTP、HTTPS、開発用ポートに対して外部からのアクセス許可を追加します。

```bash
# iptables -I INPUT -p tcp --dport http -j ACCEPT
# iptables -I INPUT -p tcp --dport https -j ACCEPT
# iptables -I INPUT -p tcp --dport 3000 -j ACCEPT
# service iptables save
```

#### ユーザーの追加

```bash
# adduser elecoma
# passwd elecoma
```

パスワードには覚えやすく他人に推測されにくいものを入力してください。

#### Rubyのインストール

```bash
# su - elecoma
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ exec bash -l
$ rbenv install 2.2.0
$ rbenv global 2.2.0
```

### エレコマのインストール
#### エレコマをダウンロード

```bash
$ git clone git://github.com/appirits/elecoma.git
```

#### 依存するライブラリーをインストール

```bash
$ gem install bundler
$ cd elecoma
$ bundle install --path vendor/bundle --without postgresql mysql
```

#### データベースの初期化

```bash
$ bundle exec rake db:create
$ bundle exec rake db:migrate
```

#### 管理者ユーザーの追加

```bash
$ bundle exec rake db:seed
```

管理者ユーザーのメールアドレスとパスワードを問われるので、任意のものを設定してください。

#### サンプルデータの追加

```bash
$ bundle exec rake comable:sample
```

### エレコマの起動

```bash
$ bundle exec rails server -b 0.0.0.0
```

最後にお使いのブラウザーで `http://<マシンのIPアドレス※>:3000/` にアクセスしてください。
なお管理画面には `http://<マシンのIPアドレス※>:3000/admin` というURLからアクセスできます。

（※マシンのIPアドレスは `/sbin/ifconfig eth0 | grep 'inet addr:' | cut -d: -f2 | awk '{ print $1 }'` というコマンドで取得することができます）