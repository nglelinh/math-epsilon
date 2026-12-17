---
layout: epsilon_article
issue_slug: "so-08"
slug: "18-cac-van-de-co-dien-va-hien-dai"
section: "Các vấn đề cổ điển và hiện đại"
title: "Các vấn đề cổ điển và hiện đại: Đề tốt nghiệp THPT Pháp và bài toán Chia đoạn thẳng"
author: "Trần Nam Dũng"
pages: "173–188"
year: 2016
lang: vi
permalink: /epsilon/so-08/cac-van-de-co-dien-va-hien-dai/
---

*Trần Nam Dũng (Đại học Khoa học Tự nhiên – ĐHQG TP.HCM)*

Chuyên mục kỳ này giới thiệu **Đề thi tốt nghiệp THPT môn Toán của Pháp** (*Concours Général* / đề thi tổng hợp do GS. Nguyễn Tiến Dũng giới thiệu, Lê Phúc Lữ và Huỳnh Công Bằng dịch) gồm 3 chuỗi bài toán xâu chuỗi trong 5 giờ, cùng **lời giải bài toán Chia đoạn thẳng** đã đăng ở Epsilon số 4.

---

## Phần I. Đề tốt nghiệp THPT môn Toán của Pháp

*(Thời gian làm bài: 5 giờ; được dùng máy tính bỏ túi; gồm 3 bài toán độc lập.)*

### Bài 1. Tổng của những con số lập phương

Với mỗi số nguyên dương $$n$$, gọi $$n^3$$ là lập phương của $$n$$. Quy ước:
- $$S$$ là tập hợp các số nguyên dương biểu diễn được dưới dạng tổng các lập phương phân biệt;
- $$S_0$$ là tập hợp các số nguyên dương biểu diễn được dưới dạng tổng các lập phương chẵn phân biệt;
- $$S_1$$ là tập hợp các số nguyên dương biểu diễn được dưới dạng tổng các lập phương lẻ phân biệt.

*(Ví dụ: $$8 = 2^3 \in S$$, $$190 = 1^3 + 4^3 + 5^3 \in S$$; $$216 = 6^3 \in S_0$$, $$1072 = 2^3 + 4^3 + 10^3 \in S_0$$; $$125 = 5^3 \in S_1$$, $$2568 = 1^3 + 3^3 + 7^3 + 13^3 \in S_1$$.)*

Ta sẽ chứng minh mọi số nguyên dương đủ lớn đều thuộc $$S$$ qua các bước sau:

1. Chứng minh rằng $$2016 \in S_0$$.
2. Chứng minh rằng:
   a) Với mọi số thực $$x \ge 5$$ thì $$(2x + 1)^3 \le 2(2x - 1)^3$$.
   b) Với số nguyên dương $$k > 5$$ và mọi số nguyên $$p \ge k$$ thì:

$$(2p + 1)^3 \le (2k - 1)^3 + \sum_{j=k}^{p} (2j - 1)^3.$$

3. Chứng minh rằng tồn tại $$288$$ số $$s_1, s_2, \dots, s_{288} \in S_1$$ sao cho $$s_i \equiv i \pmod{288}$$ với mọi $$i = 1, 2, \dots, 288$$.

Cố định bộ $$(s_1, \dots, s_{288})$$ và đặt $$m = \max\{s_1, \dots, s_{288}\}$$.

4. Gọi $$n$$ là số nguyên dương thỏa $$288n \ge m$$ và xét cấp số cộng nguyên dương $$u_1, u_2, \dots, u_n$$ công sai $$288$$. Chứng minh rằng mọi số nguyên thuộc đoạn $$[m + u_1, 288n + u_1]$$ đều viết được dưới dạng $$s_i + u_j$$ với $$1 \le i \le 288$$ và $$1 \le j \le n$$.
5. Cho biết đồng nhất thức:

$$(2x + 12)^3 + (2x + 4)^3 + (2x + 2)^3 - (2x + 10)^3 - (2x + 8)^3 - (2x)^3 = 288.$$

   a) Chứng minh tồn tại số nguyên dương $$u$$ sao cho $$u, u + 288, u + 576 \in S_0$$.
   b) Chứng minh rằng với mọi $$n \ge 2$$, tồn tại $$n$$ phần tử trong $$S_0$$ lập thành một cấp số cộng công sai $$288$$.
