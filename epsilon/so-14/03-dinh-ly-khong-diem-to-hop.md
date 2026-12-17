---
layout: epsilon_article
issue_slug: "so-14"
slug: "03-dinh-ly-khong-diem-to-hop"
section: "Toán học & Olympic"
title: "Định lý không điểm tổ hợp - Combinatorial Nullstellensatz"
author: "Vaselin Dimitrov (Trần Nam Dũng dịch và giới thiệu)"
pages: "16–23"
year: 2018
lang: vi
permalink: /epsilon/so-14/dinh-ly-khong-diem-to-hop/
---

*Vaselin Dimitrov*  
*(Trần Nam Dũng dịch và giới thiệu)*

## Giới thiệu

> *Từ người dịch bản tiếng Nga.* Thường thì hiếm khi một kết quả mới và quan trọng của toán học lại có thể trình bày trên ngôn ngữ mà một học sinh (cho dù là học sinh chuyên) có thể hiểu được. Phương pháp Combinatorial Nullstellensatz, được tìm ra 10 năm trước (bài viết này được đăng năm 2005 — *người dịch bản tiếng Việt*) bởi nhà toán học người Do Thái Noga Alon [Noga Alon, *Combinatorial Nullstellensatz*, Combinatorics, Probability and Computing, 8 (1-2), 7-29], là một ngoại lệ may mắn. Chúng tôi đăng bài viết của học sinh người Bulgaria Vaselin Dimitrov về các ứng dụng của kỹ thuật đơn giản nhưng rất mạnh này vào các bài toán tổ hợp và lý thuyết số.
>
> Ta đưa vào một số ký hiệu cần thiết. Số phần tử của tập hợp $$S$$ được ký hiệu là $$\lvert S\rvert$$. Ta ký hiệu $$\mathbb{Z}_n$$ là nhóm các lớp thặng dư theo mô-đun $$n$$ theo phép cộng; ký hiệu $$\mathbb{F}_p$$ là trường các lớp thặng dư theo mô-đun nguyên tố $$p$$ (các lớp thặng dư này thực sự tạo thành một trường, chúng có thể cộng, nhân và chia). Nếu $$F$$ là một trường thì $$F[x_1, x_2, \dots, x_n]$$ ký hiệu tập hợp các đa thức biến $$x_1, x_2, \dots, x_n$$ trên trường $$F$$. Trong một số trường hợp, ta sẽ thực hiện việc tính toán trong cấu trúc tương ứng (nhóm, trường, vành đa thức) mà không cần phải nói rõ cho từng trường hợp. Ví dụ hệ số nhị thức $$C_n^k$$ vốn là số nguyên dương sẽ được ta xét như phần tử của trường $$F$$ mà đa thức của chúng ta lấy hệ số. Ví dụ trong $$\mathbb{F}_3$$ ta có $$(1+x)^3 = 1 + 3x + 3x^2 + x^3 = 1 + x^3$$ bởi vì $$3 = 0$$.
>
> *Fedor Petrov*

## Dẫn nhập

Mục tiêu của bài báo này là qua ví dụ các bài toán olympiad giới thiệu với bạn đọc kỹ thuật đại số Combinatorial Nullstellensatz, được đề xuất bởi Noga Alon trong bài viết [1].

Ta đều biết trên một trường bất kỳ đa thức một biến bậc $$d$$ có không quá $$d$$ nghiệm. Sự kiện này được sử dụng rộng rãi trong các bài toán olympiad, và các nguyên lý nội suy dựa trên sự kiện này. Combinatorial Nullstellensatz mở rộng sự kiện này lên đa thức nhiều biến. Nói một cách nôm na thì bản chất của định lý như sau: nếu một đa thức của $$n$$ biến số bằng $$0$$ trên một hình hộp chữ nhật $$n$$ chiều đặc biệt nào đó thì đa thức này đồng nhất $$0$$. Từ đây mới xuất phát tên gọi Nullstellensatz, được dịch là định lý không điểm. Một kết quả đơn giản lại là một công cụ mạnh trong nhiều bài toán tổ hợp.

