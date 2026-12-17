---
layout: epsilon_article
issue_slug: "so-13"
slug: "16-nhung-bi-an-cua-so-nguyen-to"
section: "Số học"
title: "Những bí ẩn của số nguyên tố"
author: "Ian Stewart (Trần Nam Dũng trích dịch)"
pages: "198–204"
year: 2017
lang: vi
permalink: /epsilon/so-13/nhung-bi-an-cua-so-nguyen-to/
---

**Tác giả:** Ian Stewart (Đại học Warwick, Anh)  
**Người trích dịch:** Trần Nam Dũng (trích từ sách *Những câu đố hóc búa của giáo sư Stewart*, bản tiếng Nga)

---

Trong toán học có những bí mật và thách đố của riêng mình, và những nhà toán học muốn giải mã những bí mật đó nhiều khi cũng giống như những thám tử. Họ tìm dấu hiệu, sử dụng các suy diễn logic, đưa ra kết luận và tìm kiếm chứng minh cho sự đúng đắn của mình. Các số nguyên tố là một miền đất giàu có cho những giả thuyết hữu lý mà chúng ta chưa biết là đúng hay sai. Dưới đây là 21 giả thuyết và bài toán nổi tiếng như vậy. Trong bài này, $$p_n$$ ký hiệu số nguyên tố thứ $$n$$.

---

### 1. Giả thuyết Agoh–Giuga

Số $$p$$ là số nguyên tố khi và chỉ khi $$pB_{p-1} + 1$$ chia hết cho $$p$$ (theo nghĩa đồng dư modulo $$p$$), trong đó $$B_k$$ là số Bernoulli thứ $$k$$ (Takashi Agoh, 1990). Những số Bernoulli đầu tiên là:

$$B_0 = 1, \quad B_1 = -\frac{1}{2}, \quad B_2 = \frac{1}{6}, \quad B_3 = 0, \quad B_4 = -\frac{1}{30}, \quad B_5 = 0, \quad B_6 = \frac{1}{42}, \quad B_7 = 0, \quad B_8 = -\frac{1}{30}.$$

Một khẳng định tương đương là: số $$p$$ là số nguyên tố khi và chỉ khi $$1^{p-1} + 2^{p-1} + \dots + (p-1)^{p-1} + 1$$ chia hết cho $$p$$ (Giuseppe Giuga, 1950). Phản ví dụ, nếu có, phải có ít nhất $$13\,800$$ chữ số (David Borwein, Jonathan Borwein, Peter Borwein và Roland Girgensohn, 1996). Ví dụ:

$$5B_4 + 1 = -\frac{1}{6} + 1 = \frac{5}{6} \equiv 0 \pmod{5}, \qquad 7B_6 + 1 = \frac{1}{6} + 1 = \frac{7}{6} \equiv 0 \pmod{7}.$$

### 2. Giả thuyết Andrica

Nếu $$p_n$$ là số nguyên tố thứ $$n$$ thì:

$$\sqrt{p_{n+1}} - \sqrt{p_n} < 1$$

(Dorin Andrica, 1986). Imran Ghory đã kiểm tra khẳng định này với $$n$$ đến $$1.3002 \times 10^{16}$$.

![Đồ thị giá trị căn p_{n+1} trừ căn p_n cho 200 số nguyên tố đầu tiên](/public/epsilon/so-13/figures/fig16-1.svg)

### 3. Giả thuyết Artin về căn nguyên thủy

Mọi số nguyên $$a$$, khác $$1$$ và không phải là số chính phương, là căn nguyên thủy theo modulo của vô số số nguyên tố. Tồn tại những công thức tường minh cho tỷ lệ các số như vậy theo chiều tăng của chúng (Emil Artin, 1927).

### 4. Giả thuyết Brocard

Với $$n > 1$$ tồn tại ít nhất $$4$$ số nguyên tố nằm giữa $$p_n^2$$ và $$p_{n+1}^2$$ (Henri Brocard, 1904).

### 5. Giả thuyết Cramér

Khoảng cách $$p_{n+1} - p_n$$ giữa hai số nguyên tố liên tiếp với $$n$$ đủ lớn không vượt quá $$(\ln p_n)^2$$ với hệ số cố định (Harald Cramér, 1936). Cramér chứng minh khẳng định tương tự với $$\sqrt{p_n}\ln p_n$$ dưới điều kiện giả thuyết Riemann đúng.

### 6. Giả thuyết Firoozbakht

