https://blog.gtwang.org/web-development/php-ini-large-file-upload-configuration/

* 相關參數
php.ini
```
memory_limit = 1000M
post_max_size = 500M
upload_max_filesize = 500M

max_execution_time = 600
max_input_time = 600
```

預設
```
memory_limit = 256M
post_max_size = 8M
upload_max_filesize = 2M
```
