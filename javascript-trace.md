[js中不存在exit函数，程序的运行中断停止，可使用return](https://www.cnblogs.com/zjfazc/archive/2012/06/29/2570235.html)
```
return;
```

* console.log
```
console.log("Hello world!");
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