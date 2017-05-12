### Tại sao nên dùng Sublime Text?

Vì UI đẹp. Với mình thì editor gớm sẽ dẫn đến năng suất kém. Ngoài ra Sublime Text tuy rằng có yêu cầu purchase nhưng đây hoàn toàn là vấn đề đạo đức hơn là vấn đề về chức năng hay pháp lý ([chi tiết](https://forum.sublimetext.com/t/how-long-is-the-evaluation/273)). Nếu hầu bao của bạn đủ chi ra 60 USD thì nên bỏ tiền ra mua để support development của Sublime.

### Tui nên xài theme gì cho đẹp?

[Spacegray](https://github.com/kkga/spacegray)! Sau đó chỉnh font của editor thành [Open Sans](https://fonts.google.com/specimen/Open+Sans), size chừng 11, line padding chừng 1.6 là chuẩn cơm mẹ nấu. Xem hướng dẫn đổi font ở [đây](https://www.sublimetext.com/docs/3/font.html). Dưới đây là setting của mình:

`{`
	`"color_scheme": "Packages/Theme - Spacegray/base16-ocean.light.tmTheme",`
	`"font_face": "Open Sans",`
	`"font_size": 11,`
	`"line_padding_bottom": 1.6,`
	`"line_padding_top": 1.6`
`}`


### Cài đặt thế nào?

Cài đặt [Sublime Text](https://www.sublimetext.com/) và [LaTeXTools](https://github.com/SublimeText/LaTeXTools), **đọc kỹ** và làm theo hướng dẫn. Sau đó chỉnh lại cài đặt thành compiler **xelatex** theo hướng dẫn ở [đây](https://tex.stackexchange.com/a/284794/133465).

Trong trường hợp gặp lỗi `Empty bibliography` thì hãy xem trang [Biber Support](https://github.com/SublimeText/LaTeXTools/wiki/Biber-Support) để biết cách sửa lỗi.