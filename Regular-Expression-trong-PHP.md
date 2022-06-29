Regular Expression được dùng để xử lý chuỗi thông qua biểu thức riêng của nó. Để các biểu thức này có thể hoạt động được bạn cần tuân thủ nhiêm ngặt theo các quy tắc viêt biểu thức của Regular. Nếu bạn thấy từ khóa Regular Expression có vẻ lạ lẫm thì hãy nhớ đến khái niệm Regex. Regex là viết tắt của Regular Expression, cái mà chúng ta hay nói với nhau hàng ngày trong các dự án.

***

# Khai báo chuỗi
Một chuổi **Regex** được bắt đầu bằng ký tự `"/"` và kết thúc cũng bới ký tự `"/"`. Xét một ví dụ đơn giản như sau:
```php
$pattern = '/abc/';
$subject = 'abc';
if (preg_match($pattern, $subject)) {
	echo 'Chuỗi $subject có chứa chuỗi $pattern';
}
```
Trong ví dụ trên, `$pattern = '/abc/'` có ý nghĩa là tìm trong chuỗi $subject có chứa chuỗi `'abc'` hay không. Vì chúng ta truyền vào `$subject` là `'abc'` cho nên kết quả thu được sẽ là thông báo có chứa chuỗi.

***

> - https://viblo.asia/p/regular-expression-trong-php-DKBvdwbPkdX
