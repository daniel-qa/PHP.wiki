* CI 的 [Session](https://codeigniter.org.cn/userguide3/libraries/sessions.html)

## [使用 Session 类](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id22)

### [初始化 Session 类](https://codeigniter.org.cn/userguide3/libraries/sessions.html#id23)

Session 通常会在每个页面载入的时候全局运行，所以 Session 类必须首先被初始化。 您可以在 [控制器](https://codeigniter.org.cn/userguide3/general/controllers.html) 的构造函数中初始化它， 也可以在系统中 [自动加载](https://codeigniter.org.cn/userguide3/general/autoloader.html)。Session 类基本上都是在后台运行， 你不会注意到。所以当初始化 session 之后，系统会自动读取、创建和更新 session 数据 。