**Định lý 1 (Combinatorial Nullstellensatz).** Giả sử $$F$$ là trường và $$f \in F[x_1, x_2, \dots, x_n]$$ là đa thức không đồng nhất $$0$$ có tổng bậc $$\sum_{i=1}^n m_i$$, trong đó hệ số của $$x_1^{m_1} \dots x_n^{m_n}$$ khác $$0$$. Khi đó với mọi các tập hợp $$S_1, S_2, \dots, S_n \subseteq F$$ với $$\lvert S_i\rvert > m_i$$, $$1 \le i \le n$$, tồn tại $$c_i \in S_i$$ sao cho $$f(c_1, \dots, c_n) \neq 0$$.

Để chứng minh định lý này ta cần đến hai bổ đề.

**Bổ đề 1.** Giả sử rằng $$f$$, như một đa thức theo biến $$x_i$$, có bậc $$t_i$$, $$1 \le i \le n$$, và giả sử rằng $$S_i \subseteq F$$, $$\lvert S_i\rvert > t_i$$. Khi đó nếu $$f(x_1, \dots, x_n) = 0$$ với mọi bộ $$(x_1, \dots, x_n) \in (S_1 \times S_2 \times \dots \times S_n)$$, thì $$f \equiv 0$$.

*Chứng minh.* Dễ dàng chứng minh quy nạp theo $$n$$.

**Bổ đề 2.** Giả sử $$g_i = \prod_{s \in S_i} (x_i - s)$$, $$1 \le i \le n$$ là đa thức theo biến $$x_i$$. Nếu đa thức $$f$$ bằng $$0$$ tại mọi điểm mà tọa độ là nghiệm của các đa thức $$g_1, \dots, g_n$$ (tức là $$f(c_1, \dots, c_n) = 0$$ với $$c_i \in S_i$$), thì tồn tại các đa thức $$h_1, \dots, h_n \in F[x_1, \dots, x_n]$$ sao cho
$$f = \sum_{1 \le i \le n} h_i g_i,$$
trong đó $$\deg h_i \le \deg f - \deg g_i$$ với mọi $$i$$.

*Chứng minh.* Theo điều kiện của bổ đề
$$f(x_1, \dots, x_n) = 0 \text{ với mọi } (x_1, \dots, x_n) \in (S_1 \times S_2 \times \dots \times S_n).$$
Đặt $$t_i = \lvert S_i\rvert - 1$$. Với mọi $$i$$ ta khai triển đa thức $$g_i(x_i)$$ theo bậc của $$x_i$$:
$$g_i(x_i) = \prod_{s \in S_i} (x_i - s) = x_i^{t_i + 1} - \sum_{1 \le j \le t_i} g_{ij} x_i^j.$$
Khi đó với $$x_i \in S_i$$:
$$x_i^{t_i + 1} = \sum_{1 \le j \le t_i} g_{ij} x_i^j. \qquad (1)$$
Gọi $$\bar{f}$$ là đa thức thu được từ $$f$$ bằng cách sau: ta viết $$f$$ như tổng của các đơn thức và lần lượt thay các $$x_i^{m_i}$$, trong đó $$m_i > t_i$$, bằng các tổ hợp tuyến tính của các bậc nhỏ hơn của $$x_i$$, sử dụng hệ thức $$(1)$$.

Với mọi $$i \in \{1, 2, \dots, n\}$$ đa thức thu được có bậc theo biến $$x_i$$ không vượt quá $$t_i$$. Chú ý là đa thức $$\bar{f}$$ thu được từ $$f$$ bằng cách trừ đi các đa thức có dạng $$g_i h_i$$, trong đó $$\deg h_i \le \deg f - \deg g_i$$. Và hơn nữa thì $$\bar{f}(x_1, \dots, x_n) = f(x_1, \dots, x_n)$$ với mọi $$(x_1, \dots, x_n) \in (S_1 \times S_2 \times \dots \times S_n)$$. Như vậy $$\bar{f}(x_1, \dots, x_n) = 0$$ với mọi $$(x_1, \dots, x_n) \in (S_1 \times S_2 \times \dots \times S_n)$$. Theo bổ đề 1, $$\bar{f} \equiv 0$$. Suy ra $$f = \sum_{i=1}^n h_i g_i$$, là điều phải chứng minh.

