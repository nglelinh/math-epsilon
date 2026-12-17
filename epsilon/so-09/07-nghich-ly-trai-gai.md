---
layout: epsilon_article
issue_slug: "so-09"
slug: "07-nghich-ly-trai-gai"
section: "Toán giải trí"
title: "Nghịch lý trai gái"
author: "Đặng Nguyễn Đức Tiến"
pages: "45–48"
year: 2016
lang: vi
permalink: /epsilon/so-09/nghich-ly-trai-gai/
---

*Đặng Nguyễn Đức Tiến (Đại học Trento, Italia)*

## Lời giới thiệu

Tiếp nối các chuyên mục Toán học Giải trí ở những số Epsilon trước, số này chúng tôi giới thiệu với độc giả một nghịch lý nổi tiếng trong xác suất: Nghịch lý trai gái.

Bài toán này, lại một lần nữa như rất nhiều bài toán đố khác trong chuyên mục Toán học Giải trí, xuất phát từ cây đại thụ Martin Gardner[^1] với tên gọi là bài toán hai người con (Two Children Problem) đăng ở tờ *Scientific American* vào năm 1954:

“Một người có hai con, biết rằng có ít nhất một con trai, hỏi khả năng cả hai đều là con trai là bao nhiêu?”

## 1. Nghịch lý trai gái và bài toán ngày thứ ba

Chúng ta hãy bắt đầu với việc phân tích thử lời giải cho bài toán về hai người con của Martin. Để đơn giản, hãy cùng thống nhất với giả thiết là giới tính của mỗi người con là độc lập (nghĩa là giới tính người em không phụ thuộc vào giới tính của anh hoặc chị người đó) và khả năng mỗi người con là nam hay nữ là bằng nhau.

Trực quan và dễ thấy, vì ít nhất một người là trai, nên người còn lại sẽ hoặc trai hoặc gái với khả năng bằng nhau (theo giả thiết). Khả năng cả $$2$$ đều là con trai do vậy là $$1/2$$.

Vậy đâu có gì là mâu thuẫn hay nghịch lý! Nhưng dừng lại một chút, chúng ta hãy thử phân tích các khả năng có thể có của $$2$$ người con khi chưa biết giới tính của họ. Có thể có $$4$$ trường hợp ở đây theo thứ tự người con thứ $$1$$ và người con thứ $$2$$ là: nam - nam, nam - nữ, nữ - nam và nữ - nữ, khả năng xảy ra như nhau. Và vì ta biết ít nhất một trong $$2$$ người là nam, nên trường hợp cuối nữ - nữ bị loại ra, chỉ còn có $$3$$ trường hợp đầu và trong số này chỉ có trường hợp nam - nam là ứng với yêu cầu của câu hỏi. Vì vậy, khả năng cả $$2$$ đều là con trai là $$1/3$$. Nghịch lý vì lý luận ở trên chỉ ra khả năng là $$1/2$$!

Nghịch lý này thu hút được rất nhiều người, đặc biệt là có thời điểm người ta đã chia ra làm hai “trường phái” đối lập hẳn nhau là trường phái “nhị phân” và trường phái “tam phân”, ứng với $$2$$ lý luận như đã giải thích ở trên. Và sau hơn 60 năm từ khi ra đời cho đến nay, sự mâu thuẫn giữa hai trường phái, hay có thể nhìn nhận như mâu thuẫn giữa trực quan và lý luận đối với bài toán này vẫn còn xảy ra với rất nhiều người và câu trả lời đâu là đáp án đúng thật sự không phải là đơn giản, vì thoạt nhìn, ai cũng ... có lý.

Trước khi đi vào phân tích đâu là trường phái “chiến thắng” ở nghịch lý trai gái, chúng tôi giới thiệu tiếp với độc giả một phiên bản lạ của bài toán này, đề xuất bởi Gary Foshee vào năm 2010. Bài toán như sau:

“Một gia đình có hai con, nếu như biết rằng ít nhất có một đứa là con trai và sinh vào ngày thứ ba thì khả năng để cả hai đều là con trai là bao nhiêu?”

Hẳn nhiều bạn đọc sẽ hỏi: “Thêm vào ngày thứ ba thì liên quan gì?” Và câu trả lời hẳn sẽ làm ngạc nhiên cho bạn vì xác suất để cả hai đều là con trai không phải $$1/2$$ hay $$1/3$$ mà là $$13/27$$.

