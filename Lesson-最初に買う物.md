# SDカード

Raspberry PiとSDカードは相性問題があるため、注意が必要。
最悪の場合、全く起動しないこともある。

手元の環境で起動確認が出来ているのは以下のSDカード。

|Manifacture|Type|Size(GB)|Class|Model     |確認環境            |
|:----------|:---|:-------|:----|:---------|:-------------------|
|Kigston    |SDHC|8       |10   |SD10V/8GB |Raspberry pi Type-B |
|Kigston    |SDHC|16      |10   |SDC10/16GB|Raspberry pi Type-B |
|Kigston    |SDHC|16      |10   |SDC10/16GB|Raspberry pi Type-B+|

なお、elinux.orgにはさらに多くの情報が掲載されている。

* [[elinux.org > RPi SD cards|http://elinux.org/RPi_SD_cards]]

# 電源アダプタ

Raspberry Piは起動時に500mA以上使用するため、PCからの給電では足りない。
そのため、USB電源アダプタなどを使用してRaspberry Piを起動することになる。

2A給電出来るタイプが便利だが、1A給電出来るタイプでも問題はない。
1A程度であれば、100均で200円程度出せば購入出来る。

# Micro USBケーブル

スマートフォンなどを給電出来るものであれば良い。
100均で購入可能。

# その他

* USBキーボード
* USBマウス
* LANケーブル
* HDMIケーブル
