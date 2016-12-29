[官方網站](https://www.raspberrypi.org/)

[參考資料](https://sites.google.com/site/raspberypishare0918/home)

http://blog.itist.tw/2016/03/using-raspberry-pi-3-as-wifi-ap-with-raspbian-jessie.html

[安裝 DS3231模組](https://www.taiwaniot.com.tw/shop/extended-module/raspberry-pi-part/ds3231-rtc-%E9%AB%98%E7%B2%BE%E5%BA%A6%E6%99%82%E9%90%98%E6%A8%A1%E7%B5%84-%E9%81%A9%E7%94%A8-raspberry-pi-%E6%A8%B9%E8%8E%93%E6%B4%BE%E5%85%A8%E7%B3%BB%E5%88%97%E9%96%8B%E7%99%BC%E6%9D%BF/)

[顯示中文](http://www.kenming.idv.tw/raspberry-pi_post-installation_and_zh-tw-locale_building)

[安裝nginx,uwgi,django](http://yehnan.blogspot.tw/2015/12/raspbiannginxphpuwsgidjango.html)

要修改地方：

1. 安裝後nginx 位置在 /usr/local/nginx/sbin/nginx  <--在安裝目錄下的sbin資料夾中
2. 要把nginx添加到系統指令李：sudo ln -s /usr/local/nginx/sbin/nginx /usr/local/sbin/nginx (增加連結到默認的PATH)
3. 處理Failed to start nginx.service: Unit nginx.service failed to load: No such file or directory 
4. 系統服務載入失敗Active: failed (Result: timeout)：找不到nginx.pid檔(nginx啟動後放在/usr/local/nginx/logs/資料夾下)

** 增加nginx.service檔 位置：/lib/systemd/system/nginx.service

** 從新讀取 systemctl ：sudo systemctl daemon-reload

============nginx.service檔內容============

[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
PIDFile=/usr/local/nginx/logs/nginx.pid  #指定pid檔位置 /run/ ; /var/run/ 都不會有
ExecStartPre=/usr/sbin/nginx -t
ExecStart=/usr/sbin/nginx
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target

============nginx.service檔內容============

# uWsgi 啟動
* 在/etc/init.d/ 底下建立一個uwsgi的檔案(權限755)
* 查詢啟動狀態 sudo service uwsgi status (啟動：start 停止：stop)

============uWsgi .service檔內容============
`#!/bin/sh`
`#chkconfig: 2345 55 25`
`#Description: Startup script for uwsgi webserver on Debian. Place in /etc/init.d and`
`#run 'update-rc.d -f uwsgi defaults', or use the appropriate command on your`
`#distro. For CentOS/Redhat run: 'chkconfig --add uwsgi'`
 
`###BEGIN INIT INFO`
`#Provides:          uwsgi`
`#Required-Start:    $all`
`#Required-Stop:     $all`
`#Default-Start:     2 3 4 5`
`#Default-Stop:      0 1 6`
`#Short-Description: starts the uwsgi web server`
`#Description:       starts uwsgi using start-stop-daemon`
`###END INIT INFO`
 
`#Author:   licess`
`#website:  http://lnmp.org`
 
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
DESC="uwsgi daemon"
NAME=uwsgi
DAEMON=/usr/local/bin/uwsgi
CONFIGFILE=/etc/$NAME.ini  # <---修改成匯入ini的絕對路徑
PIDFILE=/var/run/$NAME.pid
SCRIPTNAME=/etc/init.d/$NAME
 
set -e
[ -x "$DAEMON" ] || exit 0
 
do_start() {
    $DAEMON $CONFIGFILE || echo -n "uwsgi already running"
}
 
do_stop() {
    $DAEMON --stop $PIDFILE || echo -n "uwsgi not running"
    rm -f $PIDFILE
    echo "$DAEMON STOPED."
}
 
do_reload() {
    $DAEMON --reload $PIDFILE || echo -n "uwsgi can't reload"
}
 
do_status() {
    ps aux|grep $DAEMON
}
 
case "$1" in
 status)
    echo -en "Status $NAME: \n"
    do_status
 ;;
 start)
    echo -en "Starting $NAME: \n"
    do_start
 ;;
 stop)
    echo -en "Stopping $NAME: \n"
    do_stop
 ;;
 reload|graceful)
    echo -en "Reloading $NAME: \n"
    do_reload
 ;;
 *)
    echo "Usage: $SCRIPTNAME {start|stop|reload}" >&2
    exit 3
 ;;
esac
 
exit 0

uwsgi
============uWsgi .service檔內容============