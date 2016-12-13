# Linkit smart 7688 / 7688 Duo 硬體規格
LinkIt Smart 7688 與 7688 Duo 這款開發板有內置 Wifi， 兩個 MICRO USB，一個 Micro 插槽，Pin-out 包含 GPIO, I2C, I2S, SPI, UART, PWM。差別在於 7688 Duo，多了一顆 ATmega32U4 MCU，相關規格細節如下所述

# MCU 規格 (7688 Duo 才有)
* Microcontroller : ATmega 32U4，用於處理基本 I/O 功能
* Operating Voltage : 3.3V
* Digital I/O Pins : 23
* PWM Channels : 8
* Flash memory : 32 KB

# MT7688AN MPU 規格
這顆 MCU 有 128MB 的 DDR2 RAM, 用來當作 Web server 或是處理 Camera 影像串流可說是相當足夠

* Microcontroller : * MT7688AN * 可以運行一個基於 Linux based OpenWRT 操作系統，7688 上的 32mb flash 已經包含了這個 linux 作業系統, 且可以支援 Node.js、Python 並且透過 Package manager 來自由安裝其他套件
* Architecture : MIPS @580MHz
* WiFi : IEEE 802.11b/g/n
* USB Type-A : 2.0 Host
* Card Reader : Micro-SD only
* RAM : 128MB DDR2
* Flash Memory : 32 MB

[官方網站](https://labs.mediatek.com/site/zntw/developer_tools/mediatek_linkit_smart_7688/hdk_intro/index.gsp)

[原廠韌體](https://labs.mediatek.com/site/zntw/developer_tools/mediatek_linkit_smart_7688/sdt_intro/index.gsp)

[開發手冊](https://mediatek-stage.developerprogram.org/fileMedia/download/87c801b5-d1e6-4227-9a29-b5421f2955ac#page=45&zoom=auto,70,239)

[原廠文件](https://labs.mediatek.com/fileMedia/download/4ef033b8-80ca-4cdb-9ad6-1c23836c63de)

[資料來源](http://oranwind.org/linkit-7688-linkit-smart-76887688-duo-ji-chu-jiao-xue/)