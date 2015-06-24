# UART関係

Raspberry PiとPCをUARTで接続したい場合は、USBシリアル変換ケーブルが必要になってくる。
あまり使わないかもしれないが、TCP/IPなどが使えない場合などでも接続可能なので知っておいて損はない。

なお、Arduinoなどを開発する人は5V/3v3V切り替え機能付きの方を買った方が良い。
FTDI USBシリアル変換ケーブル(3.3V)は、VCCに5V出ているため困る場合がある。

![raspberrypi ttl 232r 3v3](images/raspberrypi_ttl_232r.png)

* [[FTDI USBシリアル変換ケーブル(3.3V)|http://akizukidenshi.com/catalog/g/gM-05840/]]
* [[FTDI USBシリアル変換アダプター(5V/3.3V切り替え機能付き)|http://www.amazon.co.jp/dp/B009AME9R4]]