Đại lượng $$p_n^{1/n}$$ giảm nghiêm ngặt (Farideh Firoozbakht, 1982), tức là $$p_n^{1/n} > p_{n+1}^{1/(n+1)}$$ với mọi số nguyên dương $$n$$. Khẳng định này đã được kiểm chứng với mọi số nguyên tố nhỏ hơn hoặc bằng $$4 \times 10^{18}$$.

### 7. Giả thuyết Hardy–Littlewood thứ nhất

Giả sử $$\pi_2(x)$$ ký hiệu số các số nguyên tố $$p \le x$$ sao cho $$p + 2$$ cũng là số nguyên tố. Định nghĩa hằng số các số nguyên tố sinh đôi:

$$C_2 = \prod_{p \ge 3} \frac{p(p - 2)}{(p - 1)^2} \approx 0.66016.$$

Khi đó:

$$\pi_2(n) \sim 2C_2 \frac{n}{(\ln n)^2}$$

(Godfrey Harold Hardy và John Edensor Littlewood, 1923).

### 8. Giả thuyết Gilbreath

Bắt đầu từ dãy số nguyên tố $$2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, \dots$$ và lấy trị tuyệt đối của hiệu các số hạng liên tiếp:

$$1, 2, 2, 4, 2, 4, 2, 4, 6, 2, \dots$$

Lặp lại quá trình này nhiều lần:
- $$1, 0, 2, 2, 2, 2, 2, 2, 4, \dots$$
- $$1, 2, 0, 0, 0, 0, 0, 2, \dots$$
- $$1, 2, 0, 0, 0, 0, 2, \dots$$
- $$1, 2, 0, 0, 0, 2, \dots$$
- $$1, 2, 0, 0, 2, \dots$$

Norman Gilbreath (1958) và François Proth (1878) dự đoán số hạng đầu tiên của mọi dãy thu được luôn là $$1$$. Năm 1993, Andrew Odlyzko đã kiểm tra giả thuyết này cho $$3.4 \times 10^{11}$$ dãy số đầu tiên.

### 9. Giả thuyết Goldbach về số chẵn

Mọi số nguyên chẵn lớn hơn $$2$$ đều có thể biểu diễn dưới dạng tổng hai số nguyên tố (Christian Goldbach, 1742). T. Oliveira e Silva đã kiểm tra giả thuyết này trên máy tính cho $$n \le 1.609 \times 10^{18}$$ (và xa hơn tới $$4 \times 10^{18}$$).

### 10. Giả thuyết Grimm

Mỗi một phần tử của tập hợp các hợp số liên tiếp có thể cho tương ứng với các số nguyên tố phân biệt là ước của nó (C. A. Grimm, 1969). Ví dụ, với $$32, 33, 34, 35, 36$$ có thể cho tương ứng với $$2, 11, 17, 5, 3$$.

### 11. Bài toán thứ tư của Landau

Năm 1912, Edmund Landau liệt kê bốn bài toán nền tảng về số nguyên tố. Ba bài toán đầu là giả thuyết Goldbach, giả thuyết số nguyên tố sinh đôi và giả thuyết Legendre. Bài toán thứ tư hỏi: *Phải chăng tồn tại vô số số nguyên tố $$p$$ sao cho $$p - 1$$ là số chính phương, tức $$p = x^2 + 1$$ với $$x \in \mathbb{Z}$$?*

Một số ví dụ đầu tiên: $$2, 5, 17, 37, 101, 197, 257, 401, 577, 677, 1297, 3137, 4357, 5477, 7057, 8101, 8837, 12101, 13457, 14401, 15377$$, hay số lớn hơn:

$$p = 15241578753238836750495351562566681945005334557625361987875019051998750190521$$

ứng với $$x = 1234567890123456789012345678901234567890$$. Năm 1997, John Friedlander và Henryk Iwaniec chứng minh có vô số số nguyên tố dạng $$x^2 + y^4$$; Iwaniec cũng chứng minh có vô số số dạng $$x^2 + 1$$ có không quá hai ước nguyên tố.

### 12. Giả thuyết Legendre

Với mọi số nguyên dương $$n$$, tồn tại ít nhất một số nguyên tố nằm giữa $$n^2$$ và $$(n + 1)^2$$ (Adrien-Marie Legendre). Khẳng định này là hệ quả của giả thuyết Andrica và giả thuyết Oppermann, và đã được kiểm chứng đến $$10^{18}$$.

### 13. Giả thuyết Lemoine (hay giả thuyết Levy)

Mọi số nguyên lẻ lớn hơn $$5$$ đều có thể viết dưới dạng tổng của một số nguyên tố lẻ và hai lần một số nguyên tố khác (Émile Lemoine, 1894; Hyman Levy, 1963). Đã được kiểm tra đến $$10^9$$.