*Chứng minh định lý 1.* Không mất tính tổng quát, giả sử rằng $$\lvert S_i\rvert = t_i + 1$$ với mọi $$i$$ (ở đây $$t_i = m_i$$). Giả sử rằng kết luận của định lý không đúng. Khi đó đa thức $$f$$ bằng $$0$$ tại mọi điểm mà tọa độ là nghiệm của các đa thức $$g_1, \dots, g_n$$. Theo bổ đề 2 tồn tại các đa thức $$h_1, \dots, h_n$$ sao cho
$$f = \sum_{1 \le i \le n} h_i g_i.$$
Theo điều kiện định lý, hệ số của $$\prod_{i=1}^n x_i^{t_i}$$ khác $$0$$. Nhưng $$\deg h_i \le \deg f - \deg g_i$$ theo bổ đề 2 nên bậc của đa thức $$h_i g_i = h_i \prod_{s \in S_i} (x_i - s)$$ không vượt quá $$\deg f$$, trong đó tất cả các đơn thức bậc $$\deg f$$ có trong $$h_i g_i$$ đều chia hết cho $$x_i^{t_i + 1}$$. Như vậy, hệ số của $$\prod_{i=1}^n x_i^{t_i}$$ trong mỗi số hạng $$h_i g_i$$, và có nghĩa là trong cả tổng $$f = \sum_{1 \le i \le n} h_i g_i$$ bằng $$0$$. Mâu thuẫn.

## Các bài toán

**Bài toán 1 (Định lý Cauchy – Davenport).** Với các tập hợp $$A, B$$ trong một trường số nào đó ta định nghĩa $$A + B = \{a + b \mid a \in A, b \in B\}$$. Khi đó với mọi số nguyên tố $$p$$ và với mọi tập hợp $$A, B \subseteq \mathbb{Z}_p$$ ta có
$$\lvert A + B\rvert \ge \min\{p, \lvert A\rvert + \lvert B\rvert - 1\}. \qquad (2)$$

*Lời giải.* Nếu như $$\lvert A + B\rvert > p$$ (hay $$A + B = \mathbb{Z}_p$$) thì khẳng định của bài toán là hiển nhiên. Giả sử $$\lvert A\rvert + \lvert B\rvert \le p$$ và giả sử ngược lại rằng $$\lvert A + B\rvert \le \lvert A\rvert + \lvert B\rvert - 2$$. Khi đó trong $$\mathbb{Z}_p$$ tồn tại tập hợp $$C$$ chứa $$A + B$$ có $$\lvert C\rvert = \lvert A\rvert + \lvert B\rvert - 2$$ phần tử.

Xét đa thức
$$f(x, y) = \prod_{c \in C} (x + y - c)$$
trong $$\mathbb{F}_p[x, y]$$. Bậc của nó bằng $$\lvert A\rvert + \lvert B\rvert - 2$$, và hệ số của $$x^{\lvert A\rvert - 1} y^{\lvert B\rvert - 1}$$ bằng $$C_{\lvert A\rvert + \lvert B\rvert - 2}^{\lvert A\rvert - 1} \bmod p$$. Biểu thức này không bằng $$0$$, bởi vì $$\lvert A\rvert + \lvert B\rvert \le p$$. Theo định lý không điểm tổ hợp, tồn tại $$a \in A$$ và $$b \in B$$ sao cho $$f(a, b) \neq 0$$. Điều này mâu thuẫn với định nghĩa của $$f$$. Vậy điều giả sử là sai, nghĩa là $$\lvert A + B\rvert \ge \lvert A\rvert + \lvert B\rvert - 1$$.

