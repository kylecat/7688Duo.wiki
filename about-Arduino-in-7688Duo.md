# Arduino摸索 part1
## 開發環境
* 參考資料：[[CodeData]mBlock & Arduino（1）哈囉！LED！](http://www.codedata.com.tw/social-coding/mblock-arduino-1-hello-led/)
1. 安裝 Arduino IED
2. 記得增加7688Duo的擴充
* [補充資料](http://yhhuang1966.blogspot.tw/2015/09/arduino.html)

### Step 1：設定 7688 Duo 開發板環境
採用的開發工具皆為官方所提供的 Arduino Software (IDE)，操作步驟如下:

* 下載開發工具
* 安裝後使用micro-USB與電腦連線，利用我的電腦確認目前連線serial port
* 開啟 Arduino IDE，安裝 LinkitSmart 套件，先點選Preferences，在 Additional Boards Manager URLs 加入連結: http://download.labs.mediatek.com/package_mtk_linkit_smart_7688_test_index.json
* 在 Arduino IDE的 Boards Manager下載安裝驅動程式 

[參考資料：[ Linkit smart 7688 ] LinkIt Smart 7688 / 7688 Duo 基礎教學](http://oranwind.org/linkit-7688-linkit-smart-76887688-duo-ji-chu-jiao-xue/)

## 安裝 mBlock(不支援：跳過)

# Arduino摸索 part2
## 程式碼結構
### 引入外部的資料庫
* 範例：#include "DHT.h" //待確認

### 引入內部的資料庫
* 範例：#include <DHT.h> //待確認

### 宣告區
* 主要功能：放平常容易改設定的參數(如：pin腳位)
* 範例：#define DHTPIN 12

### 自訂程式區
* 主要功能：在啟動區或循環區會呼叫的函數，先寫在這邊

### 啟動區(void setup(){})：**必要**
* 主要功能：設定使用pin、通訊port設定、初始化
* micro SD port:Serial.begin(9600);
* MCU對MPU port:Serial1.begin(57600);

### 循環區(void loop(){})：**必要**
* 主要功能：讓arduino一直做重複的工作

# Arduino摸索 part3
[官方網站教學](https://www.arduino.cc/en/Tutorial/HomePage)
## 目標：實作每個範例(陸續補充)
* Built-In Examples **必要**
* Examples from Libraries 
* Foundations **必要**

# Arduino摸索 part4
## 目標：讀取溫溼度資料並轉發給MPU
## 資料格式：JSON
## 需要零件：DHT11溫溼度感測模組
## 程式碼：DHT11

# particalate sensor (PMS5003(G5))
[懸浮微粒感測器 G5(PMS5003) 與 G7(PMS7003) 比較](http://aqicn.org/sensor/pms5003-7003/)

# CO2 Sensor (MH-Z19)
[AirQuality-CO2-MH-Z14.ino](https://github.com/empierre/arduino/blob/master/AirQuality-CO2-MH-Z14.ino)

[MH-Z19 UART 和 PWM讀值比較 ](http://electronics.stackexchange.com/questions/262473/mh-z19-co2-sensor-giving-diferent-values-using-uart-and-pwm)

[Z19範本](https://github.com/jehy/arduino-esp8266-mh-z19-serial)

# 0.96 inch OLED I2C (PMS5003(G5))
[SSD1306 oled driver library](https://github.com/adafruit/Adafruit_SSD1306)
[參考資料](http://arduino-er.blogspot.tw/2016/04/nodemcu-esp8266-to-display-on-128x64.html)

## Arduino撰寫自己的程式庫
* [Arduino撰寫自己的程式庫](http://yehnan.blogspot.tw/2013/01/arduino.html)
* [C++學習資源](http://pydoing.blogspot.tw/2012/10/cpp-Understanding-of-cpp-progamming-language.html)

## 把數據打包成JASON格式
*
*[ArduinoJsonWiKi](https://github.com/bblanchon/ArduinoJson/wiki/Encoding-JSON)