6. Cho $$k \ge 5$$ thỏa $$(2k + 1)^3 > m$$.
   a) Chứng minh tồn tại số nguyên dương $$N \ge 1$$ sao cho mọi số nguyên dương thuộc đoạn $$\left[N,\; N + 2(2k - 1)^3\right]$$ đều biểu diễn được dưới dạng $$s_i + u$$ với $$1 \le i \le 288$$ và $$u \in S_0$$.
   b) Chứng minh mọi số nguyên dương $$\ge N$$ đều thuộc $$S$$. *(Gợi ý: xét đoạn $$[N, N_p]$$ với $$N_p = N + (2k - 1)^3 + \sum_{j=k}^p (2j - 1)^3$$.)*

---

### Bài 2. Thám hiểm rừng rậm

Một nhà thám hiểm đứng tại gốc tọa độ $$O(0, 0)$$ trong mặt phẳng tọa độ. Các thân cây được mô hình hóa thành các hình tròn cùng bán kính $$R > 0$$ đặt tại các điểm nguyên $$(a, b)$$ với $$a, b$$ là các số nguyên dương **lẻ** (xét góc phần tư thứ nhất $$a > 0, b > 0$$).

![Minh họa tia nhìn xuyên qua khu rừng](/public/epsilon/so-08/figures/fig18-1.svg)

Ta nói nhà thám hiểm có thể "nhìn xuyên qua" khu rừng nếu tồn tại một tia $$D_m : y = mx$$ ($$x > 0, m > 0$$) xuất phát từ $$O$$ không cắt bất kỳ hình tròn nào. Thừa nhận kết quả: với mọi số vô tỉ $$m > 0$$ và mọi $$\varepsilon > 0$$, tồn tại các số nguyên dương lẻ $$a, b$$ sao cho $$\lvert b - ma \rvert < \varepsilon$$.

1. Cho $$a, b, m > 0$$. Chứng minh tia $$D_m$$ cắt hình tròn tâm $$(a, b)$$ bán kính $$R$$ khi và chỉ khi:

$$\lvert b - ma \rvert \le R\sqrt{1 + m^2}.$$

2. Từ đó suy ra nếu $$m$$ là số vô tỉ thì $$D_m$$ luôn vướng phải một gốc cây.
3. Giả sử $$m = \frac{b}{a}$$ với $$a, b \in \mathbb{Z}_{>0}$$ và $$\gcd(a, b) = 1$$:
   a) Nếu $$a, b$$ cùng lẻ, hỏi $$D_m$$ có vướng phải gốc cây nào không?
   b) Nếu $$a, b$$ khác tính chẵn lẻ và $$D_m$$ bị vướng vào một cây, chứng minh rằng $$1 \le R\sqrt{a^2 + b^2}$$.
4. Chứng minh rằng nếu mọi tia $$D_m$$ ($$m > 0$$) đều vướng cây thì $$R \ge \frac{1}{\sqrt{5}}$$.
5. Giả sử $$R \ge \frac{1}{\sqrt{5}}$$. Chứng minh mọi tia $$D_m$$ ($$m > 0$$) đều vướng phải các gốc cây ở "hàng đầu tiên", tức tại tọa độ $$(\alpha, 1)$$ hoặc $$(1, \alpha)$$ với $$\alpha$$ nguyên dương lẻ.
6. Chứng minh rằng nếu người quan sát có thể nhìn xuyên qua hàng đầu tiên này thì có thể nhìn xuyên qua cả khu rừng.

---

### Bài 3. Hành trình trong miền số phức

Ký hiệu $$j = e^{\frac{2i\pi}{3}}$$ và $$P(A)$$ là xác suất của biến cố $$A$$.

1. a) Chứng tỏ $$j^3 = 1$$ và $$1 + j + j^2 = 0$$.
   b) Trong mặt phẳng phức, ba điểm biểu diễn $$1, j, j^2$$ tạo thành tam giác có đặc điểm gì?
   c) Chứng minh rằng nếu $$a, b, c \in \mathbb{R}$$ thỏa $$a + bj + cj^2 = 0$$ thì $$a = b = c$$.

Tung một con xúc xắc đồng chất 6 mặt (từ 1 đến 6); gọi $$F$$ là số chấm xuất hiện và $$Z = j^F$$.

2. Chứng minh $$Z \in \{1, j, j^2\}$$ và $$P(Z = 1) = P(Z = j) = P(Z = j^2) = \frac{1}{3}$$.

