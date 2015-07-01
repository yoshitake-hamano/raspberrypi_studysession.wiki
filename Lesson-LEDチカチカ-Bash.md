# 概要

本ページでは、コンソールからbashのみを利用してLEDチカチカを行います。
追加で必要なライブラリもないため、一番簡単に実施することが可能です。

# 準備

## 回路図

![raspberrypi led schematic](images/raspberrypi_led_schematic.png)

## OSインストール後、1回だけ実施

GPIOを操作するには、Root権限もしくはGPIO権限が必要となります。
この例では、デフォルトユーザであるpiをGPIOグループに所属させることで上記を満たします。

````.bash
$ sudo usermod -aG gpio pi
````

## OS起動後、1回だけ実施

````.bash
# GPIO4を使用する
$ echo 4 > /sys/class/gpio/export
# GPIOを出力ピンとして利用する
$ echo out > /sys/class/gpio/gpio4/direction
````

# LED変更

## ON

````.bash
$ echo 1 > /sys/class/gpio/gpio4/value
````

## OFF

````.bash
$ echo 0 > /sys/class/gpio/gpio4/value
````

## ON/OFF切り替え

1秒ごとにON, OFFを切り替えます

````.bash
$ while true; do echo 1 > /sys/class/gpio/gpio4/value; sleep 1; echo 0 > /sys/class/gpio/gpio4/value; sleep 1; done
````
