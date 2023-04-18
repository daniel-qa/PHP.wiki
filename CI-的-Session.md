* CI 的 [Session](https://codeigniter.org.cn/userguide3/libraries/sessions.html)

## [使用 Session 类](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id22)

### [初始化 Session 类](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id23)

Session 通常会在每个页面载入的时候全局运行，所以 Session 类必须首先被初始化。 您可以在 [控制器](https://codeigniter.org.cn/userguide3/general/controllers.html) 的构造函数中初始化它， 也可以在系统中 [自动加载](https://codeigniter.org.cn/userguide3/general/autoloader.html)。Session 类基本上都是在后台运行， 你不会注意到。所以当初始化 session 之后，系统会自动读取、创建和更新 session 数据 。


* 自动加载资源
CodeIgniter 的"自动加载"特性可以允许系统每次运行时自动初始化类库、辅助函数和模型。 如果你需要在整个应用程序中全局使用某些资源，为方便起见可以考虑自动加载它们。

支持自动加载的有下面这些：

```
libraries/ 目录下的核心类
helpers/ 目录下的辅助函数
config/ 目录下的用户自定义配置文件
system/language/ 目录下的语言文件
models/ 目录下的模型类
```
**要实现自动加载资源，你可以打开 application/config/autoload.php 文件，然后将你需要自动加载的项添加到 autoload 数组中**。你可以在该文件中的每种类型的 autoload 数组的注释中找到相应的提示。

注解

添加 autoload 数组时不用包含文件扩展名（.php）

**另外，如果你想让 CodeIgniter 使用 [Composer](https://getcomposer.org/) 的自动加载， 只需将 application/config/config.php 配置文件中的 $config['composer_autoload'] 设置为 TRUE 或者设置为你自定义的路径**。


### [什么是 Session 数据？](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id26)

Session 数据是个简单的数组，带有一个特定的 session ID （cookie）。

CodeIgniter 还提供了两种特殊类型的 session 数据：**flashdata 和 tempdata**，

注解

在之前的 CodeIgniter 版本中，常规的 session 数据被称之为 'userdata' ，当文档中出现这个词时请记住这一点。 大部分都是用于解释自定义 'userdata' 方法是如何工作的。

### [Flashdata](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id30)

CodeIgniter 支持 "flashdata" ，它指的是一种只对下一次请求有效的 session 数据， 之后将会自动被清除。

这用于一次性的信息时特别有用，例如错误或状态信息（诸如 "第二条记录删除成功" 这样的信息）。

要注意的是，flashdata 就是常规的 session 变量，只不过以特殊的方式保存在 '__ci_vars' 键下 （警告：请不要乱动这个值）。

### [Tempdata](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id31)

CodeIgniter 还支持 "tempdata" ，它指的是一种带有有效时间的 session 数据， 当它的有效时间已过期，或在有效时间内被删除，都会自动被清除。

和 flashdata 一样， tempdata 也是常规的 session 变量，只不过以特殊的方式保存在 '__ci_vars' 键下 （再次警告：请不要乱动这个值）。

将已有的值标记为 "tempdata" ，只需简单的将要标记的键值和过期时间（单位为秒）传给 mark_as_temp() 方法即可:

// 'item' will be erased after 300 seconds
$this->session->mark_as_temp('item', 300);
你也可以同时标记多个值为 tempdata ，有下面两种不同的方式， 这取决于你是否要将所有的值都设置成相同的过期时间:

```
// Both 'item' and 'item2' will expire after 300 seconds
$this->session->mark_as_temp(array('item', 'item2'), 300);

// 'item' will be erased after 300 seconds, while 'item2'
// will do so after only 240 seconds
$this->session->mark_as_temp(array(
    'item'  => 300,
    'item2' => 240
));
```
使用下面的方法来添加 tempdata:

```
$_SESSION['item'] = 'value';
$this->session->mark_as_temp('item', 300); // Expire in 5 minutes
```
或者，也可以使用 set_tempdata() 方法:

```
$this->session->set_tempdata('item', 'value', 300);
```
你还可以传一个数组给 set_tempdata() 方法:

```
$tempdata = array('newuser' => TRUE, 'message' => 'Thanks for joining!');

$this->session->set_tempdata($tempdata, NULL, $expire);
```

### [Session 参数](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id12)

在 CodeIgniter 中通常所有的东西都是拿来直接就可以用的，尽管如此，session 对于所有的程序来说， 都是一个非常敏感的部分，所以必须要小心的配置它。请花点时间研究下下面所有的选项以及每个选项的作用。

你可以在你的配置文件 **application/config/config.php 中找到下面的关于 session 的配置参数：**

注解

如果上面的某个参数没有配置，Session 类将会试图读取 php.ini 配置文件中的 session 相关的配置 （例如 'sess_expire_on_close'）。但是，请不要依赖于这个行为，因为这可能会导致不可预期的结果，而且 这也有可能在未来的版本中修改。请合理的配置每一个参数。

除了上面的这些参数之外，cookie 和 session 原生的驱动还会公用下面这些 由 [输入类](https://codeigniter.org.cn/userguide3/libraries/input.html) 和 [安全类](https://codeigniter.org.cn/userguide3/libraries/security.html) 提供的配置参数。

```
参数	        默认值	描述
cookie_domain	''	session 可用的域
cookie_path	/	session 可用的路径
cookie_secure	FALSE	是否只在加密连接（HTTPS）时创建 session cookie
```

### [Session 驱动](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id13)

Session 类自带了 4 种不同的驱动（或叫做**存储引擎**）可供使用：

```
files
database
redis
memcached
```
默认情况下，初始化 session 时将使用 [文件驱动](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id14) ，因为这是最安全的选择，可以在所有地方按预期工作 （几乎所有的环境下都有文件系统）。

但是，你也可以**通过 application/config/config.php 配置文件中的 $config['sess_driver'] 参数来使用任何其他的驱动**。特别提醒的是，每一种驱动都有它自己的注意事项，所以在你选择之前， 确定你熟悉它们。

另外，如果默认提供的这些不能满足你的需求，你也可以创建和使用 [自定义驱动](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id19) 。