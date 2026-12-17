---
layout: epsilon_article
issue_slug: "so-25"
slug: "07-cuoc-phieu-luu-cua-kien"
section: "Toán học thường thức"
title: "Cuộc phiêu lưu của kiến"
author: "Trần Quốc Đệ"
pages: "89–92"
year: 2025
lang: vi
permalink: /epsilon/so-25/cuoc-phieu-luu-cua-kien/
---

*Trần Quốc Đệ (Đại học Bách Khoa Hà Nội)*

**Giới thiệu.** Trong bài viết nhỏ này, thông qua các câu chuyện về con kiến, tác giả sẽ giới thiệu đến bạn đọc một số vấn đề cơ bản liên quan đến xác suất như: biến ngẫu nhiên, kỳ vọng, hàm mật độ xác suất,...

Bắt đầu với một bài toán "quen thuộc" như sau:

**Bài toán 1.** Trên một que gỗ độ dài $$1\text{ cm}$$ có một số con kiến di chuyển với tốc độ $$1\text{ cm/s}$$. Biết rằng nếu $$2$$ con kiến đi ngược chiều vào đụng nhau thì chúng sẽ quay đầu và di chuyển tiếp (vẫn giữ vận tốc cũ). Chứng minh sau $$1$$ giây thì mọi con kiến đều đã bò ra khỏi que gỗ.

**Lời giải.** Giả sử trên que gỗ ban đầu có $$n$$ con kiến, mỗi con kiến được đội trên đầu một cái mũ có đánh số từ $$1$$ tới $$n$$. Mỗi lần $$2$$ con kiến di chuyển ngược chiều đụng nhau, chúng quay đầu và di chuyển tiếp song *đồng thời cũng tráo đổi mũ* của chúng cho nhau.

Khi đó có thể nhận thấy rằng, các *số trên mũ của các con kiến đều di chuyển theo 1 hướng duy nhất* từ đầu tới cuối, và với vận tốc đều là $$1\text{ cm/s}$$. Do đó sau $$1$$ giây, tất cả các số sẽ biến mất khỏi que gỗ, cũng như khi đó các chú kiến đã bò hết ra ngoài que gỗ. $$\square$$

---

Tiếp theo, chúng ta xem xét một số tính chất về xác suất và kỳ vọng.

Xét $$X$$ là một biến ngẫu nhiên với hàm cộng dồn xác suất (cdf) $$F_X(x)$$. Ta có thể xây dựng được hàm phân bố xác suất của biến ngẫu nhiên:

$$Y_n = \min(X_1, \dots, X_n), \qquad Z_n = \max(X_1, \dots, X_n)$$

(trong đó $$X_i$$ là các biến ngẫu nhiên độc lập với cùng 1 cdf $$F_X(x)$$):

- $$P(Y_n \ge x) = \prod_{i=1}^n P(X_i \ge x) = P(X \ge x)^n \Rightarrow 1 - F_{Y_n}(x) = (1 - F_X(x))^n \Rightarrow f_{Y_n}(x) = n f_X(x) (1 - F_X(x))^{n-1}$$
- $$P(Z_n \le x) = \prod_{i=1}^n P(X_i \le x) = P(X \le x)^n \Rightarrow F_{Z_n}(x) = F_X(x)^n \Rightarrow f_{Z_n}(x) = n f_X(x) F_X(x)^{n-1}$$

**Bài toán 2.** Xét $$X_1, X_2, \dots, X_n$$ là các biến ngẫu nhiên uniform, độc lập trên đoạn $$[0, 1]$$. Đặt $$Y_n = \min(X_1, \dots, X_n)$$, $$Z_n = \max(X_1, \dots, X_n)$$. Tính $$E[Y_n]$$, $$E[Z_n]$$.

**Lời giải.** Áp dụng công thức bên trên với $$f_X(x) = 1$$ và $$F_X(x) = x$$ thu được:

$$E[Y_n] = \int_0^1 x f_{Y_n}(x)\,dx = \int_0^1 n x (1 - x)^{n-1}\,dx = \frac{1}{n+1}.$$

$$E[Z_n] = \int_0^1 x f_{Z_n}(x)\,dx = \int_0^1 n x^n\,dx = \frac{n}{n+1}. \quad \square$$

---

Áp dụng 2 bài toán trên ta thu được bài toán sau đây:

**Bài toán 3.** Trên một que gỗ độ dài $$1\text{ cm}$$ ta đặt ngẫu nhiên $$99$$ con kiến. Biết vận tốc các con kiến là $$1\text{ cm/s}$$ và nếu $$2$$ con kiến di chuyển ngược chiều nhau đụng nhau thì chúng sẽ quay đầu và di chuyển với vận tốc cũ. Gọi $$Z$$ là thời gian để toàn bộ $$99$$ con kiến bò hết ra khỏi que gỗ. Tính $$E[Z]$$.

