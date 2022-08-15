https://blog.gtwang.org/linux/nginx-php-fpm-configuration-optimization/

# PHP-FPM 行程數量設定
```
PHP-FPM 中有一個 process manager 功能，它負責管理 PHP-FPM 的工作行程，
可以在網路流量較大時，增加 PHP-FPM 行程數量，
而沒有流量時則減低 PHP-FPM 的行程數量，
在安裝好 PHP-FPM 之後，
建議仔細調整一下 process manager 相關的設定，
這樣可以讓伺服器的效能更好一點，而且也可以避免開太多 PHP-FPM 行程，把系統記憶體耗盡。

PHP-FPM 的 process manager 設定可在 pool 設定檔中調整，
在 CentOS Linux 中，PHP 5 的 PHP-FPM 設定檔案放在 /etc/php5/fpm/pool.d/www.conf，
而 PHP 7 的 PHP-FPM 設定檔則是放在 /etc/opt/rh/rh-php71/php-fpm.d/www.conf。
設定檔的實際位置也會跟安裝的方式有關，如果您系統上的 PHP-FPM 的設定檔位置不同，就自己尋找一下類似的路徑。

在調整 PHP-FPM 的行程管理規則時，
建議可以[開啟 PHP-FPM 服務的狀態監控網頁](https://blog.gtwang.org/linux/nginx-enable-php-fpm-status-page-tutorial/)，
方便觀察調整後的效果。
```

* 設定檔路徑
```
/etc/php/7.1/fpm/pool.d/www.conf
```