# OpenWrt Part 1
## 開發環境
* 官方網站：[OpenWrt官網](https://wiki.openwrt.org/)
* 連線：PuTTy(遠端)、WinSCP(SFTP)
* 注意事項：初始系統沒有開啟SFTP server，要手動開啟

## OpenWrt 系統介紹(英文說明比較詳細)
* OpenWrt 是一種針對嵌入式設備（通常是無線分享器）且具備高度可擴展性的 GNU/Linux 發行版本。和其他針對這些分享器的發行版本不同的是，OpenWrt 是從基礎建構成為一個功能齊全、易於修改的作業系統以提供您的分享器使用。在實踐使用上，這意味著您可以擁有只包含您需要的功能、比其他的發行版本更強勁而不臃腫的 Linux 內核。
[參考資料](https://wiki.openwrt.org/about/start)

## 開啟SFTP
* [官方網站 SFTP server](https://wiki.openwrt.org/doc/howto/sftp.server)

## 校正設備時間

### 軟體安裝包(待整理)
[說明文件](https://wiki.openwrt.org/zh-cn/doc/techref/opkg)
* 安裝指令 opkg
* 搜尋package     opkg search <fullname>
* 列出符合條件的 package opkg list | grep <myword>

### 更新 python的pip
* python版本 2.7.9
* pip版本 1.5.6 (目前9.)更新指令`pip install -U pip`
* 列出符合條件的 package opkg list | grep <myword>

### 背景執行程式(未驗證)
[參考資料：鳥哥的linux私房菜](http://linux.vbird.org/linux_basic/0440processcontrol.php)