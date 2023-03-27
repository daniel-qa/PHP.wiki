* [php js渲染顺序](https://github.com/daniel-qa/PHP/wiki/php-js%E6%B8%B2%E6%9F%93%E9%A1%BA%E5%BA%8F)

* [PHP基礎語法](https://github.com/daniel-qa/PHP/wiki/PHP%E5%9F%BA%E7%A4%8E%E8%AA%9E%E6%B3%95)

* [PHP進階語法](https://github.com/daniel-qa/PHP/wiki/PHP-%E9%80%B2%E9%9A%8E%E8%AA%9E%E6%B3%95)

* [CI (CodeIgniter) ](https://github.com/daniel-qa/PHP/wiki/CodeIgniter)

* [Laravel 設定 php fpm](https://github.com/daniel-qa/PHP/wiki/Laravel-%E8%A8%AD%E5%AE%9A-php-fpm)

* php 設定檔

 **先檢查有沒有載入( phpinfo)**
```
Configuration File (php.ini) Path	/usr/local/etc/php
Loaded Configuration File	(none)
```

* 參數
## [PHP FPM Max Children]()


# PHP网站打开太慢，如何解决

https://blog.51cto.com/u_14199566/2382732

— slow log追踪 —

1）编辑配置文件

假设php安装路径为/usr/local/php，配置文件路径/usr/local/php/etc/php-fpm.conf）

vim /usr/local/php/etc/php-fpm.conf #更改或增加两行内容
slowlog = /data/logs/php-slow.log
request_slowlog_timeout = 2
说明：slowlog定义日志路径和名字，request_slowlog_timeout定义超时时间，单位秒，即一个php脚本执行时间超过了该时间，则会记录日志。

2）重启php-fpm服务

具体重启命令，根据你自己的环境来决定。配置文件修改后，不重启或者不重载服务是不生效的。

3）测试

在测试站点里新建一个test.php文件，写入如下内容：
```
<?php
echo “1”;
sleep (5);
echo “2”;
```
然后在浏览器里或者使用curl命令去访问

curl  http://ip/test.php
4）结果分析

访问test.php时，我们能感觉到它短暂卡死，大概5秒后出现结果。此时到/data/logs/php-slow.log里查看，有如下内容：
```
[pool www] pid 6368
script_filename = /data/wwwroot/aminglinux.cc/test.php
[0x00007ff8c821f090] sleep() /data/wwwroot/aminglinux.cc/test.php：3
```

这个slow log，不仅可以记录哪一个文件慢，而且也可以记录具体哪一行的什么函数。

有了它，一旦网站访问卡顿，我们就非常方便地找到问题点了。
