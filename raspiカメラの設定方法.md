- 必要なもの
    - raspberry pi　(ここではzero)＋picamera(V2を使用)
    - tera term (Linux OSをPCのOSからSSHで操作するため)
    - iTunes (Bounjourの代わりにインストールすることで，IPアドレスの記入を省略)
    - USBケーブル(タイプC)

- 手順
    - 1. raspberrypizero にSDカードがささっていることを確認し，PCとraspberry pi zeroをUSBでつなぐ
    - 2. teratermを起動， デバイス名をraspberrypi.localとする
    - 3. OKを押したのち，デバイス名を 'pi', パスワードを'raspberry' (綴りミスらないように)
    - 4. sudo raspi-config で設定画面へ
    - 5. interface~　を選択し，cameraへ進む
    - 6. enableにしたいか聞かれるので，許可し，最初の画面にもどったらfinishで離脱
    - 7. 一応，sudo apt-get update と　sudo apt-get upgrade をしておく
    - 8. vcgencmd get_camera のコマンドを実行し　supported=1 detected=1　が出るか確認（supported=1 detected=0のときは接続不良）
    - 9. sudo raspistill -o ファイル名.jpg　で写真を撮影，lsで保存されているか確認
    - 10. 

### 参考サイト
- [Raspberry Pi Zeroとカメラを接続して定点観測しよう](https://codezine.jp/article/detail/11194)
- [PiCam異常時の現象](https://research.itplants.com/?p=1617)  
ラズパイカメラの認識デバックに有用
- [Raspberry Pi Zero V1.3＋カメラモジュールでミニ定点カメラを作ろう！](https://deviceplus.jp/hobby/raspberrypi_entry_043/)  
ケーブルの取り付け方について記載