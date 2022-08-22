https://ithelp.ithome.com.tw/articles/10255598
...

* 4.修改PHP設定檔

修改 php設定檔
/etc/php7/fpm/php-fpm.d/www.conf
有些是放在 /etc/php-fpm.d/www.conf

如果你是用nginx就改成nginx 是apache就改apache
```
user = nginx
group = nginx
listen = /var/run/php7.3-fpm.sock
listen.owner = nginx
listen.group = nginx
listen.mode = 0660
```
* 5.調整nginx conf設定
```
location ~ \.php$ {
    try_files $uri =404;
    fastcgi_pass unix:/var/run/php7.3-fpm.sock;
```

fastcgi_pass 調整為 /var/run/php7.3-fpm.sock

* 6.安裝 composer
```
sudo yum install php-cli php-zip wget unzip
```

找一位置放置 composer-setup
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

並在此位置下 執行
```
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
* 7.使用composer建立專案
```
composer create-project laravel/laravel app-name --ignore-platform-reqs
```
並對資料夾app-name設定權限 chmod -R 775 app-name

**app-name為您要創建的專案資料夾名稱**
```
php artisan --version //確認安裝版本
Laravel Framework 8.28.1
```