### 14. Giả thuyết Mersenne

Năm 1644, Marin Mersenne thông báo rằng các số $$2^n - 1$$ là nguyên tố với $$n = 2, 3, 5, 7, 13, 17, 19, 31, 67, 127, 257$$ và là hợp số với tất cả các $$n < 257$$ còn lại. Sau này người ta chỉ ra Mersenne sai ở 5 trường hợp: $$n = 67, 257$$ cho hợp số, còn $$n = 61, 89, 107$$ cho số nguyên tố.

### 15. Giả thuyết Mersenne mới (Bateman, Selfridge và Wagstaff)

Với mọi số nguyên tố lẻ $$p$$, nếu hai trong ba điều kiện sau đúng thì điều kiện thứ ba cũng đúng:
1. $$p = 2^k \pm 1$$ hoặc $$p = 4^k \pm 3$$ với số nguyên dương $$k$$ nào đó.
2. Số $$2^p - 1$$ nguyên tố (số nguyên tố Mersenne).
3. Số $$\frac{2^p + 1}{3}$$ nguyên tố (số nguyên tố Wagstaff).

(Paul Bateman, John Selfridge và Samuel Wagstaff Jr., 1989)

### 16. Giả thuyết Lenstra–Pomerance–Wagstaff

Tồn tại vô số số nguyên tố Mersenne, trong đó số các số nguyên tố Mersenne nhỏ hơn $$x$$ xấp xỉ bằng $$\frac{e^\gamma \ln\ln x}{\ln 2}$$, với $$\gamma \approx 0.577$$ là hằng số Euler (Hendrik Lenstra, Carl Pomerance và Samuel Wagstaff Jr.).

### 17. Giả thuyết Oppermann

Với mỗi số nguyên $$n > 1$$ tồn tại ít nhất một số nguyên tố nằm giữa $$n(n - 1)$$ và $$n^2$$ và ít nhất một số nguyên tố nằm giữa $$n^2$$ và $$n(n + 1)$$ (Ludvig Henrik Ferdinand Oppermann, 1882).

### 18. Giả thuyết Polignac

Với mọi số nguyên dương chẵn $$n$$ tồn tại vô số cặp số nguyên tố liên tiếp với khoảng cách là $$n$$ (Alphonse de Polignac, 1849). Với $$n = 2$$ là cặp số nguyên tố sinh đôi; $$n = 4$$ là cặp số nguyên tố "anh em họ" $$(p, p + 4)$$; $$n = 6$$ là cặp số nguyên tố "sexy" $$(p, p + 6)$$ (từ tiếng Latin *sex* nghĩa là 6).

### 19. Giả thuyết Redmond–Sun

Mọi đoạn $$[x^m, y^n]$$ (với $$x, y, m, n \ge 2$$) đều chứa ít nhất một số nguyên tố, ngoại trừ $$[2^3, 3^2]$$, $$[5^2, 3^3]$$, $$[2^5, 6^2]$$, $$[11^2, 5^3]$$, $$[3^7, 13^3]$$, $$[5^5, 56^2]$$, $$[181^2, 2^{15}]$$, $$[43^3, 282^2]$$, $$[46^3, 312^2]$$, $$[22434^2, 55^5]$$ (Stephen Redmond và Zhi-Wei Sun, 2006). Đã được kiểm chứng cho tất cả các đoạn đến $$10^{12}$$.

### 20. Giả thuyết Hardy–Littlewood thứ hai

Nếu $$\pi(x)$$ là số các số nguyên tố nhỏ hơn hoặc bằng $$x$$ thì $$\pi(x + y) \le \pi(x) + \pi(y)$$ với mọi $$x, y \ge 2$$ (G. H. Hardy và J. E. Littlewood, 1923). Có những lập luận kỹ thuật dự đoán giả thuyết này sai, với phản ví dụ đầu tiên nằm trong khoảng từ $$1.5 \times 10^{174}$$ đến $$2.2 \times 10^{1198}$$.

### 21. Giả thuyết về số nguyên tố sinh đôi

Tồn tại vô số số nguyên tố $$p$$ sao cho $$p + 2$$ cũng nguyên tố. Tháng 9/2016, dự án tính toán phân tán *Twin Prime Search* và *PrimeGrid* công bố cặp số nguyên tố sinh đôi lớn nhất tính tới thời điểm đó:

$$2996863034895 \cdot 2^{1290000} \pm 1,$$

mỗi số có $$388\,342$$ chữ số. Trong đoạn từ $$1$$ đến $$10^{18}$$ có tất cả $$808\,675\,888\,577\,436$$ cặp số nguyên tố sinh đôi.