Định lý Cauchy–Davenport có nhiều ứng dụng. Và ứng dụng nổi tiếng nhất là kết quả kinh điển sau:

**Bài toán 2 (Định lý Erdős–Ginzburg–Ziv).** Cho số nguyên dương $$n$$. Khi đó từ $$2n - 1$$ số luôn chọn được $$n$$ số có tổng chia hết cho $$n$$.

*Lời giải.* Bằng quy nạp ta có thể đưa bài toán về trường hợp $$n = p$$ là số nguyên tố (Nếu $$n = ab$$ và khẳng định đã được chứng minh với $$a$$ và $$b$$ thì từ $$2n - 1$$ số, ta có thể lần lượt lấy được $$2b - 1$$ bộ $$a$$ số (các bộ không giao nhau) sao cho tổng các số của mỗi bộ chia hết cho $$a$$. Chia các tổng này cho $$a$$ rồi áp dụng cho các thương thu được khẳng định đối với $$b$$.)

Giả sử $$a_1, a_2, \dots, a_{2p-1}$$ là các số nguyên đã cho. Không mất tính tổng quát có thể giả sử $$0 \le a_1 \le \dots \le a_{2p-1} \le p - 1$$. Ta xét hai trường hợp:

1. $$a_{i+p-1} = a_i$$ với $$i$$ nào đó thuộc $$\{1, \dots, p - 1\}$$. Khi đó khẳng định là hiển nhiên vì ta có thể chọn các số $$a_i = a_{i+1} = \dots = a_{i+p-1}$$.
2. $$a_{i+p-1} > a_i$$ với mọi $$i \in \{1, \dots, p - 1\}$$. Trong trường hợp này ta xét các tập hợp
$$A_i = \{a_i, a_{i+p-1}\}, \qquad 1 \le i \le p - 1.$$

Lần lượt áp dụng bài toán 1, ta có
$$\lvert A_1 + A_2 + \dots + A_{p-1}\rvert \ge p,$$
tức là $$A_1 + A_2 + \dots + A_{p-1} = \mathbb{Z}_p$$. Nói riêng $$-a_{2p-1} \in A_1 + A_2 + \dots + A_{p-1}$$. Như vậy tồn tại các số $$c_i \in \{a_i, a_{i+p-1}\}$$, sao cho $$c_1 + \dots + c_{p-1} + a_{2p-1} = 0$$ (trong $$\mathbb{Z}_p$$).

Lưu ý rằng định lý Erdős–Ginzburg–Ziv có thể được chứng minh một cách độc lập mà không cần dùng đến định lý không điểm tổ hợp. Chúng tôi dành việc tìm một chứng minh như vậy cho bạn đọc như một bài tập.

**Bài toán 3.** Cho $$d, n \in \mathbb{N}$$ và $$p$$ là số nguyên tố. Khi đó tồn tại các số $$x_1, \dots, x_d \in \mathbb{Z}$$, sao cho
$$x_1^d + x_2^d + \dots + x_d^d \equiv n \pmod{p}.$$

*Lời giải.* Ta có thể giả sử rằng $$d < p$$, bởi vì nếu $$d \ge p$$ thì theo định lý nhỏ Fermat, $$x^d \equiv x^{d+1-p} \pmod{p}$$. Giả sử $$d = a d_1$$, trong đó $$d_1 \mid p - 1$$, $$(a, p - 1) = 1$$. Khi đó
$$x^d = (x^a)^{d_1}.$$
Nhưng ánh xạ $$x \mapsto x^a$$ là một song ánh từ $$\mathbb{F}_p$$ vào chính nó (thật vậy, tìm được các số nguyên dương $$k, l$$ sao cho $$ak = (p - 1)l + 1$$, do đó nếu như chẳng hạn $$x_1^a = x_2^a \neq 0$$ thì $$x_1 = x_1^{ak} = x_2^{ak} = x_2$$).