## 2. Đi tìm lời giải

Trước tiên, chúng tôi hệ thống lại hai bài toán như sau:

Một gia đình có hai người con, hỏi khả năng cả $$2$$ đều là con trai là bao nhiêu, biết rằng:

1. Xác suất của nam và nữ là bằng nhau và bằng $$1/2$$.
2. Giới tính của hai người không phụ thuộc vào nhau.
3. Cho biết trước một điều kiện $$K$$.

Và tổng hợp lại các trường hợp khác nhau vào bảng sau:

| Trường hợp | Điều kiện $$K$$ |
|---|---|
| TH1 | Không có điều kiện |
| TH2 | Người con đầu là con trai |
| TH3 | Ít nhất một trong hai là con trai |
| TH4 | Ít nhất một trong hai là con trai và sinh vào ngày thứ ba |

Bây giờ, chúng ta hãy cùng xét trường hợp đơn giản trước TH1, không gian mẫu ở đây là $$\Omega = \{TT, TG, GT, GG\}$$ với $$T$$ là trai và $$G$$ là gái. Và do vậy, dễ thấy xác suất $$TT$$ là $$1/4$$. Với TH2, $$\Omega = \{TT, TG\}$$ ứng với người đầu là con trai, và do vậy, xác suất $$TT$$ xảy ra là $$1/2$$. Với TH3, $$\Omega = \{TT, TG, GT\}$$, nên $$TT$$ xảy ra với xác suất $$1/3$$, chính là bài toán ở đầu đề của chúng ta. Với TH4, lời giải khó hơn vì thông tin ngày thứ 3 dường như không liên quan.

Trước tiên, giả sử mỗi người con đều thuộc vào một trong hai nhóm nào đó, mà tần suất của nhóm $$P$$ là $$p$$ và tần suất của nhóm $$Q$$ là $$q$$, với $$p + q = n$$ với $$n$$ là tổng khả năng có thể có. Ví dụ ở TH4, hai nhóm đó là $$P =$$ “sinh vào ngày thứ ba” và $$Q =$$ “không sinh vào ngày thứ ba” có $$p = 1$$ và $$q = 6$$. Như vậy, không gian mẫu $$\Omega$$ có $$16$$ trường hợp ứng với tần suất xảy ra như sau:

| Hàng/Cột | C1 | C2 | C3 | C4 |
|---|---|---|---|---|
| **H1** | $$T_P T_P \ [p^2]$$ | $$T_P T_Q \ [pq]$$ | $$T_P G_P \ [p^2]$$ | $$T_P G_Q \ [pq]$$ |
| **H2** | $$T_Q T_P \ [pq]$$ | $$T_Q T_Q \ [q^2]$$ | $$T_Q G_P \ [pq]$$ | $$T_Q G_Q \ [q^2]$$ |
| **H3** | $$G_P T_P \ [p^2]$$ | $$G_P T_Q \ [pq]$$ | $$G_P G_P \ [p^2]$$ | $$G_P G_Q \ [pq]$$ |
| **H4** | $$G_Q T_P \ [pq]$$ | $$G_Q T_Q \ [q^2]$$ | $$G_Q G_P \ [pq]$$ | $$G_Q G_Q \ [q^2]$$ |

Qua bảng trên, ta thấy tổng tất cả các khả năng xảy ra là $$n^2$$ (hoặc tỷ lệ theo $$p, q$$ với $$p+q=n$$) và ứng với mỗi “khối” $$2 \times 2$$, số khả năng xảy ra là $$n^2$$. Với bài toán của Martin (TH3), ta thấy đáp án chính là tổng số khả năng của khối $$2 \times 2$$ ở trên trái (là khối toàn $$T$$) chia cho toàn bộ khả năng của bảng, sau khi đã loại bỏ khối $$2 \times 2$$ ở góc dưới phải (tức là khối toàn $$G$$) nên xác suất xảy ra là $$\frac{n^2}{3n^2} = \frac{1}{3}$$.

Quay lại bài toán ngày thứ ba, với ràng buộc khả năng $$P =$$ “sinh vào ngày thứ ba” phải xảy ra, không gian mẫu $$\Omega$$ của bài toán sẽ là toàn bộ các ô ở hàng H1 và cột C1 của bảng, nghĩa là toàn bộ các ô có chứa $$T_P$$. Và yêu cầu của bài toán chính là các ô (H1, C1), (H1, C2) và (H2, C1). Xác suất (chúng tôi tạm ký hiệu là $$\rho$$), do vậy sẽ là:

