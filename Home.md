# Welcome to the Jetson-First-Setup-onewire wiki!

## 目的
Jetson NANOの初期セットアップ時にディスプレイとキーボード・マウスを用意しなくても通常の利用ができるまでの手順を明確にする。要はUSBMicroケーブル1本でセットアップする手順。

## 作業手順
### PC側の準備（Teratermのインストール）

[窓の社のサイトから](https://forest.watch.impress.co.jp/library/software/utf8teraterm/)

### Jetson NANOの開梱
### PCとUSBMicroケーブルで接続
comポートの設定は以下の通り

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/31.png)

### Jetson NANOとUSBシリアルで接続
1. ライセンスの承諾

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/1.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/2.png)

2. 言語、国、ロケール、システム時間、ホスト名、ユーザ名、パスワードの設定

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/3.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/4.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/5.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/6.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/7.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/8.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/9.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/10.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/11.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/12.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/13.png)

3. ディスクサイズ拡張

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/14.png)

4. ネットワーク設定（いったん作業を終了させて別途設定する）

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/21.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/22.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/23.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/24.png)

5. パフォーマンスのモード設定

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/25.png)

6. 初期セットアップ終了し再起動後にログインできるか確認

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/26.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/27.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/28.png)

7. Wifiの設定

注意：動作するUSBドングルの中でもリンクアップしたりしなかったり動作不安定のものがあります。
ここではDeveloper KITの拡張ボードのm.2スロットにインテル製のm.2 wifiカードを挿して動作確認しています。
そのため単純にインターフェースのupとWifiへの接続のみ設定します。

`iw dev wlan0 link` wifi接続の確認

`ip link show wlan0` インターフェースのUP/DOWNの確認

`sudo ip link set wlan0 up` インターフェースのUP

`sudo nmcli device wifi connect 'SSID' password 'PASSWORD'` WIFI設定

![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/30.png)
![](https://github.com/txracing/Jetson-First-Setup-onewire/blob/main/img/29.png)











