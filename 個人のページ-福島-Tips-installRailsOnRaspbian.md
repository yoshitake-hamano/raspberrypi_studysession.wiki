# 作業サマリ

1. Rubyがインストールされていることの確認(数分)
2. Ruby Gem Native Extensionのビルド環境の構築 (数分)
3. Ruby Sqlite3 ライブラリ Native Extensionのビルド環境の構築 (数分)
4. Ruby On Railsのインストール (30分)
5. Bundlerを動くようにする (5分)
6. Railsの動作確認(10分)

* 前提条件
 * rubyのバージョンが1.9.xであること(多分1.8以下もOK？未確認)
   
   > Rails 3.2での動作が前提のため。rubyが2.0以上だと、Rails 4.xが必要

* ちなみに
 * Rails 4系を使わない理由は、ruby2.x系をインストールするのが面倒くさい、時間がかかるため
 * ruby2.x系が既にインストールされているならば、無理にRails3.2系の環境を構築する必要はない


# 作業詳細
## 1. Rubyがインストールされていることの確認(数分)
    
ターミナルを立ち上げ以下のコマンドを実行する

`$ ruby -v`

Rubyが既にインストールされている場合以下が表示される

`ruby 1.9.3p194 (2012-04-20 rvision 35410) [arm-linux-eabihf]`

## 2. Ruby Gem Native Extensionのビルド環境の構築 (数分)

`$ sudo apt-get update`

`$ sudo apt-get install ruby1.9.1-dev`

> ruby1.9.1-devはインストール済みのrubyのパッケージ名に合わせて読み替える。
> `dpkg -l`等でどのrubyのパッケージがインストールされているか確認できる

> 福島環境では、ruby1.9.1がインストールされている(ruby1.9.3なのに...)

## 3. Ruby Sqlite3 ライブラリ Native Extensionのビルド環境の構築 (数分)

`$ sudo apt-get install libsqlite3-dev`

## 4. Ruby On Railsのインストール (30分)

`$ sudo gem install rails -v "3.2.22" --no-ri --no-rdoc`

> 現時点では"3.2.22"が3.2系の最新のため。
> --no-xxをすると、インストール時間が短縮できる

## 5. Bundlerを動くようにする (5分)

bunlderというツールが使えるはずなのだが、パスが通ってないため動かない
上記のツールを動くようにする。

bundleの場所を確認

`$ sudo find / -name bundle`

何個か候補が見つかる。パターンとしては、以下の様なパスは怪しい
> ..../gems/X.X.X/gems/bundler-X.X.X/bin/bundle
上記のパスのシンボリックリンクを`/usr/local/bin/`以下に作成する

`$ sudo ln -s (見つかった場所)/bundle /usr/local/bin/`

## 6. Railsの動作確認(10分)

適当なディレクトリ以下に適当にプロジェクトを作る

`$ rails new railsTest`

railsTestというディレクトリが作られる。

`$ cd railsTest` 

上記フォルダに`Gemfile`という名前のファイルがあるので、
最後の行に以下を追加

> gem 'therubyracer'

動かしてみる

`$ rails s`

ブラウザで、以下のURLにアクセスしてみる
なんか表示されたら成功

> http://0.0.0.0:3000


