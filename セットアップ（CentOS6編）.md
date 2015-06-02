## 目次
- [ミドルウェアのセットアップ](#%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
  - [各種開発ツールのインストール](#%E5%90%84%E7%A8%AE%E9%96%8B%E7%99%BA%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
  - [ユーザーの追加](#%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E8%BF%BD%E5%8A%A0)
  - [Rubyのインストール](#ruby%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
- [エレコマのインストール](#%E3%82%A8%E3%83%AC%E3%82%B3%E3%83%9E%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
  - [エレコマをダウンロード](#%E3%82%A8%E3%83%AC%E3%82%B3%E3%83%9E%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
  - [依存するライブラリーをインストール](#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%83%BC%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
  - [データベースの初期化](#%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E5%88%9D%E6%9C%9F%E5%8C%96)
  - [管理者ユーザーの追加](#%E7%AE%A1%E7%90%86%E8%80%85%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E8%BF%BD%E5%8A%A0)
  - [サンプルデータの追加](#%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%BF%BD%E5%8A%A0)
- [エレコマの起動](#%E3%82%A8%E3%83%AC%E3%82%B3%E3%83%9E%E3%81%AE%E8%B5%B7%E5%8B%95)

### ミドルウェアのセットアップ
#### 各種開発ツールのインストール
root ユーザーとしてマシンにログインした後、下記手順に従ってコマンドを入力してしてください。

```bash
# yum -y groupinstall "Base" "Development tools"
# yum -y install zlib-devel
# yum -y install openssl-devel
# yum -y install ncurses-devel
# yum -y install readline-devel
# yum -y install libffi-devel
# yum -y install sqlite-devel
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

（※マシンのIPアドレスは `/sbin/ifconfig eth0 | grep 'inet addr:' | cut -d: -f2 | awk '{ print }'` というコマンドで取得することができます）