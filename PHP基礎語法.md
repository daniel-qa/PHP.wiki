### if

```
<?php
if (expr)
  statement
?>
```

```
<?php
if ($a > $b)
  echo "a is bigger than b";
?>
```

<?php
$t=date("H");

if ($t<"20") {
  echo "Have a good day!";
} else {
  echo "Have a good night!";
}
?>

```
if( $a/$b =='2' ) {
　echo ' 結果等於 2 ';
}
```

* PHP - if...elseif....else 

```
<?php
$t=date("H");

if ($t<"10") {
  echo "Have a good morning!";
} elseif ($t<"20") {
  echo "Have a good day!";
} else {
  echo "Have a good night!";
}
?>

```

### 判斷空值
```
// isset() 判斷變數是否存在
var_dump(isset($a));    // bool(false)
var_dump(isset($b));    // bool(true)

// empty() 判斷變數是否為空值
var_dump(empty($a));    // bool(true)
var_dump(empty($b));    // bool(true)
```

### PHP 變數 Variables
PHP 變數（Variables）設定非常簡單，不用宣告就能直接設定一個變數並賦予變數值，而且 PHP 變數有許多種不同的型態，例如常見的[字串](https://www.wibibi.com/info.php?tid=292)變數 String、整數變數 Integer、浮點數 Float、布林值 Boolean、[陣列](https://www.wibibi.com/info.php?tid=80) Array、物件 Object ... 等，提供 [PHP](https://www.wibibi.com/c.php?cid=5) 程式各種不同的應用，這些變數型態在本篇都會有詳細的介紹，[PHP](https://www.wibibi.com/c.php?cid=5) 學習到後面幾乎不可能不使用變數，PHP 的絕大多數函數也都接受直接帶入 PHP 變數的寫法，所以對於初學者來說，把 PHP 變數的基礎打好是非常重要的，這裡先看個簡單的 PHP 變數例子。

PHP 變數 Variables 簡單舉例
```
<?php
　$V=1;
　$V1="Wibibi";
　$x='welcome';
?>
```

###  count 統計二維陣列元素的數量
* count($Arr)
```
<?php
$Arr=array( 'a' , 'b' , 'c' );
echo count($Arr);
?>
```
輸出結果：3

* count($Arr, COUNT_RECURSIVE);
```
<?php
$Arr= array('A'  => array('1', '2', '3'),
　'B'  => array('4', '5','6'));
echo count($Arr, COUNT_RECURSIVE);
?>
```
輸出結果：8

PHP count 去統計 $Arr 總共有多少個陣列元素，
參數填入 COUNT_RECURSIVE，或者是填入 1 
可以計算下面的的元素，
只有寫 count($Arr) 的話，僅會統計第一層。

* 印 int 值
```
var_dump($x);
var_dump(is_int($x));
```