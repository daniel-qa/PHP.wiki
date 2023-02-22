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
echo "isset: <br>";
var_dump(isset($a));    // bool(false)
var_dump(isset($b));    // bool(true)

// empty() 判斷變數是否為空值
var_dump(empty($a));    // bool(true)
var_dump(empty($b));    // bool(true)
```