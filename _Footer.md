# Arduino教程 part2
## 開始coding
### 程式碼結構
1. 引入外部資料庫
2. 宣告區
3. 自訂程式區

4. 啟動區(void setup(){})：**必要**

* 主要功能：
* micro SD port:Serial(9600); 
* MCU對MPU port:Serial1(19200);
`void setup() {                
  pinMode(2, OUTPUT);     
}`

5. 循環區(void loop(){})：**必要**
5. 1. 主要功能：

`void loop() {
  digitalWrite(2, HIGH);
  delay(1000);
  digitalWrite(2, LOW);
  delay(1000);
}`