# サーバー情報取得自動化

![サーバー情報取得自動化](https://github.com/LowyShin/giipdoc-ja/blob/master/image/ref/giip-BP2106-jp-ServerDataGather.jpg)

## 概要

クラウドネットワークと一般データセンター等全く異なるネットワークセキュリティ上のSNMPから取得できない情報を外部運用環境から取得し管理用Excelと管理システムに記入

## 機能

* Shell、UiPathを活用して自動化
* モニタリングシステム(MRTG, Zabbixなど)で取得できない情報取得
* MRTG, Zabbixからデータ取得
* 設定ファイルの設定情報など非定型データの取得
* 設定情報変更履歴など記録
* 設定変更自動化
* 一括設定変更
* AWS等のPublic CloudとIDCの物理サーバー及びVMWare等のHypervisor及びVM OS情報取得
* 取得情報を総合して異常判断
* LINEメッセンジャー等の一般メッセンジャーでメッセージ送信
