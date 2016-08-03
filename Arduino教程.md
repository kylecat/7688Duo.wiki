# Arduino教程 part1
## 開發環境
* 參考資料：[[CodeData]mBlock & Arduino（1）哈囉！LED！](http://www.codedata.com.tw/social-coding/mblock-arduino-1-hello-led/)
1.安裝 Arduino IED
2.記得增加7688Duo的擴充
### Step 1：設定 7688 Duo 開發板環境
採用的開發工具皆為官方所提供的 Arduino Software (IDE)，操作步驟如下所示:

2.1.下載開發工具
2.2.安裝後使用micro-USB與電腦連線，利用我的電腦確認目前連線serial port
2.3.開啟 Arduino IDE，安裝 LinkitSmart 套件，先點選Preferences，加入 Additional Boards Manager URLs 如下連結: http://download.labs.mediatek.com/package_mtk_linkit_smart_7688_test_index.json
2.4.在 Arduino IDE的 Boards Manager下載安裝驅動程式 

[參考資料：[ Linkit smart 7688 ] LinkIt Smart 7688 / 7688 Duo 基礎教學](http://oranwind.org/linkit-7688-linkit-smart-76887688-duo-ji-chu-jiao-xue/)

## 安裝 mBlock(不支援：跳過)

# Arduino教程 part2
## 開始coding
### 程式碼結構
1. 引入外部資料庫
2. 宣告區
3. 自訂程式區

4. 啟動區(void setup(){})：**必要**

4.1. 主要功能：
4.2. micro SD port:9000 
`void setup() {                
  pinMode(2, OUTPUT);     
}`
5.循環區(void loop(){})：**必要**
5.1.主要功能：
`void loop() {
  digitalWrite(2, HIGH);
  delay(1000);
  digitalWrite(2, LOW);
  delay(1000);
}`