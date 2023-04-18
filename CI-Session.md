
* PHP 的 [$_SESSION 全局变量](https://link.jianshu.com/?t=http://php.net/manual/en/reserved.variables.session.php)

https://codeigniter.org.cn/userguide3/libraries/sessions.html

### CI框架下 Session的简单应用（获取、添加、删除）

* Session 是如何工作的？
当页面载入后，Session 类就会检查用户的 cookie 中是否存在有效的 session 数据。 如果 session 数据不存在（或者与服务端不匹配，或者已经过期）， 那么就会创建一个新的 session 并保存起来。

如果 session 数据存在并且有效，那么就会更新 session 的信息。 根据你的配置，每一次更新都会生成一个新的 Session ID 。

有一点非常重要，你需要了解一下，Session 类一旦被初始化，它就会自动运行。 上面所说的那些，你完全不用做任何操作。正如接下来你将看到的那样， 你可以正常的使用 session 数据，至于读、写和更新 session 的操作都是自动完成的。
