# Linkit smart 7688 / 7688 Duo 硬體規格
LinkIt Smart 7688 與 7688 Duo 這款開發板有內置 Wifi， 兩個 MICRO USB，一個 Micro 插槽，Pin-out 包含 GPIO, I2C, I2S, SPI, UART, PWM。差別在於 7688 Duo，多了一顆 ATmega32U4 MCU，相關規格細節如下所述

## MCU 規格 (7688 Duo 才有)
* Microcontroller : ATmega 32U4，用於處理基本 I/O 功能
* Operating Voltage : 3.3V
* Digital I/O Pins : 23
* PWM Channels : 8
* Flash memory : 32 KB

## MT7688AN MPU 規格
這顆 MCU 有 128MB 的 DDR2 RAM, 用來當作 Web server 或是處理 Camera 影像串流可說是相當足夠

* Microcontroller : * MT7688AN * 可以運行一個基於 Linux based OpenWRT 操作系統，7688 上的 32mb flash 已經包含了這個 linux 作業系統, 且可以支援 Node.js、Python 並且透過 Package manager 來自由安裝其他套件
* Architecture : MIPS @580MHz
* WiFi : IEEE 802.11b/g/n
* USB Type-A : 2.0 Host
* Card Reader : Micro-SD only
* RAM : 128MB DDR2
* Flash Memory : 32 MB

[資料來源-規格](http://oranwind.org/linkit-7688-linkit-smart-76887688-duo-ji-chu-jiao-xue/)

##  訊息的控制架構

![控制架構](https://iamblue.gitbooks.io/linkit-smart-nodejs/content/zh-TW/intro/7688&Duo.png)

***
##  系統架構

![系統架構](http://i.imgur.com/DxBmyLi.png)

***
##  7688Duo的腳位圖

![7688Duo的腳位](http://www.icshopping.com.tw/368030800843/desc2.png)

# 系統初始化 (開發手冊P16 2.3.2節)

* 插上電源後請靜置一段時間讓它完成開機 ( 這步驟一定要做 )。

* LinkIt smart 7688 && LinkIt smart 7688 Duo: wifi 鍵按下 20 秒。

* 放開後，就會開始看到橘色燈閃爍代表 reset 中

* 靜置一段時間後，用你的電腦觀察是否有新的 LinkIt_smart_7688_XXXX 若有代表即完成。

[資料來源-LinkIt smart 7688 x Nodejs](https://iamblue.gitbooks.io/linkit-smart-nodejs/content/zh-TW/intro/reset_7688.html)

## wifi掛點急救：解磚──更新韌體（firmware update）
我們將完整的做法詳列如下：

1. 從MTK官網下載啟動映像檔 lks7688.img。

2. 將I備妥的檔案複製到USB隨身碟（handy drive）的根目錄（root directory）下（根目錄不需清空）。

3. 將此隨身碟連到7688 Duo的USB埠（port）![7688Duo 接USB](http://blog.cavedu.com/wp-content/uploads/2016/07/004-1-1024x819.png)

4. 同時按下Wi-Fi及MPU的重置鈕，再放開MPU重置鈕後，Wi-Fi的LED燈會亮起，等燈號熄滅再放開WiFi鈕。

5. 此時7688 Duo會開始讀取啟動程式（Wi-Fi LED會快速閃爍）並將它升級（upgrade）。[YouTube「MediaTek LinkIt™ Smart 7688 tutorial - Bootloader upgrade with USB」影片](https://youtu.be/FFPtL2ZKKD8)

[資料來源-linkit-smart-7688-duo-wi-fi-掛點急救篇](http://blog.cavedu.com/%E7%89%A9%E8%81%AF%E7%B6%B2/linkit/linkit-smart-7688-duo-wi-fi-%E6%8E%9B%E9%BB%9E%E6%80%A5%E6%95%91%E7%AF%87/)

## 設定
* AP的初始IP位置 192.168.100.1

### 無法設定為station mode時的解決方法

* 網頁設定好從開機會跳回AP mode  --> 用PuTTY連進去使用System Console

*輸入：`
uci set wireless.sta.ssid=MyAP

uci set wireless.sta.encryption=psk2

uci set wireless.sta.key=12345678

uci set wireless.sta.disabled=0

uci commit

wifi 
`

# 參考資料

1. [官方網站](https://labs.mediatek.com/site/zntw/developer_tools/mediatek_linkit_smart_7688/hdk_intro/index.gsp)

2. [原廠韌體](https://labs.mediatek.com/site/zntw/developer_tools/mediatek_linkit_smart_7688/sdt_intro/index.gsp)

3. [開發手冊](https://mediatek-stage.developerprogram.org/fileMedia/download/87c801b5-d1e6-4227-9a29-b5421f2955ac#page=45&zoom=auto,70,239)

4. [原廠文件](https://labs.mediatek.com/fileMedia/download/4ef033b8-80ca-4cdb-9ad6-1c23836c63de)