Vì vậy chỉ cần chứng minh khẳng định cho trường hợp $$d \mid p - 1$$; giả sử $$p - 1 = kd$$, $$k \in \mathbb{N}$$. Xét đa thức
$$f(x_1, \dots, x_d) = \prod_{j \in \mathbb{Z}_p \setminus \{n\}} (x_1^d + \dots + x_d^d - j).$$
Bậc của $$f$$ bằng $$(p - 1)d$$, và hệ số của $$x_1^{p-1} \dots x_d^{p-1}$$ bằng $$(kd)!/(k!)^d \neq 0$$ bởi vì $$kd = p - 1 < p$$. Theo định lý không điểm tổ hợp, đa thức $$f$$ không đồng nhất bằng $$0$$. Vì vậy có thể chọn được các giá trị $$x_1, \dots, x_d$$, sao cho $$x_1^d + \dots + x_d^d \neq j$$ với mọi $$j \in \mathbb{Z}_p \setminus \{n\}$$. Nhưng khi đó $$x_1^d + \dots + x_d^d = n$$, chính là điều phải chứng minh.

Kết quả tiếp theo đây là một mở rộng của định lý Chevalley–Warning. Như chúng ta sẽ thấy ở trong các bài toán 5–6, hệ quả đơn giản này của định lý không điểm tổ hợp sẽ là một công cụ rất mạnh.

**Định lý 2.** Cho $$p$$ là số nguyên tố và $$f_1, \dots, f_k \in \mathbb{F}_p[x_1, \dots, x_n]$$ là các đa thức $$n$$ biến trên $$\mathbb{F}_p$$ sao cho $$f_i(0, \dots, 0) = 0$$ với $$1 \le i \le k$$. Giả sử $$S_1, \dots, S_n \subseteq \mathbb{F}_p$$ là các tập con của $$\mathbb{F}_p$$, sao cho $$0 \in S_j$$ với mọi $$j$$ và
$$\sum_{1 \le j \le n} (\lvert S_j\rvert - 1) > (p - 1)(\deg f_1 + \dots + \deg f_k). \qquad (3)$$
Khi đó hệ
$$f_i(x_1, \dots, x_n) = 0, \qquad 1 \le i \le k, \qquad (4)$$
có nghiệm $$(x_1, \dots, x_n) \in S_1 \times \dots \times S_n$$, khác $$(0, \dots, 0)$$.

*Chứng minh.* Xét đa thức
$$F(x_1, \dots, x_n) = \prod_{i=1}^k \left(1 - f_i^{p-1}(x_1, \dots, x_n)\right) - \delta \prod_{j=1}^n \prod_{s \in S_j \setminus \{0\}} (x_j - s),$$
trong đó
$$\delta = (-1)^{\lvert S_1\rvert + \dots + \lvert S_n\rvert - n} \prod_{j=1}^n \prod_{s \in S_j \setminus \{0\}} s^{-1} \neq 0$$
được chọn sao cho $$F(0, \dots, 0) = 0$$ (ở đây với mỗi $$s \in \mathbb{F}_p \setminus \{0\}$$ ta ký hiệu $$s^{-1}$$ là nghịch đảo của $$s$$ trong $$\mathbb{F}_p$$, tức là phần tử $$s'$$ duy nhất trong $$\mathbb{F}_p$$ sao cho $$ss' = 1$$).

Theo $$(3)$$, $$F$$ là đa thức bậc $$\sum_{1 \le j \le n} (\lvert S_j\rvert - 1)$$, trong đó hệ số của $$x_1^{\lvert S_1\rvert - 1} x_2^{\lvert S_2\rvert - 1} \dots x_n^{\lvert S_n\rvert - 1}$$ bằng $$-\delta \neq 0$$. Từ định lý không điểm tổ hợp suy ra tồn tại $$(c_1, \dots, c_n) \in S_1 \times \dots \times S_n$$, sao cho $$F(c_1, \dots, c_n) \neq 0$$. Vì $$F(0, \dots, 0) = 0$$ nên không phải tất cả các $$c_i$$ đều bằng $$0$$. Nhưng khi đó
$$\prod_{j=1}^n \prod_{s \in S_j \setminus \{0\}} (c_j - s) = 0,$$
từ đó
$$f_i^{p-1}(c_1, \dots, c_n) \neq 1 \text{ với } 1 \le i \le k.$$
Nhưng theo định lý nhỏ Fermat $$a^{p-1} = 1$$ trong trường $$\mathbb{F}_p$$ nếu $$a \neq 0$$.

