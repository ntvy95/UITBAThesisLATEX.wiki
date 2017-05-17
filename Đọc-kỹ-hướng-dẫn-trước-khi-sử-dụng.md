# Hướng dẫn chỉnh sửa

Xin hãy compile bằng **xelatex**. Khuyến khích sử dụng builder **latexmk**.

Cấu trúc của khóa luận được định hình ở tệp tin [thesis.tex](https://github.com/ntvy95/UITBAThesisLATEX/blob/master/thesis.tex), muốn mò code chỉnh sửa thì bắt đầu ở đó. Nếu ngôn ngữ chính của khóa luận là tiếng Việt thì cứ để y nguyên vậy. Trong trường hợp nếu ngôn ngữ chính của khóa luận là tiếng Anh thì thay bằng: `\selectlanguage{english}` và uncomment dòng `\begin{otherlanguage}{vietnamese}` và dòng `\end{otherlanguage}`.

Hầu hết các ví dụ thêm hình, bảng và từ viết tắt cũng như cross-reference đều nằm ở [Chapter1/Chapter1.tex](https://github.com/ntvy95/UITBAThesisLATEX/blob/master/Chapter1/Chapter1.tex). Đối với underline thì nên dùng `ul` của package [soul](https://tex.stackexchange.com/a/9552/133465).

Mở tệp tin [Preamble/Premable.tex](https://github.com/ntvy95/UITBAThesisLATEX/blob/master/Preamble/Premable.tex) để thay đổi các thông tin cơ bản của khóa luận. Các câu lệnh `\newarray` và `\readarray` là từ package [arrayjob](ftp://ftp.ccu.edu.tw/pub/tex/macros/generic/arrayjobx/arrayjob.pdf) mà ra, có gì cứ nhấp vào link đọc tài liệu hướng dẫn cách sử dụng (thật ra cũng khá đơn giản). Trong trường hợp cái bìa cần trông sai khác một chút so với mẫu thì mở tệp tin [Cover/Cover.tex](https://github.com/ntvy95/UITBAThesisLATEX/blob/master/Cover/Cover.tex) để thay đổi lại template một chút.

Bibtex của tài liệu tham khảo thì sửa trong tệp tin [Reference/Reference.bib](https://github.com/ntvy95/UITBAThesisLATEX/blob/master/Reference/Reference.bib).

# Useful tips

[Space between two Sub-figures](https://tex.stackexchange.com/a/42975/133465): Cứ xài `subfigure` package bình thường, không cần tới `subcaption` đâu. Để ý ba cái `\hfill` và `\hspace` là được.