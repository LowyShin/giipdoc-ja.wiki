# サーバー運用のコツ

## Linux

### Installer package

* OS別インストーラーパッケージ紹介
  * http://sig9.hatenablog.com/entry/2015/06/21/081407

### Cron

* Crontabの使い方
  * https://qiita.com/amachan/items/53553de87be26a98ab8f
* 全てのユーザーのCrontab内容を確認
  * `for user in $(cut -f1 -d: /etc/passwd); do echo $user; crontab -u $user -l; done`

### iptables

* iptablesの色々
  * https://oxynotes.com/?p=6361

## Windows

### IIS

* woff ファイルが404エラーになった場合の対応
  * http://cream-worker.blog.jp/archives/1055064409.html

* WScript
  * File control(save, open, utf8...) fso.filesystemobjects
    * http://wsh.style-mods.net/tips/wshtips_2-15.htm

### UiPath(RPA)

* UiPathはMicrosoft Windows Workflow Foundationのパクリ！
  * https://docs.microsoft.com/ja-jp/dotnet/framework/windows-workflow-foundation/state-machine-workflows
* State Machine整理
  * https://qiita.com/UmegayaRollcake/items/7056043afe9348994d11

## Other languages

* English
  * Automation Tips : https://github.com/LowyShin/giip/wiki/Automation-Tips
  * Ref. Links : https://github.com/LowyShin/giip/wiki/Ref-Links
