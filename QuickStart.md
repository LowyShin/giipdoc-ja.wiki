最初からサーバーを管理するまでを簡単に書いたマニュアルです。

CentOSを基準に作成したので他のOSの場合は各自調整を行って下さい。

* 新しいアカウントを作成します。(ログイン画面の下のG文字をクリックしてGoogleログイン可能)
 
![quickstart-01login](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-01login.png)

* ログインができたらDashboardが表示されます。「環境設定　＞　カスタマー」をクリックするかDashboard下の「Customers」をクリックします。

![quickstart-02customer](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-02customer.png) 

* Add Customerボタンをクリックしてカスタマーを作成します。
  * 多数の顧客またはサービスを区別して管理する目的で作成された機能なので権限付与を考慮して区別して下さい。
  * カスタマーコード：giipサービスのデータとしてよく使われている情報で英文字と数字を利用して簡単に入力して下さい。
  * 説明は表示されないですが、カスタマー管理に使います。

![quickstart-03addcustomer](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-03addcustomer.png)

* 作成されたら上段の「CUSTOMERS」のところをクリックすると作成されたカスタマーが表示されます。作成したカスタマーをクリックします。

![quickstart-04customerselect](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-04customerselect.png)

* 左メニューから「環境設定　＞　サービス」をクリックしてサービス画面に移動します。
  * 「Add Service」をクリックしてサービスを追加します。
  * カスタマーと同様にService Codeが大事で短く分かりやすく入力します。
  * Service Codeだけではわからない場合のためService Nameも表示されるところがあるので参考して入力します。
  * Service Descriptionには詳細を入力します。

![quickstart-05Service](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-05Service.png)

* 作成されたサービスの右側に[Create Key]ボタンをクリックするとSecret Keyが生成されます。Secret Keyはサーバーとgiipが通信するときサーバー側から入力するパスワードと同じでAWSにも使われているSecret Keyと同じです。Secret Keyが生成されなかった場合giipAgentは機能しません。
 
![quickstart-06createkey](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-06createkey.png)

* 左メニューから「インフラ　＞　論理サーバー」をクリックします。

![quickstart-07logicalserver](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-07logicalserver.png)

* 「論理サーバー登録」ボタンをクリックしてサーバーを追加します。

![quickstart-08addlogicalserverbutton](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-08addlogicalserverbutton.png)

* Usageにはサーバの表記名などのすぐ分かるコードの感じで入力します。もしhostnameと一緒に入れたらgiipAgentスクリプトダウンロード用のスクリプトが使えます。
* Service Groupをクリックして登録したサービスを選択します。

https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/cron/giipAgentAdd.sh

![quickstart-09addlogicalserver](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-09addlogicalserver.png)

* [Submit]ボタンを押してセーブします。

![quickstart-10addlogicalserverbutton](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-10addlogicalserverbutton.png)

* 作成された論理サーバーをクリックします。

![quickstart-11logicalserver](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-11logicalserver.png)

* SSHツールを利用して実際のサーバーに接続します。(giipAgentを登録する権限によって使えないスクリプトがあります。)

  1. https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/cron/giipAgentAdd.sh スクリプトの内容をコピーしてgiipAgentDownload.shファイルを作成します。このスクリプトはサーバー側のhostnameとgiipウェブの論理サーバーに登録したusageを一緒にするように作られています。viでファイルを開いて上記のサービス登録時生成したSecret Keyを<Secret Key>のところに入力します。
  ＊　Linux Versionによってはdos2unixツールを利用して変換する必要がありますので yum install -y dos2unix にてインストールします。
  * dos2unix giipAgent.sh　でファイル中身をUnixコードーに変換します。

  3. 権限を与えます。

　　　　　　chmod 755 giipAgent.sh 
     
  4. ~/giipAgent.log ファイルが生成されたら正常に登録されたと思います。
     
* 左メニューから「自動化　＞　スクリプト」をクリックします。

![quickstart-13AddScript](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-13AddScript.png)

* 「スクリプト登録」ボタンをクリックしてスクリプトを登録します。
　　今回はサンプルにあるサーバーの状態情報を取得してgiipのWeb画面に反映するスクリプトを登録してみます。

  https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/getSystemInfoLinux_v02.sh

![quickstart-14AddScriptbutton](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-14AddScriptbutton.png)

*　スクリプト名：Linux System Information Update
　　スクリプトタイプ：sh
　　スクリプト説明：update system information
　　スクリプトソース：上記のリンクのスクリプトソースをペースト
* 記入が終わったら「セーブ」ボタンをクリックしてセーブします。

![quickstart-15Scriptsave](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-15Scriptsave.png)

* スクリプトリストから作成したスクリプトをクリックして詳細に入ります。

![quickstart-16AddQueue](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-16AddQueue.png)

* 基本情報を下段にサーバーリストとスケジュール設定があります。
  * サーバーを選択
  * 周期：分単位で入力。今回は５のまましておきます。(数字のみ)
  * リピート：Yesの場合周期毎に実行
  * スタート時点：そのまま。もし実行したい時間があったら変更を行います。
  * 実行状態：YESの場合設定した時点から実行、Noを選択するとサーバーに紐づけただけで実行はしない(条件によって強制実行するときとか手動実行する場合にはNoを選択)
  * カスタムコード：ソースの中に{{CustomVariables}}のところに書き換えられる部分を入力します。同じソースをサーバーの一部の情報によって変わったりする場合利用できます。

![quickstart-17QueueApply](https://github.com/LowyShin/giip-ko/blob/gh-pages/images/giip-ko-2018-quickstart-17QueueApply.png)

この設定でセーブすると自動実行されサーバーの詳細情報が自動取得されてアップデートします。このスクリプトを実行しないとサーバーの詳細が分からないままです。NIC情報のアップデートスクリプトもあるので自由に変えて登録してお使いください。

他にも公開されたスクリプトは下記のURLからダウンロードできます。

https://github.com/LowyShin/giip/tree/gh-pages/giipscripts

一般的なスクリプトがほぼ全て利用可能なのでgiipを利用して多数のサーバーの自動管理をしてみてください。
EnforceQueueAPIなどを利用することで条件に合わせて他のサーバーのスクリプトの起動も可能ですので想像通りの自動運用ができます！

https://github.com/LowyShin/giip/wiki/Enforce-Queue
