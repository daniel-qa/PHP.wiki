

* 可用檔案路徑直接初化物件( object )

> 此為在  Library 的目錄下，應為有引入，或是 CI 框架

將設定檔載入記憶體一種方法

* Config_service.php
```
		//初始化 config service
		$this->obj_config_service = new IesApi\Service\Config_service();
```

* Auth_integrator.php
```
	$obj_auth_integrator                = new \IesApi\Integrator\Auth_integrator();
```
