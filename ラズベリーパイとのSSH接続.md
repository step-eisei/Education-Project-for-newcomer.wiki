### ラズパイの環境構築
- raspberry piとPCでSSH接続(サーバとサーバとを通信するための暗号化方式の一つ)するために，通信用のアプリであるTeraTermとそれをサポートするiTunesを入れる必要がある
- ラズパイにwifi接続をする必要がある
- 書き込むには，nanoで直接書き込む方法とgithubからpullする方法がある
この3つを理解すればとりあえず，ラズパイでいろいろ作れるよ

### 手順
- 1. [Teraterm](https://forest.watch.impress.co.jp/library/software/utf8teraterm/)と[iTunes](https://www.apple.com/jp/itunes/)をダウンロード
- 2. ラズベリーパイをmicrousb-usbタイプAのコードでPCに接続し，[このページ](https://hinablo.hinasur.com/2021/07/12/%E3%80%90ssh%E6%8E%A5%E7%B6%9A%E3%81%BE%E3%81%A7%E3%80%91raspberry-pi-zero-w%E3%82%92windowspc%E3%81%A0%E3%81%91%E3%81%A7%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%99%E3%82%8B/)の「ドライバの用意」の項目だけ書いてあるとおりにすすめる(何をしているかというと，windows10からusbアダプタとして認識されるラズパイを外部ネットワークとして認識させるためのドライバを導入し，更新している)
- 3. Teratermを起動し，ホスト名を「raspberrypi.local」とし実行する←綴り間違えないように！
- 4. 変なのが出て来ても続行を押し，ユーザー名「pi」，パスワード「raspberry」を入力する
- 5. pi@raspberry：みたいなのが出てきたら成功！ここからは「ラズパイ　CUI」って調べて色々遊んでみてください
### 参考サイト
- [Raspberry Pi ユーザのための SSH超入門 TeraTerm編](https://nw-electric.way-nifty.com/blog/2017/03/raspberry-pi-ss.html)  
- [SSH接続で raspberry pi zero の設定を行う１（インターネットに接続する）](http://srlt.blog.jp/archives/10000356.html)  
- [Windowsからラズベリーパイ(Raspberry Pi Zero WH)接続で「無効なホスト」エラー](https://www.ma-chanblog.com/2019/02/raspi-err-invalid-host.html)  
- [同じLAN内に接続したRaspberry PiのIPアドレスを調べる](https://qiita.com/xshell/items/af4e2ef8d804cd29e38e)  
- [Raspbian Liteの初期設定 令和2年(2020年)3月版](https://denor.jp/raspbian-lite%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A-%E4%BB%A4%E5%92%8C2%E5%B9%B42020%E5%B9%B43%E6%9C%88%E7%89%88)
- [ラズベリーパイ(Raspberry Pi Zero WH)の初期設定(ディスプレイ、キーボードなし)](https://www.ma-chanblog.com/2019/02/raspi-initial-setting.html)
- [【Raspberry Pi 2】SSH接続にてこずった…](http://memoofcocoyan.seesaa.net/article/449274636.html)
- [USB 1本とSDカードライタだけでできるUSB OTGを用いたRapsberry Pi Zero WH のセットアップ](https://qiita.com/Liesegang/items/dcdc669f80d1bf721c21)
- [USBケーブル１本でRaspberry Pi Zeroの電源とネットワークを兼用させるUSB-OTGの設定方法](https://www.boardgamepark.com/entry/USB-OTG)
- [[Raspberry Pi] Wi-FiやIPアドレスの設定を行う方法](https://dev.classmethod.jp/articles/raspberrypi-remote-connect/)
- [RaspberryPiを使ってみよう！　～その１ Raspbian(Buster)初期設定編～](https://elchika.com/article/b0258599-8df9-4017-9490-70ca8c33de5c/#h_SSH%E7%94%A8%E3%83%9D%E3%83%BC%E3%83%88%E7%95%AA%E5%8F%B7%E3%81%AE%E5%A4%89%E6%9B%B4)
- [【ssh接続まで】Raspberry Pi Zero WをWindowsPCだけでセットアップする](https://hinablo.hinasur.com/2021/07/12/%E3%80%90ssh%E6%8E%A5%E7%B6%9A%E3%81%BE%E3%81%A7%E3%80%91raspberry-pi-zero-w%E3%82%92windowspc%E3%81%A0%E3%81%91%E3%81%A7%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%99%E3%82%8B/)