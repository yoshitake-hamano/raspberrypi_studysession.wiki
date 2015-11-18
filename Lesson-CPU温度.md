# CPU温度を定期的に観測

自宅で24時間稼働させているRaspberry piが数か月に一度動かなくなる。
一度動かなくなると再起動しようとしても全く動かず、
SDカードのイメージを書き直してやっと動くようになる始末だった。

そんな中、Raspberry piが熱に弱いとの記事を見つけたので
実際何度ぐらいになるのかを記録することにした。


## CPU温度を/var/log/thermalに記録

~~~.bash:/etc/cron.hourly/thermal
#!/bin/sh
#

THERMAL_LOG=/var/log/thermal

if [ ! -f ${THERMAL_LOG} ]; then
  touch ${THERMAL_LOG}
  echo "time,thermal" > ${THERMAL_LOG}
fi

echo "`date --rfc-3339=seconds`,`cat /sys/class/thermal/thermal_zone0/temp`" >> ${THERMAL_LOG}
~~~

## ログを添付して所定のメールアドレスに送信

~~~.bash:/var/spool/cron/crontabs/pi
11 0,12 * * * uuencode /var/log/thermal thermal.csv | mail -s thermal xxx@gmail.com
~~~

Smart phoneなどで受信し、添付ファイルをアプリで表示すれば時系列グラフとして表示可能。