Tung xúc xắc $$n \ge 1$$ lần độc lập, gọi $$F_k$$ là kết quả lần thứ $$k$$, $$Z_k = j^{F_k}$$, $$S_n = Z_1 + \cdots + Z_n$$ và $$p_n = P(S_n = 0)$$. Gọi $$U_n, V_n, W_n$$ lần lượt là số chỉ số $$k \in [1, n]$$ mà $$Z_k = 1, j, j^2$$.

3. a) Tính $$U_n + V_n + W_n$$.
   b) Chứng minh $$S_n = U_n + jV_n + j^2 W_n$$.
   c) Chứng minh nếu $$S_n = 0$$ thì $$U_n = V_n = W_n$$.
   d) Suy ra nếu $$3 \nmid n$$ thì $$p_n = 0$$.
4. Giả sử $$n = 3m$$ ($$m \ge 1$$):
   a) Chứng minh $$U_n$$ tuân theo phân phối nhị thức và xác định các tham số.
   b) Suy ra $$P(U_n = m) = \binom{3m}{m} \frac{2^{2m}}{3^{3m}}$$.
   c) Chứng minh xác suất có điều kiện $$P_{U_n = m}(V_n = m) = 2^{-2m}\binom{2m}{m}$$.
   d) Suy ra $$p_{3m} = 3^{-3m}\binom{3m}{m}\binom{2m}{m}$$.
   e) Chứng minh $$\frac{p_{3m+3}}{p_{3m}} = \frac{(3m+2)(3m+1)}{9(m+1)^2}$$.
5. Với mọi $$m \ge 1$$, chứng minh $$\frac{m}{m+1} \le \frac{p_{3m+3}}{p_{3m}}$$ và $$p_{3m} \ge \frac{2}{9m}$$.

Đặt $$X_n$$ là số chỉ số $$k \in [1, n]$$ sao cho $$S_k = 0$$.

6. a) Xác định biến ngẫu nhiên Bernoulli $$Y_k$$ ($$1 \le k \le n$$) thỏa $$X_n = Y_1 + \cdots + Y_n$$.
   b) Chứng minh kỳ vọng $$E(X_n) = p_1 + p_2 + \cdots + p_n$$.
   c) Suy ra $$\lim_{n \to +\infty} E(X_n) = +\infty$$.

Đặt $$q_n = P(X_n > 0)$$.

7. a) Chứng minh dãy $$(q_n)$$ hội tụ về một số thực $$q$$ với $$q_n \le q \le 1$$.
   b) Với $$r, n \in \mathbb{N}$$, chứng minh $$P(X_n \ge r) \le q^r$$.
   c) Suy ra với mọi $$n \ge 1$$, $$E(X_n) \le q + q^2 + \cdots + q^n$$.
   d) Rút ra kết luận ($$q = 1$$, tức bước đi ngẫu nhiên gần như chắc chắn quay về gốc $$0$$!).

---

## Phần II. Lời giải bài toán Chia đoạn thẳng (Epsilon số 4)

*Đề xuất bởi A. K. Tolpygo, K. K. Kokhas và A. Mogileva cho Hội nghị mùa hè Cuộc thi giữa các thành phố năm 2014.*

### 1. Dẫn nhập và các bài toán cơ bản

Chọn $$\alpha \in (0, \frac{1}{2})$$, đánh dấu trên $$[0, 1]$$ các điểm $$\{\alpha\}, \{2\alpha\}, \dots, \{(n-1)\alpha\}$$, chia đoạn $$[0, 1]$$ thành $$n$$ phần. Giả sử $$n > 10$$ và $$0{,}3 < \{\alpha\} < 0{,}7$$ (nếu không nói ngược lại, $$\alpha$$ vô tỉ; nếu $$\alpha = p/q$$ thì $$p < q$$). Ký hiệu $$L = L(\alpha, n)$$ là tỉ lệ giữa đoạn dài nhất và đoạn ngắn nhất.

- **Bài A1.** Với $$\alpha = p/q \in \mathbb{Q}$$, tồn tại $$n$$ sao cho $$L(n) = 1$$ (chọn $$n = q$$).
- **Bài A2.** Những giá trị $$k > 1$$ nào sao cho với mọi $$\alpha \in \mathbb{Q}$$, tồn tại $$n$$ với $$L(n) = k$$?
  - *Lời giải:* Chỉ có $$k = 2$$ và $$k = 3$$. Chẳng hạn, hai phân số $$\alpha = \frac{5}{12}$$ và $$\alpha = \frac{4}{13}$$ không có giá trị $$L$$ chung nào khác ngoài $$2$$ và $$3$$.

