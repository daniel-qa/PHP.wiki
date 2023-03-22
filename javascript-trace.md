* Alret
 
先確認程式是否有執行該處
```
alert("Hello World");
```

> console 的設定，可以選擇"保留歷史log" ,**「Preserve log」**

* console.log
```
console.log("Hello world!");

console.log("===> common_init()");

```

[js中不存在exit函数，程序的运行中断停止，可使用return](https://www.cnblogs.com/zjfazc/archive/2012/06/29/2570235.html)
```
return;
```
* 簡易 Debug 範例

```
<!DOCTYPE html>
<html>
<body>

<h2>My First Web Page</h2>

<p>Activate debugging in your browser (Chrome, IE, Firefox) with F12, and select "Console" in the debugger menu.</p>

<script>
a = 5;
b = 6;
c = a + b;
console.log(c);
</script>

</body>
</html> 
```



HTML DOM console.trace() 方法
```
console.trace();
```

```
function myFunction() {
  myOtherFunction();
}
 
function myOtherFunction() {
  console.trace();
}
```
按 F12，查看 console

在下列可練習

https://www.runoob.com/try/try.php?filename=tryjsref_console_trace

https://www.w3schools.com/js/js_debugging.asp


* wait 
```
  wait(2) // 同步等待 2 秒
```
https://wehelp.tw/topic/5187528625750016