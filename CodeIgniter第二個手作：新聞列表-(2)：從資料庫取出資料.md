https://ithelp.ithome.com.tw/articles/10186538


* 「MVC」檔案位置
```
老生常談之「MVC」檔案位置
檔案必須放在對的位置才會符合CI的要求，才能順利執行哦，千萬別忘了這一點！

Model ：application/models
Controller：application/controllers
View ：application/views
```

* 建立資料模組

在Model的資料夾下建立一個 **news_model.php**，並加上下列程式碼，前一篇有介紹到「資料庫載入」，我們在類別一宣告時便載入資料庫。
```
<?php
class News_model extends CI_Model 
{
	public function __construct()
	{
		$this->load->database();
	}
}
```

* 建立一個函數來取得資料庫的內容：
```
public function get_news($slug = FALSE)
{
	if ($slug === FALSE)
	{
		$query = $this->db->get('news');
		return $query->result_array();
	}
	
	$query = $this->db->get_where('news', array('slug' => $slug));
	return $query->row_array();
}
```