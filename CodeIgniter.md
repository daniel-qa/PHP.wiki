
### [Session](https://github.com/daniel-qa/PHP/wiki/CI-Session)


### [連接資料庫](https://github.com/daniel-qa/PHP/wiki/%E9%80%A3%E6%8E%A5%E8%B3%87%E6%96%99%E5%BA%AB)


[CodeIgniter 使用手冊](https://codeigniter.tw/userguide3/index.html#id4)

* 擴充/修改的共用元件檔案位置
```
/app/cms/system/application/core/
/app/cms/system/application/core/MY_Controller.php
```
* [Codeigniter 專案資料夾結構](https://github.com/daniel-qa/PHP/wiki/Codeigniter-%E5%B0%88%E6%A1%88%E8%B3%87%E6%96%99%E5%A4%BE%E7%B5%90%E6%A7%8B)

* [$this->load->model() 用法](https://github.com/daniel-qa/PHP/wiki/$this--load--model()-%E7%94%A8%E6%B3%95)
* [$this->layout->view('view_name', $data)](https://github.com/daniel-qa/PHP/wiki/$this--layout--view('view_name',-$data))


* EX

>  [CodeIgniter第二個手作：新聞列表 (2)：從資料庫取出資料](https://github.com/daniel-qa/PHP/wiki/CodeIgniter%E7%AC%AC%E4%BA%8C%E5%80%8B%E6%89%8B%E4%BD%9C%EF%BC%9A%E6%96%B0%E8%81%9E%E5%88%97%E8%A1%A8-(2)%EF%BC%9A%E5%BE%9E%E8%B3%87%E6%96%99%E5%BA%AB%E5%8F%96%E5%87%BA%E8%B3%87%E6%96%99)
 

*  api 程叫流程
```
會先進到 /controllers
```
* 呼叫 modules 函式範例

```
$arr_allclass = $this->schoolfunc_model->GetAllClass($account['MemberID'], $EduFrame, $data['User_IDLevel'], $AcademicYear, $SOrder) ;

```
* 程式位置
```
/app/cms/system/application/modules/

ies/models/schoolfunc_model.php

GetAllClass()

```




***

### CodeIgniter

![](https://i.imgur.com/cIVzW7H.png)

![](https://i.imgur.com/4pULwev.png)

* Module 與 Model
```
Module : 翻譯成中文就是模組，通常是自成一體的功能，可以單獨開啟或關閉。
         聊天室就可以成為一個模組。登入或是導航也都可以自成一個模組，單看你怎樣去設計。

Model :  是模型，最常見到用在 MVC 模式。模型就是你程式的主要邏輯與功能，
```