**Lời giải.** Tương tự bài toán 1, nếu ta coi như các con kiến đội chiếc mũ trên đầu đánh số từ $$1$$ đến $$99$$, mỗi lần $$2$$ con kiến đụng nhau thì quay đầu đồng thời tráo đổi chiếc mũ đội trên đầu. Khi đó ta quan sát thấy mỗi số trên mũ đều di chuyển theo 1 hướng duy nhất từ đầu tới cuối với vận tốc $$1\text{ cm/s}$$. Do các con kiến được đặt ngẫu nhiên trên que gỗ, do đó thời gian để 1 số trên mũ di chuyển ra khỏi que gỗ là 1 biến ngẫu nhiên uniform trên đoạn $$[0, 1]$$.

Từ đó nếu $$Z$$ là thời gian để toàn bộ các con kiến bò ra khỏi que gỗ thì $$Z = \max(X_1, \dots, X_{99})$$ trong đó $$X_i$$ là các biến ngẫu nhiên độc lập uniform trên đoạn $$[0, 1]$$.

Sử dụng bài toán 2 ta thu được $$E[Z] = \frac{99}{100}$$ (lưu ý trong bài gốc ghi $$\frac{98}{99}$$, công thức chuẩn với $$n=99$$ là $$\frac{n}{n+1} = \frac{99}{100}$$). $$\square$$

*Nhận xét:* Nếu gọi $$Z$$ là thời gian con kiến đầu tiên rời khỏi que gỗ thì ta cũng tính được $$E[Z] = \frac{1}{100}$$ (tương ứng $$\frac{1}{n+1}$$ với $$n=99$$).

---

Sau đây là một số câu hỏi mở rộng từ bài toán trên:

**Bài toán 4.** Vẫn sử dụng đề bài từ Bài toán 3, gọi Alice là con kiến thứ $$50$$, tính xác suất Alice lúc rời khỏi que gỗ thì di chuyển trùng với hướng di chuyển ban đầu của nó (giả sử lúc ban đầu, Alice đi sang phải thì lúc rời khỏi que gỗ cũng đi sang phải).

**Lời giải.** Ta có các nhận xét sau đây:
- Vị trí tương đối của các con kiến là không thay đổi.
- Nếu ban đầu có $$t$$ con kiến rẽ phải thì khi kết thúc cũng có tổng cộng $$t$$ con kiến rẽ phải.

Không mất tổng quát, giả sử ban đầu Alice đi sang phải, thì để cuối cùng Alice kết thúc là đi bên phải thì khi đó lúc kết thúc phải có ít nhất $$50$$ con kiến rẽ phải do có $$49$$ con bên phải Alice và cả Alice, suy luận từ hai nhận xét trên.

Do vậy, ban đầu phải có ít nhất $$49$$ trong $$98$$ con kiến (không tính Alice là con ở chính giữa) là rẽ phải. Ta tính được xác suất của biến cố này là:

$$\frac{1}{2^{98}} \left(C_{98}^{49} + C_{98}^{50} + \dots + C_{98}^{98}\right) = \frac{1}{2} + \frac{\frac{1}{2}C_{98}^{49}}{2^{98}}. \quad \square$$

---

**Bài toán 5.** Tính xác suất để Alice là con kiến cuối cùng rời khỏi que gỗ.

**Lời giải.** Ta cũng có nhận xét sau đây: Để Alice là con kiến cuối cùng rời khỏi que gỗ thì lúc kết thúc phải có $$49$$ con chọn rẽ phải, $$49$$ con chọn rẽ trái.

Từ nhận xét trên kết hợp Bài toán 4 thì để Alice là con kiến cuối cùng rời khỏi que gỗ thì ban đầu phải có $$49$$ con chọn rẽ trái, $$49$$ con chọn rẽ phải. Do đó, xác suất biến cố này là:

$$\frac{C_{98}^{49}}{2^{99}}. \quad \square$$

---

**Bài toán 6.** Tính kỳ vọng số lần các con kiến va chạm. (Mỗi lần 2 con kiến đi ngược chiều đụng nhau được tính là 1 lần va chạm).

**Lời giải.** Giả sử mỗi con kiến cầm 1 chiếc cờ, mỗi lần 2 con kiến đụng nhau thì chúng đổi cờ. Khi đó, ta thấy rằng số lần va chạm bằng với số lần các cờ "lướt qua nhau". Chú ý cờ chỉ di chuyển theo 1 hướng nhất định từ đầu tới cuối, tương tự như Bài toán 1.

Xét 2 cờ bất kỳ, thì xác suất 2 cờ gặp nhau là $$\frac{1}{4}$$ (do chỉ có 1 khả năng (trái-phải) trong 4 khả năng trái-trái, phải-phải, trái-phải, phải-trái).

Mà có $$C_{99}^2$$ cặp cờ như vậy, vì thế nên kỳ vọng số lần va chạm là (theo tính chất tuyến tính của kỳ vọng):

$$\frac{1}{4} \cdot C_{99}^2. \quad \square$$