$$\rho = \frac{p^2 + pq + pq}{p^2 + pq + p^2 + pq + pq + p^2 + pq} = \frac{p^2 + 2pq}{3p^2 + 4pq} = \frac{p + 2q}{3p + 4q} = \frac{2n - p}{4n - p} = \frac{2 - \frac{p}{n}}{4 - \frac{p}{n}}$$

Khi $$p/n$$ tiến dần tới $$0$$, $$\rho$$ sẽ bằng $$1/2$$ và khi $$p/n$$ tiến dần đến $$1$$, $$\rho$$ sẽ bằng $$1/3$$. Với bài toán ngày thứ ba (TH4), $$p = 1$$ và $$n = 7$$, ta có xác suất bằng $$\rho = \frac{2 - 1/7}{4 - 1/7} = 13/27$$. Và như vậy, yếu tố “ngày thứ ba”, thật sự có ảnh hưởng đến kết quả cuối cùng!

Chúng ta hãy thử cùng xét điều kiện sau: “có ít nhất một người là con trai và sinh vào ngày 13 tháng 6 và rơi vào thứ ba, xác suất để cả hai đều là con trai là bao nhiêu?” Bỏ qua năm nhuận, chúng ta có $$\rho = \frac{2 - 1/(7 \times 365)}{4 - 1/(7 \times 365)} \approx 0{,}49995$$.

## 3. Cuối cùng thì đây có phải là nghịch lý?

Như vậy, chúng ta đã cùng nhau giải quyết và có kết quả của câu hỏi: “Một gia đình có hai người con, biết rằng có ít nhất một người là con trai, hỏi khả năng cả $$2$$ người đều là con trai là bao nhiêu” với đáp số là $$1/3$$. Tuy nhiên, khi bài toán vừa ra đời, vẫn có nhiều tranh cãi, và chúng ta hãy thử cùng nhau khảo sát các phiên bản khác nhau của bài toán với cùng câu hỏi “xác suất để cả hai đều là con trai là bao nhiêu”:

“Trong tất cả các gia đình có hai con, mà trong đó ít nhất một người là con trai, một gia đình được chọn ngẫu nhiên để hỏi.” Đáp án trong câu hỏi này là $$1/3$$, cũng chính là câu hỏi gốc của Martin.

“Trong tất cả các gia đình có hai con, một người con trong số đó được chọn ngẫu nhiên, và người đó là con trai.” Đáp án lúc này lại là $$1/2$$.

Nói cách khác, ngoài vấn đề là một kết quả khác với trực quan thì cách phát biểu bài toán cũng rất dễ dẫn đến những bối rối gây tranh cãi.

Quay lại bài toán ngày thứ ba, với yêu cầu “có ít nhất một người là con trai và sinh vào thứ ba” thì khả năng cả $$2$$ đều là con trai là $$13/27$$. Tuy nhiên, câu hỏi gốc của Foshee lại là: “Trong toàn bộ các gia đình có hai con mà ít nhất có một người là con trai và sinh vào ngày thứ ba, hãy cho biết tỉ lệ các gia đình mà cả hai người con đều là con trai.” Và đáp án trong câu hỏi này, theo chính tác giả, là $$1/2$$.

## 4. Lời kết

Chuyên mục kỳ này ngắn hơn các kỳ trước do theo chủ ý của người viết, vốn dĩ các nghịch lý đã gây rất nhiều bối rối cho người đọc, nên nếu dùng quá nhiều bài toán sẽ khiến người đọc càng khó tiếp cận hơn, mất đi bản chất của toán học giải trí. Để có được bài viết này, chúng tôi tổng hợp và sử dụng các nguồn tham khảo chính sau:

1. Wikipedia, *Boy or Girl Paradox*.
2. Gardner, Martin, 1954: *The Second Scientific American Book of Mathematical Puzzles and Diversions*. Simon & Schuster.
3. Peter Lynch, *The Two-Child Paradox: Dichotomy and Ambiguity*, Irish Math. Soc. Bulletin 67 (2011), pp. 67-73.

Chúng tôi kết thúc chuyên mục tại đây và hẹn gặp lại các bạn trong số tới.

[^1]: Bạn đọc có thể xem lại ở Epsilon số 3 về cuộc đời của nhà toán học huyền thoại này.