Suy ra $$f_i(c_1, \dots, c_n) = 0$$ với $$1 \le i \le k$$. Tức là hệ $$(4)$$ có nghiệm khác $$0$$ là $$(c_1, \dots, c_n) \in S_1 \times \dots \times S_n$$. Định lý được chứng minh.

Khi $$S_1 = \dots = S_n = \mathbb{F}_p$$ ta được định lý Chevalley–Warning. Và sau đây là hai hệ quả trực tiếp nữa.

**Bài toán 4 (Troi–Zannier, 1997).** Cho $$k \in \mathbb{N}$$ và $$p$$ là số nguyên tố. Giả sử rằng $$S_1, \dots, S_n \subseteq \{0, 1, \dots, p - 1\}$$ là các tập hợp có chứa $$0$$ và sao cho $$\sum_{1 \le j \le n} (\lvert S_j\rvert - 1) \ge 1 + k(p - 1)$$. Giả sử $$a_{ji}$$, $$1 \le j \le k$$, $$1 \le i \le n$$ là các số nguyên bất kỳ. Khi đó tồn tại các phần tử $$x_i \in S_i$$, $$1 \le i \le n$$, không phải tất cả đều bằng $$0$$, sao cho
$$a_{j1}x_1 + a_{j2}x_2 + \dots + a_{jn}x_n \equiv 0 \pmod{p}$$
với mọi $$j \in \{1, \dots, k\}$$.

*Lời giải.* Đây là hệ quả của định lý 2 với $$f_j(x_1, \dots, x_n) = a_{j1}x_1 + a_{j2}x_2 + \dots + a_{jn}x_n$$.

Với $$S_1 = \dots = S_n = \{0, 1\}$$ ta thu được kết quả kinh điển của Olson, đã từng được sử dụng trong các chủ đề olympic toán (ví dụ trong IMO Shortlist năm 2003, định lý Olson được đề cập như một bài toán số học).

**Hệ quả (Olson, 1969).** Cho $$k, n \in \mathbb{N}$$ và $$p$$ là số nguyên tố, hơn nữa $$n \ge 1 + k(p - 1)$$. Giả sử $$a_{ji}$$ là các số nguyên bất kỳ, $$1 \le j \le k$$, $$1 \le i \le n$$. Khi đó tồn tại tập con khác rỗng các chỉ số $$I \subset \{1, \dots, n\}$$, sao cho
$$\sum_{i \in I} a_{ji} \equiv 0 \pmod{p}$$
với mọi $$j = 1, 2, \dots, k$$.

**Bài toán 5 (Alon).** Cho $$p$$ là số nguyên tố và $$G$$ là đồ thị vô hướng, trong đó bậc trung bình của các đỉnh (tức là trung bình cộng của bậc các đỉnh) không nhỏ hơn $$2p - 2$$ và bậc cao nhất của một đỉnh không lớn hơn $$2p - 1$$. Khi đó $$G$$ có chứa đồ thị con $$p$$-đều (tức là có thể bỏ đi một số cạnh và một số đỉnh của đồ thị để bậc của mỗi đỉnh còn lại bằng $$p$$).

