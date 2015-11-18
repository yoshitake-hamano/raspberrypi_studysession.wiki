# 概要

本項目ではトランジスタを使ってDCモーターを制御します。
一番単純な回路で制御するため、逆回転は出来ません。
逆回転を行いたい場合、もう少し複雑な回路を組む、もしくはモータードライバの使用を検討してください。

なお、ミニ四駆などで使われる3V駆動のDCモーターを制御します。

# 準備

## 部品

| 部品            | 説明                 |
|-----------------|----------------------|
| DCモーター      | ミニ四駆用などで良い |
| NPNトランジスタ | C1815                |
| コンデンサ      | 47uF                 |
| ダイオード      | 1N4007               |

## 回路図

![raspberrypi dc motor schematic](images/raspberrypi_dc_motor.png)

## 完成写真

![raspberrypi dc motor overview](images/raspberrypi_dc_motor_overview.jpg)
![raspberrypi dc motor detail](images/raspberrypi_dc_motor_detail.jpg)

## GPIO

~~~.bash
echo 4 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio4/direction
~~~

# 制御

## モーターを回転

~~~.bash
echo 1 > /sys/class/gpio/gpio4/value
~~~

## モーターを停止

~~~.bash
echo 0 > /sys/class/gpio/gpio4/value
~~~
