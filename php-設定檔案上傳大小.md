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

>這三個設定值可以依照自己的需求來調整，大原則就是「記憶體用量上限」一定要比「POST 大小上限」更大，而「POST 大小上限」則要比「上傳檔案大小上限」更大，也就是這樣：

> 記憶體用量上限 > POST 大小上限 > 上傳檔案大小上限

* 時間設定
```
; PHP 指令稿執行時間上限（秒）
max_execution_time = 600

; PHP 指令稿解析輸入資料時間上限（秒）
max_input_time = 600
```

預設
```
memory_limit = 256M
post_max_size = 8M
upload_max_filesize = 2M
```