*Lời giải.* Gọi $$V$$ và $$E$$ là tập các đỉnh và các cạnh của $$G$$ tương ứng. Với mỗi đỉnh $$v$$ và cạnh $$e$$ ta đặt
$$a_{v,e} = \begin{cases} 1, & \text{nếu } v \in e \\ 0, & \text{nếu } v \notin e. \end{cases}$$
Mỗi một cạnh $$e$$ ta cho tương ứng với biến $$x_e \in \mathbb{F}_p$$. Với mỗi đỉnh $$v \in V$$ ta xét đa thức tuyến tính
$$f_v = \sum_{e \in E} a_{v,e} x_e.$$
Giả thiết bậc trung bình các đỉnh của $$G$$ không nhỏ hơn $$2p - 2$$ tương đương với bất đẳng thức $$\lvert E\rvert > (p - 1)\lvert V\rvert$$, do đó số các biến số $$x_e$$ (bằng $$\lvert E\rvert$$) thỏa mãn đánh giá
$$\lvert E\rvert > (p - 1)\lvert V\rvert = (p - 1) \times [\text{số các đa thức tuyến tính } f_v].$$
Từ đó ta có thể áp dụng định lý 2 cho $$n = \lvert E\rvert$$ và $$S_1 = \dots = S_n = \{0, 1\}$$. Thu được điều sau đây: mỗi biến số $$x_e$$ có thể cho tương ứng $$0$$ hoặc $$1$$ sao cho không phải tất cả các phần tử đều bằng $$0$$ và với mỗi một đỉnh, số số $$1$$ được cho tương ứng với các cạnh có đầu mút là đỉnh đó là bội của $$p$$. Vì mỗi bậc không vượt quá $$2p - 1$$, các cạnh được cho tương ứng với $$1$$ sẽ tạo thành đồ thị con có bậc các đỉnh đều bằng $$p$$.

Chúng ta sẽ kết thúc câu chuyện bằng một ứng dụng tuyệt vời sau: một chứng minh ngắn và sơ cấp cho giả thuyết Erdős–Heilbronn, vốn là vấn đề mở suốt 30 năm. Năm 1994, đã tìm được một chứng minh rất phức tạp và sau hai năm là chứng minh được trình bày dưới đây. Xin chú ý với độc giả về sự giống nhau của giả thuyết này với định lý Cauchy–Davenport.

**Bài toán 6 (Giả thuyết Erdős–Heilbronn).** Cho $$p$$ là số nguyên tố. Với $$A \subseteq \mathbb{Z}_p$$, ta định nghĩa $$A \odot A$$ là tập hợp tất cả các số dư khi chia cho $$p$$ của các tổng dạng $$a + b$$ với $$a, b \in A$$ và $$a \neq b$$. Chứng minh rằng
$$\lvert A \odot A\rvert \ge \min\{p, 2\lvert A\rvert - 3\}.$$

*Lời giải.* Giả sử $$\lvert A\rvert = k$$ và $$m = 2k - 4$$. Ta chọn phần tử $$a$$ bất kỳ thuộc $$A$$ và đặt $$B = A \setminus \{a\}$$. Dễ dàng kiểm tra được rằng $$A \odot B \subseteq A \odot A$$ và $$m = \lvert A\rvert + \lvert B\rvert - 3$$. Ta cần chứng minh rằng $$\lvert A \odot A\rvert \ge \min\{p, m + 1\}$$.

*Trường hợp 1.* $$m + 1 \ge p$$ (tức là $$k \ge (p + 3)/2$$). Ta chứng minh trong trường hợp này $$A \odot A = \mathbb{Z}_p$$. Xét một phần tử $$x$$ bất kỳ thuộc $$\mathbb{Z}_p$$. Chia các phần tử của $$\mathbb{Z}_p$$ ra thành các cặp có tổng trong $$\mathbb{Z}_p$$ bằng $$x$$. Ta thu được $$(p - 1)/2$$ cặp, và trong đó có một phần tử sẽ đi cặp với chính nó. Theo nguyên lý Dirichlet tập hợp $$A$$ chứa hai phần tử phân biệt của cùng một cặp, từ đó $$x \in A \odot A$$, là điều phải chứng minh.

