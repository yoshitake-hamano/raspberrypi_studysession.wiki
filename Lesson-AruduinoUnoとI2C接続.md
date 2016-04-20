# 概要

Raspberry piとAruduino UnoをI2C接続する。
Raspberry PiをMasterとしArduino UnoをSlaveとして接続することで、

- Raspberry PiはTCP/IPのGateway
- Arduino UnoはSensor、もしくはActuator

と分担して実装することが可能となる。
Raspberry Piにない機能、ADCなどを使用出来るようになるので
選択肢の一つとして使えるようになっておいたほうが良い。

# 準備

## 部品

| 部品                                           | 説明                 |
|------------------------------------------------|----------------------|
| Raspberry Pi                                   |                      |
| Arduino Uno                                    |                      |
| ブレッドボード・ジャンパーコード（オスーメス） | 4本                  |

## 設定

- Raspberry PiからI2Cを使えるように設定（未説明）
- Raspberry PiとAruduino Unoを接続（未説明）

上記準備は揃っているものとする。

# Aruduino Uno

## 機能概要

- Slave Addressは0x04
- 0x01をi2csetされたらLED13（Aruduino Uno上のLED）をトグル
- i2csetされたら値を保持(received)
- i2csetされたら値をprint
- i2cgetされたらreceivedを返す

## ソースコード

```
#include <Wire.h>

#define SLAVE_ADDRESS 0x04
#define LED_PIN       13

boolean ledOn = false;
int received  = 0;

void setup()
{
  pinMode(LED_PIN, OUTPUT);

  Wire.begin(SLAVE_ADDRESS);
  Wire.onReceive(onReceive); 
  Wire.onRequest(onRequest);

  Serial.begin(9600);
  Serial.println("Initialized.");
}

void loop(){
}

void onReceive(int n){
  received = Wire.read();
  Serial.println(received);
  if (received == 1){
    toggleLED();
  }
}

void toggleLED(){
  ledOn = !ledOn;
  digitalWrite(LED_PIN, ledOn);  
}

void onRequest(){
  Wire.write(received);
}
```

# Raspberry Pi

## 概要

Bashから確認出来るので非常に簡単。

## 動作確認

Slave Address 0x04のArduino Unoを認識しているか否かを確認する。

```
$ sudo i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- 04 -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

LEDをON/OFFする。

```bash
$ sudo i2cset -y 1 0x04 0x01
```

receivedの値を取得する。

```bash
$ sudo i2cget -y 1 0x04
0x01
```

i2csetで別の値を設定し、i2cgetで取得する。

```bash
$ sudo i2cset -y 1 0x04 0x13
$ sudo i2cget -y 1 0x04
0x13
```
