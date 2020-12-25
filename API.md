## API基本情報

* URL : https://giipaspi04.azurewebsites.net

## 認証

* giipはメジャーのAPIサービスと同様にSekretKeyを利用して通信してます。
  * SecretKeyは次のリンクをご参考ください。
    * [クイックスタート](https://github.com/LowyShin/giipdoc-ja/wiki/Quickstart).
* 万が一SecretKeyの情報が漏れたと思ったらすぐサービス管理画面からSecretKeyを再発行すると同じSecretKeyを使っていたAPIはすぐ止まります。

## APIサンプル
* [サーバーリスト(英語)](https://github.com/LowyShin/giip/wiki/getServerList) 
* [サーバー詳細(英語)](https://github.com/LowyShin/giip/wiki/SysInfoUpdate) 

## CQE (Command Queue Engine)

CQEを利用するとサーバーにAPIを利用してコマンドを実行させることができます。
* サーバーの基本API周期が1分なので設定と実行タイミングによって実行開始まで最大2倍程時間が掛かります。


* [実行中のキューリスト(英語)](https://github.com/LowyShin/giip/wiki/Queue-List)
* [マシンにキューを登録(英語)](https://github.com/LowyShin/giip/wiki/Add-Queue-to-Machine)
* [キューの強制実行(英語)](https://github.com/LowyShin/giip/wiki/Enforce-Queue)

## KVS(Key Value Store)

KVSを利用して状態情報などの格納・管理ができます。
* Updateはないため特定Keyの最終Valueを読み取ることで最終情報の判断ができます。
* KVSにデータを入れた場合WebUIからはKVSのメニューから履歴確認ができます。

* [KVSに情報登録(英語)](https://github.com/LowyShin/giip/wiki/KVS-put-API)
* [flotjs用JSON出力(英語)](https://github.com/LowyShin/giip/wiki/KVS-flot-API)
* [KVS詳細をJSONに出力](https://github.com/LowyShin/giip/wiki/getKVStoJSON) 
* [最終KVS値取得](https://github.com/LowyShin/giip/wiki/getKVSFactorLast)
* [KVS履歴を期間範囲でリスト取得](https://github.com/LowyShin/giip/wiki/getKVSFactorRange)
* [指定Factorの全てのリストを取得](https://github.com/LowyShin/giip/wiki/getKVSFactorGroup)

## JSON to Graph

giipAPIを利用してmorrisGraphまたはjplot等のJSONデータの取得ができます。

![alt text][giip-SS-morrisGraph]

## JSON to Table

* HTMLにJSONテーブル用のAJAXコードを入れると動的テーブルが作成できます。

![alt text][giip-SS-JSONTable]


[giip-SS-morrisGraph]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-morrisGraph.png "giip morris graph"
[giip-SS-JSONTable]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-JSONTable.png "giip JSON table"
