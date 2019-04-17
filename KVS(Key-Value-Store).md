JSONの基本になるデータ記録方式の一つで、
現在MemcachedとRedisなど幅広く使われています。

giipではKVSの形式で否定形データの記録ができます。

** Sample

https://github.com/LowyShin/giip/wiki/KVS

### Intro

You can put any information into giip KVS through RESTful API.

* [KVS put API Spec](KVS put API)


### Examples
* Shell Script
 * [Put Process stat to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk.sh)
 * [Put Disk usage to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutDiskUsageLinux.sh)
 * [Put Connection count from netstat to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutNetstatConnCnt.sh)
 * [Put lsyncd status from ps -ef command to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk_lsyncd.sh)
 * [Put nginx status from ps -ef command to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk_nginx.sh)
 * [Put old lsync log files list to giip KVS and delete it](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutExecDelFiles)