*Trường hợp 2.* $$m + 1 < p$$. Ta chứng minh rằng trong trường hợp này $$\lvert A \odot A\rvert \ge m + 1$$. Giả sử ngược lại. Khi đó tồn tại tập con $$C$$ của $$\mathbb{Z}_p$$ sao cho $$\lvert C\rvert = m$$ và $$A \odot B \subseteq C$$.

Xét đa thức
$$f(x, y) = (x - y) \prod_{c \in C} (x + y - c)$$
trên $$\mathbb{F}_p[x, y]$$. Đa thức này có bậc $$m + 1 = (k - 1) + (k - 2)$$, trong đó hệ số của $$x^{k-1} y^{k-2}$$ bằng $$C_{2k-4}^{k-2} - C_{2k-4}^{k-1} \neq 0$$ trong $$\mathbb{Z}_p$$ (hãy chứng minh điều này!), bởi vì $$2k - 4 = m < p$$. Vì $$\lvert A\rvert = k > k - 1$$ và $$\lvert B\rvert = k - 1 > k - 2$$ nên áp dụng định lý không điểm tổ hợp, tồn tại $$x \in A$$, $$y \in B$$ sao cho $$f(x, y) \neq 0$$. Mâu thuẫn vì theo định nghĩa của $$f$$, $$f(a, b) = 0$$ với mọi $$a \in A$$, $$b \in B$$.

## Kết luận

Sự phong phú và phức tạp của các ví dụ đã trình bày nói trên nói lên tính hiệu quả của phương pháp Combinatorial Nullstellensatz, đã được thừa nhận là mang tính cách mạng trong lý thuyết số cộng tính. Phép chứng minh đẹp đẽ "như sách giáo khoa" của một kết quả nổi tiếng, như bài toán 6, đã minh chứng cho sự kiện là cách tiếp cận đa thức là một cách tiếp cận tự nhiên trong các bài toán dạng như vậy. Để so sánh, chứng minh ban đầu của Da Silva và Hamidon năm 1994 dài hơn một cách đáng kể và sử dụng các kết quả của đại số tuyến tính và lý thuyết biểu diễn các nhóm đối xứng.

## Bài tập

**Bài toán 7.** Cho $$p$$ là số nguyên tố và $$G$$ là đồ thị trong đó có không ít hơn $$2p - 1$$ đỉnh. Chứng minh rằng tồn tại một tập con $$U$$ khác rỗng các đỉnh của $$G$$, sao cho số các cạnh của $$G$$ có ít nhất một đầu mút thuộc $$U$$ chia hết cho $$p$$.

**Bài toán 8 (Alon).** Cho $$H_1, \dots, H_m$$ là họ các siêu mặt phẳng trong $$\mathbb{R}^n$$, phủ kín tất cả các đỉnh của hình lập phương đơn vị $$\{0, 1\}^n$$ ngoại trừ $$1$$ điểm. Chứng minh rằng $$m \ge n$$. (Siêu mặt phẳng trong $$\mathbb{R}^n$$ là tập hợp các điểm $$(x_1, \dots, x_n) \in \mathbb{R}^n$$, thỏa mãn phương trình dạng $$a_1 x_1 + \dots + a_n x_n = b$$.)

**Bài toán 9 (Giả thuyết Snevily, được chứng minh bởi Alon).** Cho $$p \ge 3$$ là số nguyên tố và giả sử $$A = \{a_1, \dots, a_k\} \subseteq \mathbb{Z}_p$$ và $$B = \{b_1, \dots, b_k\} \subseteq \mathbb{Z}_p$$ là các tập con $$k$$ phần tử của tập hợp các số dư khi chia cho $$p$$ (các phần tử trong mỗi tập hợp $$A$$ và $$B$$ phân biệt). Chứng minh rằng tồn tại hoán vị $$(s_1, \dots, s_k)$$ của tập hợp $$(1, \dots, k)$$ sao cho các phần tử $$a_i + b_{s_i} \in \mathbb{Z}_p$$, $$1 \le i \le k$$, đôi một khác nhau.
