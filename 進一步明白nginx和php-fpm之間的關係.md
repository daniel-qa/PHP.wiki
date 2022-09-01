https://www.itread01.com/hkhkcep.html

* 進一步明白nginx和php-fpm之間的關係

（1）nginx.conf：

```
error_loglogs/error.log;
user www-data www-data;
```
（2）php-fpm.conf：

```
access.log = /var/log/fpm.log
```
（3）pool.d/[www.conf](http://www.conf/) （PHP-FPM pool 配置檔案）:
```
user = www-data
group = www-data

listen = /run/php/php7.1-fpm.sock

listen.owner = www-data（錯誤產生時的配置：listen.owner = www）
listen.group = www-data（錯誤產生時的配置：listen.owner = www）
listen.mode = 0660
access.log = /var/log/fpm-www.access.log
```

再解釋下 pool 配置檔案，一般情況下，nginx 一個虛擬主機對應一個 php-fpm pool 檔案，這樣不同的 php-fpm 工作程序就隔離了，互不影響。