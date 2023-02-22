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

* 语法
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
?>```