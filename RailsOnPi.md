## RailsでLチカサンプルコード

* 前提条件
 * Ruby On Rails 3.2.xがインストールされていること
 * sqlite3のgem native extensionがビルドできる環境があること
 * LEDを準備

* 注意/制限事項
 * GPIO4を使います
 * 権限の問題かローカルでLチカの準備(GPIO4を使う準備)をしないと、うまく光らない

## 準備

LEDをGPIO4とGNDにぶっ刺します。
> LEDがつくかどうか事前に検証することをおすすめします

## コード格納場所

https://github.com/tatsuo98se/railsOnPi.git


## 取得方法

`$ git clone https://github.com/tatsuo98se/railsOnPi.git`

> 会社だとプロキシの設定必要かも

`$ cd railsOnPi`

`$ rails s`

以下のURLでLED ON

> http://0.0.0.0:3000/light/on

以下のURLでLED OFF

> http://0.0.0.0:3000/light/off