Tiếp theo giả sử $$\alpha$$ vô tỉ. Ta gọi $$n$$ là **số bậc 2** nếu có 2 độ dài đoạn thẳng khác nhau, và **số bậc 3** nếu có 3 độ dài khác nhau.

- **Bài B1.** *Chứng minh với mọi $$n$$, có ít nhất 2 và không quá 3 độ dài đoạn thẳng khác nhau (Định lý ba khoảng cách — Three-distance theorem).*
  - *Lời giải:* Xét một đoạn thẳng ở bước $$n$$ với hai đầu mút $$\{k\alpha\}, \{l\alpha\}$$. Dịch ngược chỉ số về $$\{(k-1)\alpha\}, \{(l-1)\alpha\}, \dots$$ cho tới phần tử đầu tiên $$\{(k-s)\alpha\}, \{(l-s)\alpha\}$$. Chỉ có 3 nguyên nhân chuỗi dừng lại: (1) $$k = s$$, (2) $$l = s$$, hoặc (3) đoạn $$\{(k-s-1)\alpha\}, \{(l-s-1)\alpha\}$$ bị chia đôi bởi điểm $$\{n\alpha\}$$. Hai chuỗi đầu luôn tồn tại, chuỗi thứ ba có thể không; độ dài trong mỗi chuỗi bằng nhau và độ dài chuỗi thứ ba bằng tổng hai độ dài kia: $$a < b < a + b$$. Điểm mới $$\{n\alpha\}$$ luôn chia đoạn dài nhất có độ dài $$a + b$$ thành hai đoạn $$a, b$$.

  Từ đó suy ra quy luật biến đổi của $$L$$ khi chuyển từ $$n$$ sang $$n + 1$$:
  - (a) Bậc 3 $$\to$$ bậc 3: $$L$$ không đổi.
  - (b) Bậc 3 $$\to$$ bậc 2 (khi đoạn $$a + b$$ cuối cùng biến mất): $$L = \frac{a+b}{a}$$ chuyển thành $$L' = \frac{b}{a} = L - 1$$.
  - (c) Không có sự chuyển đổi từ bậc 2 $$\to$$ bậc 2 (với $$n > 10$$ và $$0{,}3 < \{\alpha\} < 0{,}7$$).
  - (d) Bậc 2 $$\to$$ bậc 3 (với hai độ dài $$a < b$$): nếu $$a < \frac{b}{2}$$ thì $$L$$ không đổi; nếu $$a > \frac{b}{2}$$ thì $$L = \frac{b}{a}$$ đổi thành $$L' = \frac{b}{b - a} = \frac{L}{L - 1}$$.

- **Bài B2 & B3.** Với $$\alpha$$ vô tỉ, tồn tại vô số số bậc 2 và vô số số bậc 3. Gọi $$\varphi(m)$$ là số các số bậc 2 trong $$\{1, \dots, m\}$$; khi $$m \to \infty$$ thì $$\frac{\varphi(m)}{m} \to 0$$ (vì ngay sau một số bậc 2 là một dãy các số bậc 3 dài bằng số đoạn dài nhất, mà số đoạn dài nhất tiến ra $$\infty$$).
- **Bài B4 & B5.** Trong $$10^6$$ số đầu tiên, số các số bậc 2 tối đa là $$500{,}000$$ (đạt gần ngưỡng này khi chọn $$\alpha = \frac{1}{2} - \varepsilon$$ với $$\varepsilon < 10^{-6}$$). Tỉ lệ $$\frac{\varphi(m)}{m}$$ tiến về $$0$$ chậm nhất có thể với các số Liouville dạng $$\alpha = \frac{1}{2} - 10^{-6} - 10^{-10^6} - \dots$$, và nhanh nhất có thể theo cấp logarit $$\sim \ln m$$ (khoảng $$\ln 10^6 \approx 14$$–$$28$$ số, ví dụ với tỉ số vàng).
- **Bài C1.** Không tồn tại $$\alpha$$ sao cho $$L > 10$$ với mọi $$n \ge 10$$, vì theo các công thức biến đổi, $$L$$ luôn quay về giá trị $$< 2$$.
- **Bài C2.** Với $$n = 2{,}000{,}000$$, có thể chọn $$\alpha = \frac{1}{3} + \varepsilon$$ để đoạn $$[0{,}3; 0{,}8]$$ chứa khoảng $$\frac{2}{3}$$ tổng số điểm (hơn $$1{,}100{,}000$$ điểm).
- **Bài C3 & C4.** $$L$$ nhận hữu hạn giá trị khi và chỉ khi từ một lúc nào đó $$L$$ lặp lại qua các phép $$L \mapsto L - 1$$ và $$L \mapsto \frac{L}{L-1}$$, tức $$L$$ phải là nghiệm một phương trình bậc 2 hệ số nguyên (ví dụ $$\alpha = \sqrt{2}, \sqrt{3}, \tau$$). Nếu $$L$$ nhận một giá trị siêu việt (như $$\pi$$) thì $$L$$ nhận vô hạn giá trị.
- **Bài D1, D2, D3.** Với mọi $$\alpha$$ vô tỉ, luôn tồn tại giá trị của $$L$$ lặp lại hơn 1000 lần. Khẳng định D2 đúng ở trường hợp (3) (tùy thuộc vào $$\alpha$$). Ở D3, không tương đương: có thể lấy ví dụ khởi đầu $$L = \frac{100 + \sqrt{2}}{99 + \sqrt{2}}$$ nhận giá trị hữu hạn lần rồi rơi vào chu trình vô hạn $$\{\sqrt{2}, \sqrt{2}+1, \sqrt{2}+2\}$$.

