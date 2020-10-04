###### tags:`software/hardware`

# Raspberry Pi Model 3B+ インストール手順(Windows10)
## 必要なもの
1.Raspberry Pi Model 3B+
2.SDカード(64GB以上の場合はフォーマットの手順が異なる)
3.外部メモリカードリーダー(PCからSDカードにOSをインストールする際に必要)
3.USB接続キーボード
4.USB接続マウス
5.HDMI-HDMIケーブル(Raspberry Piと外部モニタを接続)
6.モバイルバッテリー(Raspberry Piの電源)
7.Raspberry Pi用のケース(無くても良いがあった方が良い)

# SDカードにOSをインストール
まずは以下のサイトにてNOOBSのDownload ZIPをインストールする.
https://www.raspberrypi.org/downloads/noobs/
インストールしたZIPファイルを解凍する.
次にSDカードに先ほど解凍したファイルをコピーして書き込むためにフォーマットを行う必要がある.
ここでフォーマットでは注意が必要である.通常**Raspberry Piのフォーマット形式はFAT16,FAT32のみ対応**しているため, 32GB以上のSDカードを使用する場合にはフォーマットの手順が異なる.以下で場合分けしながら説明する.

## 32GB以下のSDカードを使用する場合
以下のサイトを参考に行うと良い.
https://qiita.com/henjiganai/items/2b39dd8cbc3cc3cbe4a4
## 32GB以上のSDカードを使用する場合
**基本的に32GB以上ではフォーマット形式はexFATやNTFSなどであるがRaspberry Piではこれらのフォーマットは対応していないため, boot出来ない.**　そこで以下のサイトを参考に無理やり32GB以上のSDカードのフォーマット形式をFAT32に変更する必要がある.
http://www.ridgecrop.demon.co.uk/index.htm?guiformat.htm
上記サイトのGUIの写真をクリックすることでダウンロード出来る.
後はStratボタンを押してフォーマットを行う.

SDカードのフォーマットが完了したら, 先ほど解凍したZIPファイルをSDカードにコピーすれば良い.

# Raspberry Piのセッティング
SDカードをRaspberryPiに接続後,マウス, キーボード、HDMIケーブルを接続.最後に電源(モバイルバッテリー)を接続するとRaspberryPiが起動.

## Raspberry PiにRaspbian Fullをインストール
下にあるLanguageから日本語を選択. 上の選択からwi-fiの設定ボタンを押して, wi-fiを選択後パスワードを入力する. そのあと左上にあるインストールボタンを押してインストール開始. 

## SSH接続を有効にする
Raspberry Pi はデフォルト（標準）でSSH機能は無効になっている. 
https://raspida.com/toudhssh
SSHの説明については以下の記事が参考になる.
https://www.kagoya.jp/howto/rentalserver/ssh/
SSHを有効にするには以下の手順で行う.
`sudo touch /boot/ssh`
`cd /boot`
`vim wpa_supplicant.conf`

```
country=JP
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="hoge"
    psk="fuga"
}
```
hogeには自身の使用するwi-fiの名前を, fugeにはwi-fiのパスワードを打つ.
https://qiita.com/murs313/items/81757bf8bc74b6b76cdf

## SSH接続する
`sudo raspi-config`をターミナルで入力
そのあと5番のInterfacing Optionsを選択してSSH接続を有効にする.
https://qiita.com/HeRo/items/c1c30d7267faeb304538
次にWindowsのTera Termを使用してSSH接続をする.
Tera Termを起動し、ホストに`raspberrypi.local`と入力する.
ここでユーザー名は`pi`, パスフレーズに`raspberry`を入力する. 
https://qiita.com/mascii/items/7d955395158d4231aef6
パスフレーズは通常raspberryらしいが筆者はこれでは上手くいかなかったのでユーザー名piに対するパスワードを変更した.
`sudo passwd pi`
https://qiita.com/BearcubThaw/items/b89b64ba2a88f089080c

そして再度接続をすると上手くいった.
Tera TermからRaspbianをシャットダウンするには以下のコマンドを打てば良い.
`sudo shutdown -h now`
# 参考
https://michisugara.jp/archives/2012/file_system.html
https://www.raspberrypi.org/documentation/installation/sdxc_formatting.md
https://pcmanabu.com/pi4-sdxc-installer/
