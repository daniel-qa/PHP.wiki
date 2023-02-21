$this->load->model()是用來載入mode class並做成controller底下的物件屬性之一。
並不是這樣就用了model。

假設你像這樣實作了一個model

```
class User extends CI_Model {
    
    function getName(){
        return $this->input->post('name');
    }

}
```

你在controller要這樣使用

```
class Demo extends CI_Controller {

    function __construct(){
        parent::__construct();
    }
    
    function getName(){
        $this->load->model('user');
        echo $this->user->getName();
    }

}
```