### 2. Các bài toán liên quan (tỉ số vàng $$\tau = \frac{1 + \sqrt{5}}{2}$$)

![Tia góc vàng trên lưới ô vuông tạo dãy ký tự AABAABABAAB...](/public/epsilon/so-08/figures/fig18-2.svg)

- **Bài E1.** Ba cách xây dựng dãy $$AABAABABAAB\dots$$ đều cho cùng một dãy (dãy Sturmian/Fibonacci):
  1. Tia xuất phát từ nút lưới tạo góc liên quan $$\tau$$ cắt các đường thẳng đứng (ghi $$A$$) và đường nằm ngang (ghi $$B$$).
  2. Phép thế lặp $$A \mapsto AAB$$, $$B \mapsto AB$$ (chính là hợp thành hai lần phép thế $$A \mapsto BA, B \mapsto A$$ và $$A \mapsto AB, B \mapsto A$$).
  3. Thứ tự các đoạn dài ($$A$$) và ngắn ($$B$$) khi chia đoạn $$[0, 1]$$ với $$\alpha = \tau$$ tại các số bậc 2 ($$n = 3, 8, 21, \dots$$).
- **Bài E2.** Trong hai khúc bất kỳ cùng độ dài $$n$$ trên dãy, số ký tự $$A$$ chênh lệch nhau không quá 1 (chứng minh bằng cách chiếu lên hai trục tọa độ trên lưới ô vuông).
- **Bài E3.** Tương tự nếu nâng thêm $$2k$$ đơn vị, thu được dãy đối xứng khi $$\alpha^2 + 2\alpha - 1 = 0$$.
- **Bài P1–P4 ($$\alpha = \tau$$).** $$L$$ chỉ nhận 2 giá trị $$\tau$$ và $$\tau + 1 = \tau^2$$; tại các số bậc 2 thì $$L = \tau$$. Các số bậc 2 chính là dãy Fibonacci $$2, 3, 5, 8, 13, \dots$$, trong $$10^6$$ số đầu tiên có đúng 28 số ($$F_{28} = 832{,}040$$).
- **Bài T1–T2 ($$\alpha = \sqrt{2}$$).** $$L$$ nhận 3 giá trị $$\sqrt{2}, \sqrt{2}+1, \sqrt{2}+2$$ (với số bậc 2 là $$\sqrt{2}$$ và $$\sqrt{2}+1$$).
- **Bài K3 ($$\alpha = \frac{113}{248}$$).** Khai triển liên phân số:

$$\frac{113}{248} = \cfrac{1}{2 + \cfrac{1}{5 + \cfrac{1}{7 + \cfrac{1}{3}}}},$$

với các giản phân có mẫu số $$1, 2, 11, 79$$. Do đó các số bậc 2 gồm: $$2$$; $$3, 5, 7, 9, 11$$; $$13, 24, 35, \dots, 90$$; và toàn bộ các số từ $$169$$ đến $$248$$.
