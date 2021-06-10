# 1. Arduinoとは
- 簡単に言うとコンピュータ
- PCからプログラムを書き込んで実行できる
- ピンでLEDなどの素子と接続できる
- PC or バッテリーから電源供給
# 2. LED_BUILTIN を光らせてみよう
## 内容
- Arduinoの基板上に埋め込まれているLEDを光らせてみる
- これはすべて旧メンバーがやってみせる
## コード
``` cpp
void setup(){
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop(){
  digitalWrite(LED_BUILTIN, HIGH);
  delay(2000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(2000);
}
```
## コードの簡単な解説
### void setup(){}
- 一度だけ実行される関数
- ピンの定義とかする
## void loop(){}
- 何度も繰り返し実行される

# 2. ブレッドボード上のLEDを光らせてみよう
## 内容
- ブレッドボード上のLEDを光らせる
- 3番ピン，LED，抵抗，GNDピン　を直列に接続する
- プログラムは旧メンバーが書き，回路は新メンバーに組んでもらう
## ブレッドボードとは
- 回路を簡単に作るための基盤のようなもの
- ピンを刺して使う
- 内部構造は「ブレッドボード　中身」とかで検索してもろて
## コード1
- LED＿BUILTINをピン番号に変えればよい
``` cpp
void setup(){
  pinMode(3, OUTPUT);
}

void loop(){
  digitalWrite(3, HIGH);
  delay(2000);
  digitalWrite(3, LOW);
  delay(2000);
}
```
## 光らない場合は？
- テスターで回路の電圧，電流を調べてみる
- 回路図を簡単でいいので描いてみる
- LEDが逆に接続されていることが多い
## コード2
- プログラムが複雑になると，ピン番号が分からなくなってしまう
- ピン番号に分かりやすい名前をつける
``` cpp
int LED = 3;

void setup(){
  pinMode(LED, OUTPUT);
}

void loop(){
  digitalWrite(LED, HIGH);
  delay(2000);
  digitalWrite(LED, LOW);
  delay(2000);
}
```
## コード2の簡単な解説
### int LED = 3;
- 「LED」と言う名前の箱(変数)に「3」という数字を入れた
- 「int」は「integer」，つまり整数のこと
# 3. 複数のLEDを順番に光らせてみよう
## 内容
- 赤，黄，緑，青のLEDを順に光らせる
- これはすべて新メンバーがやる
## コード1
``` cpp
int RED = 3;
int YELLOW = 5;
int GREEEN = 9;
int BLUE = 12;

void setup() {
  pinMode(RED, OUTPUT);
  pinMode(YELLOW, OUTPUT);
  pinMode(GREEEN, OUTPUT);
  pinMode(BLUE, OUTPUT);
}

void loop() {
  digitalWrite(RED, HIGH);
  delay(500);
  digitalWrite(RED, LOW);
  delay(500);
  digitalWrite(YELLOW, HIGH);
  delay(500);
  digitalWrite(YELLOW, LOW);
  delay(500);
  digitalWrite(GREEEN, HIGH);
  delay(500);
  digitalWrite(GREEEN, LOW);
  delay(500);
  digitalWrite(BLUE, HIGH);
  delay(2000);
  digitalWrite(BLUE, LOW);
  delay(2000);
}
```
## コード2(余裕があれば)
- コード1は少し煩雑
- for文を使って短くできないか？
``` cpp
// 後でコード書きます
```
# 4. LEDの明るさを調整してみよう(余裕があれば)
## 内容
- analogWriteでLEDにPWM信号を送り，明るさを変える
- これは，旧メンバーがコードを書く．回路はそのままでよい．
## コード
- digitalがあるならanalogもありそうでは？
- あります
``` cpp
int LED = 3;

void setup(){
  pinMode(LED, OUTPUT);
}

void loop(){
  analogWrite(LED, 255);
  delay(2000);
  analogWrite(LED, 50);
  delay(2000);
  analogWrite(LED, 0);
  delay(2000);
}
```
## コードの簡単な解説
### analogWrite(ピン番号，数字[0~255]);
- 第二引数(0~255)で電圧を256段階に指定できる
## 疑問1
- Arduinoのピンからは0Vか3.3Vの電圧しか出せない
- なのになぜその中間の明るさを実現できるのか？
### ヒント
- このLEDは本当に中間の明るさなのだろうか　人間にそう見えているだけではないだろうか
- キーワード「蛍光灯」
### 答え
- 点灯(3.3V)と消灯(0V)を高速で繰り返すことで，中間の明るさに見える
- こういった信号をPWM信号という
- 「PWM波」と検索したら波形が出てくる
- onとoffの比を「Duty比」という
## 疑問2
- なぜ0から255というキリの悪い数字なのか？
### ヒント
- 256段階の「256」という数字にピンとこないか？
- そもそも人間の「キリがいい」とは何か？ 10の倍数？ なぜ10の倍数？ だれかが決めたから？ 計算機の場合は？
### 答え
- 256 = 2^8
- 8ビット
- コンピュータは2^nをキリがいいと捉える　2進数で表現されているから
- 今後出会う数字が2^nにかどうか，気にすると良い