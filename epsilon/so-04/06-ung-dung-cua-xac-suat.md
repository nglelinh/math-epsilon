---
layout: epsilon_article
issue_slug: "so-04"
slug: "06-ung-dung-cua-xac-suat"
section: "Tổ hợp"
title: "Ứng dụng của xác suất"
author: "Huỳnh Xuân Tín"
pages: "75–96"
year: 2015
lang: vi
permalink: /epsilon/so-04/ung-dung-cua-xac-suat/
---

**Huỳnh Xuân Tín** *(Trường THPT Chuyên Lương Văn Chánh, Phú Yên)*

## 1. Mở đầu
Các số Ramsey $$R(k, l)$$ được chỉ ra là luôn tồn tại với mọi $$k, l \in \mathbb{N}$$, nhưng chỉ rất ít trong các
số đó là được biết giá trị chính xác. Năm 1947, P. Erdős đã đưa ra một chứng minh cho cận dưới
của số Ramsey dạng đối xứng bằng một phương pháp mới lúc bấy giờ: phương pháp xác suất.
Bài toán như sau:

**Định lý 1.** Với mọi số nguyên dương $$k \ge 3$$, ta có $$R(k, k) > 2^{\frac{k}{2}}$$ .

*Chứng minh.* Đặt $$G = K_n$$, $$n \le 2^{\frac{k}{2}}$$ , và xét $$2$$–tô màu cạnh cho $$G$$ một cách ngẫu nhiên (mỗi cạnh được tô đỏ hoặc xanh ngẫu nhiên với xác suất $$\frac{1}{2}$$ ). Ta chứng minh tồn tại ít nhất một cách $$2$$–tô màu cho $$G$$ sao cho nó không chứa đồ thị con $$K_k$$ cùng màu. Gọi $$S$$ là một $$K_k$$-đồ thị con của $$G$$, đặt $$A_S$$ là biến cố chỉ $$S$$ có cùng màu cạnh. Chú ý rằng, một $$K_k$$-đồ thị con của $$G$$ có tất cả $$C_k^2$$ cạnh, mỗi cạnh có $$2$$ cách tô màu. Do đó

$$\mathbb{P}[A_S] = \frac{2}{2^{C_k^2}} = 2^{1 - C_k^2}.$$

Theo tính chất của xác suất và chú ý rằng đồ thị $$G$$ có tất cả $$C_n^k$$ đồ thị con $$K_k$$, nên

$$\mathbb{P}\left[\bigcup_S A_S\right] \le \sum_S \mathbb{P}[A_S] = C_n^k \cdot 2^{1 - C_k^2}.$$

Ta chứng minh $$C_n^k \cdot 2^{1 - C_k^2} < 1$$. Ta có

$$C_n^k = \frac{(n - k + 1)(n - k + 2)\cdots (n - 1)n}{k!} < \frac{n \cdot n \cdots n}{k!} = \frac{n^k}{k!}. \qquad (1.1)$$

Suy ra

$$C_n^k \cdot 2^{1 - C_k^2} < \frac{n^k}{k!} \cdot 2^{1 - C_k^2}.$$

Vì $$n \le 2^{\frac{k}{2}}$$; $$2^{1 - C_k^2} = 2 \cdot 2^{-\frac{(k-1)k}{2}} = \frac{2^{1 + \frac{k}{2}}}{2^{\frac{k^2}{2}}}$$, nên ta có

$$\frac{n^k}{k!} \cdot 2^{1 - C_k^2} \le 2 \cdot \frac{2^{\frac{k}{2}}}{k!}. \qquad (1.2)$$

Bằng quy nạp, ta chứng minh được $$2 \cdot \frac{2^{\frac{k}{2}}}{k!} < 1$$. Thật vậy,

Với $$k = 3$$, ta có $$2 \cdot \frac{2^{3/2}}{2 \cdot 3} < 1$$.

Giả sử bất đẳng thức đã đúng với $$k - 1$$, $$k > 3$$. Ta chứng minh bất đẳng thức đúng với $$k$$ vì

$$2 \cdot \frac{2^{\frac{k}{2}}}{k!} = 2 \cdot \frac{2^{\frac{k-1}{2}} \cdot 2^{\frac{1}{2}}}{(k-1)!k} < 2 \cdot \frac{2^{\frac{1}{2}}}{k} < \frac{3}{k} \le 1,$$

do đó

$$2 \cdot \frac{2^{\frac{k}{2}}}{k!} < 1, \quad \forall k \ge 3. \qquad (1.3)$$

Từ (1.1), (1.2), (1.3) suy ra $$C_n^k \cdot 2^{1 - C_k^2} < 1$$, $$\forall k \ge 3$$, bài toán được chứng minh. $$\square$$

Gần đây, phương pháp xác suất đã phát triển mạnh mẽ và trở thành một công cụ hữu hiệu để giải quyết các bài toán tổ hợp. Cơ sở của phương pháp xác suất có thể được diễn tả như sau: để chứng minh sự tồn tại của một cấu trúc tổ hợp thỏa tính chất nào đó, ta xây dựng một không gian xác suất thích hợp rồi chỉ ra rằng một phần tử với tính chất đã cho được chọn ngẫu nhiên trong không gian đó có xác suất dương. Trong tài liệu này, chúng tôi cũng đề cập đến một số ứng dụng của phương pháp xác suất trong tổ hợp, đặc biệt là chứng minh bài toán tồn tại. Nội dung chính là xem xét một số ứng dụng của phương pháp xác suất trong các bài toán tổ hợp và đồ thị theo hai hướng cơ bản: dựa vào định nghĩa xác suất và dựa vào tính chất của kỳ vọng. Ngoài các bài toán về tổ hợp và đồ thị, tác giả cũng đã đưa thêm các bài toán mà có thể ứng dụng phương pháp này trong các lĩnh vực khác.

## 2. Phép chứng minh sử dụng định nghĩa xác suất
Trước tiên ta cần mở rộng khái niệm đồ thị.
Một siêu đồ thị là một cặp $$H = (V, E)$$, ở đây $$V$$ là tập hữu hạn các phần tử được gọi là các
đỉnh và $$E$$ là họ các tập con của $$V$$ gọi là các cạnh. $$H$$ được gọi là $$n$$-siêu đồ thị đều nếu mỗi cạnh
của nó chứa đúng $$n$$ đỉnh. Ta nói rằng $$H$$ thỏa tính chất $$B$$ hoặc $$2$$-tô màu được nếu có một cách
$$2$$-tô màu cho các đỉnh trong $$V$$ sao cho không có cạnh nào cùng màu. Ký hiệu $$m(n)$$ là số cạnh
nhỏ nhất của một $$n$$-siêu đồ thị đều không có tính chất $$B$$. Ta đi xác định cận dưới cho $$m(n)$$.
**Định lý 2.** Mỗi $$n$$-siêu đồ thị đều với ít hơn $$2^{n-1}$$ cạnh có tính chất $$B$$. Do đó $$m(n) \ge 2^{n-1}$$ :
*Chứng minh.* Đặt $$H = (V, E)$$ là một $$n$$-siêu đồ thị đều với ít hơn $$2^{n-1}$$ cạnh. Tô màu ngẫu
nhiên cho $$V$$ bằng 2 màu (mỗi màu có xác suất được chọn là $$\frac{1}{2}$$ ). Với mỗi cạnh $$e \in E$$, đặt $$A_e$$ là
biến cố chỉ $$e$$ có cùng màu. Khi đó

$$\mathbb{P}[A_e] = \frac{2}{2^n} = 2^{1-n}.$$

Do đó, xác suất để có ít nhất một cạnh trong $$E$$ cùng màu là

$$\mathbb{P}\left[\bigcup_{e \in E} A_e\right] \le \sum_{e \in E} \mathbb{P}[A_e] < 1,$$

tức là $$1 - \mathbb{P}\left[\bigcup_{e \in E} A_e\right] > 0$$.

Điều này cho thấy rằng tồn tại một cách $$2$$–tô màu cho $$V$$ sao cho không có cạnh cùng màu. $$\square$$ Dưới đây là một số bài toán liên quan: **Bài 1.** Cho $$G = (V, E)$$ là đồ thị hai mảng $$n$$ đỉnh với một tập $$S(v)$$ chứa nhiều hơn $$\log_2 n$$ màu gắn $$v$$ới mỗi đỉnh $$v \in V$$. Chứng minh rằng có một cách tô màu thích hợp cho $$G$$ mà mỗi đỉnh v được tô một màu từ tập màu $$S(v)$$ của nó. *Lời giải.* Do $$G$$ là đồ thị hai mảng nên tập $$V$$ có thể phân hoạch thành hai tập rời S nhau $$V_1$$ và $$V_2$$

v2V

tất cả các màu có thể. Xét phân hoạch ngẫu nhiên $$S = S_1 \cup S_2$$ , trong đó mỗi màu được chọn ngẫu nhiên, độc lập cho vào $$S_1$$ hoặc $$S_2$$ với xác suất bằng nhau (và bằng $$\frac{1}{2}$$). Ta sẽ chứng minh tồn tại một phân hoạch của $$S$$ sao cho tất cả các đỉnh trong $$V_i$$, $$i = 1, 2$$, có thể được tô màu bằng các màu trong $$S_i$$, $$i = 1, 2$$. Lấy $$v \in V_i$$, $$i = 1, 2$$, khi đó xác suất để không có màu nào trong tập màu $$S(v)$$ nằm trong $$S_i$$ xác định bởi:

$$\mathbb{P}[S(v) \cap S_i = \varnothing] = \left(\frac{1}{2}\right)^{\lvert S(v) \rvert} < \frac{1}{n}, \quad (\text{do } \lvert S(v) \rvert > \log_2 n).$$

Vậy ta có

$$\mathbb{P}\left[\bigcup_{v \in V_i} \{S(v) \cap S_i = \varnothing\}\right] < \frac{\lvert V_i \rvert}{n},$$

do đó, xác suất để có ít nhất một đỉnh không thể được tô bằng một màu bất kì trong tập màu của đỉnh đó sẽ bị chặn bởi $$\frac{\lvert V_1 \rvert}{n} + \frac{\lvert V_2 \rvert}{n} = 1$$. P

h[

Vậy có một phân hoạch $$S = S_1 \cup S_2$$ sao cho tất cả các đỉnh trong $$V_i$$ có thể được tô bằng các màu trong $$S_i$$, $$i = 1, 2$$. $$\square$$ **Bài 2.** Cho $$m, n \in \mathbb{Z}$$ và $$n \ge m > 2{,}014 \log_2 n > 0$$. Khi đó, ta có thể tô màu mỗi cạnh của $$K_{n,n}$$ là đỏ hoặc xanh sao cho không có đồ thị con $$K_{m,m}$$ có cùng màu cạnh được tạo thành. *Lời giải.* Đồ thị $$K_{m,m}$$ có $$2m$$ đỉnh và $$m^2$$ cạnh, do đó số cách để $$2$$-tô màu cạnh cho đồ thị con 2 $$K_{m,m}$$ của đồ thị $$K_{n,n}$$ là $$2^{m^2}$$, và trong các cách tô màu đó chỉ có $$2$$ kết quả thuận lợi để được Km;m cùng màu. Suy ra, xác suất để được Km;m cùng màu cạnh là

$$\frac{2}{2^{m^2}} = 2^{1-m^2}.$$

Đồ thị $$K_{n,n}$$ có $$(C_n^m)^2$$ đồ thị con $$K_{m,m}$$, mỗi đồ thị con $$K_{m,m}$$ có khả năng cùng màu cạnh như nhau. Do đó, xác suất để có ít nhất một đồ thị con Km;m cùng màu luôn nhỏ hơn hoặc bằng $$(C_n^m)^2 \cdot 2^{1-m^2}$$.

Do đó để chứng minh yêu cầu của bài toán, ta chỉ cần chứng minh

$$(C_n^m)^2 \cdot 2^{1-m^2} < 1.$$

Vì $$m > 2{,}014 \log_2 n > 2$$, nên ta có

$$2(C_n^m)^2 = 2\left[\frac{(n - m + 1)(n - m + 2)\cdots (n - 1)n}{m!}\right]^2 < n^{2m}.$$

Vì $$m > 2{,}014 \log_2 n > 2 \log_2 n$$, nên suy ra $$n^{2m} < \left(2^{\frac{m}{2}}\right)^{2m}$$.

Từ $$2$$ điều trên, suy ra $$2(C_n^m)^2 < n^{2m} < \left(2^{\frac{m}{2}}\right)^{2m} = 2^{m^2}$$.

Bản chất của số $$2{,}014$$ trong điều kiện $$m > 2{,}014 \log_2 n$$ đó là nó lớn hơn $$2$$. Bởi vậy, bất kì số $$2 + \varepsilon$$, với $$\varepsilon > 0$$ nào đó đều có thể được. $$\square$$

**Bài 3.** (Định lý Erdős - Ko - Rado) Nếu $$\lvert X \rvert = n$$, $$n \ge 2k$$ và $$\mathcal{F}$$ là họ giao nhau các $$k$$-tập con của $$X$$, tức là $$\forall A, B \in \mathcal{F}, A \cap B \ne \varnothing$$, thì ta có

$$\lvert \mathcal{F} \rvert \le C_{n-1}^{k-1}.$$

*Chứng minh.* Ta cần bổ đề sau: **Bổ đề 1.** Xét $$X = \{0, 1, \dots, n - 1\}$$, và với $$0 \le s < n$$, ta định nghĩa $$A_s = \{s, s + 1, \dots, s + k - 1\} \subseteq X$$ với phép cộ$$n$$g modulo n. Khi đó, với $$n \ge 2k$$, thì bất kì họ giao nhau $$\mathcal{F}$$ các k-tập con của $$X$$ đều chứa nhiều nhất $$k$$ tập $$A_s$$. Thật vậy, Nếu $$A_i \in \mathcal{F}$$, thì bất kì tập $$A_s \in \mathcal{F}$$ nào đó khác $$A_i$$ phải là $$1$$ trong số các tập $$A_{i-k+1}, \dots, A_{i-1}$$ hoặc $$A_{i+1}, \dots, A_{i+k-1}$$. Có $$2k - 2$$ tập như thế, các tập này có thể được chia thành $$(k - 1)$$ cặp có dạng $$(A_s, A_{s+k})$$. Vì $$n \ge 2k$$, $$A_s \cap A_{s+k} = \varnothing$$ và chỉ có một tập trong mỗi cặp là có thể xuất hiện trong $$\mathcal{F}$$, nên ta có điều phải chứng minh. Tiếp theo, giả sử $$X = \{0, 1, \dots, n - 1\}$$ hoán vị $$\sigma : X \to X$$ , ta định nghĩa

$$\sigma(A_s) = \{\sigma(s), \sigma(s+1), \dots, \sigma(s+k-1)\},$$

với phép cộng modulo$$n$$. Các tập $$\sigma(A_s)$$ chính là các tập nói trong bổ đề $$1$$ với các phầ$$n$$ tử được gán nhãn lại bởi hoán vị $$\sigma$$, do đó, theo bổ đề trên thì có nhiều nhất $$k$$ trong số n tập này nằm

$$\mathbb{P}[\sigma(A_s) \in \mathcal{F}] \le \frac{k}{n}.$$

Nhưng việc chọn $$\sigma(A_s)$$ này tương đương với việc chọn ngẫu nhiên một $$k$$-tập con của $$X$$. Bởi vậy

$$\mathbb{P}[\sigma(A_s) \in \mathcal{F}] = \frac{\lvert \mathcal{F} \rvert}{C_n^k},$$

và $$\lvert \mathcal{F} \rvert = C_n^k \cdot \mathbb{P}[\sigma(A_s) \in \mathcal{F}] \le C_n^k \cdot \frac{k}{n} = C_{n-1}^{k-1}$$. $$\square$$ **Bài 4.** Cho $$A_1, A_2, \dots, A_n$$ và $$B_1, B_2, \dots, B_n$$ là các tập con phân biệt của $$\mathbb{N}$$ sao cho - $$\lvert A_i \rvert = k$$ và $$\lvert B_i \rvert = l$$, $$\forall 1 \le i \le n$$, - với mỗi $$i$$, $$A_i \cap B_i = \varnothing$$, và - với mỗi $$i \ne j$$, $$A_i \cap B_j \ne \varnothing$$. Chứng minh rằng $$n \le C_{k+l}^k$$.

: *Lời giải.* Đặt $$X = \bigcup_{i=1}^n (A_i \cup B_i)$$ và xét một cách sắp thứ tự các thành phần trong $$X$$ một cách ngẫu nhiên (có tất cả $$\lvert X \rvert!$$ cách sắp thứ tự có xác suất như nhau). Đặt $$U_i$$ là biến cố chỉ mỗi phần tử của $$A_i$$ đứng trước mỗi phần tử của $$B_i$$. Ta có

$$\mathbb{P}[U_i] = \frac{C_{\lvert X \rvert}^{k+l} \cdot k! \cdot l! \cdot (\lvert X \rvert - k - l)!}{\lvert X \rvert!} = \frac{1}{C_{k+l}^k}, \quad 1 \le i \le k.$$

Ta cần chú ý rằng $$U_i$$ và $$U_j$$ không xảy ra đồng thời với $$i \ne j$$. Thật vậy, giả sử $$U_i$$ và $$U_j$$ xảy ra đồng thời. Không mất tính tổng quát ta giả sử phần tử cuối cùng của $$A_i$$ không đứng sau phần tử cuối cùng của $$A_j$$. Nhưng trong trường hợp này, tất cả các phần tử của $$A_i$$ đều đứng trước tất Vậy ta có $$1 \ge \mathbb{P}\left[\bigcup_{i=1}^n U_i\right] = \sum_{i=1}^n \mathbb{P}[U_i] = \frac{n}{C_{k+l}^k}$$. $$\square$$

**Bài 5.** Cho $$A_1, A_2, \dots, A_n$$ và $$B_1, B_2, \dots, B_n$$ là các tập con phân biệt của $$\mathbb{N}$$ sao cho - $$\lvert A_i \rvert = r$$ và $$\lvert B_i \rvert = s$$, $$\forall 1 \le i \le n$$, - với mỗi $$i$$, $$A_i \cap B_i = \varnothing$$, và - với mỗi $$i \ne j$$, $$(A_i \cap B_j) \cup (A_j \cap B_i) \ne \varnothing$$. Chứng minh rằng $$n \le \frac{(r+s)^{r+s}}{r^r \cdot s^s}$$.

*Lời giải.* Đặt $$X = \bigcup_{i=1}^n (A_i \cup B_i)$$. Định nghĩa $$p = \frac{r}{r+s}$$, và xét một đồng xu có một mặt là $$A$$, một mặt là $$B$$ với xác suất xuất hiện mặt $$A$$ là $$p$$.

Với mỗi phần tử trong$$X$$, ta tung đồng xu một cách độc lập, điều này xác định một ánh xạ $$f : X \to \{A, B\}$$. Định nghĩa $$E_i$$ là biến cố xảy ra khi tất cả các phần tử $$x \in A_i$$ có $$f(x) = A$$ và tất cả các phần tử $$y \in B_i$$ có $$f(y) = B$$. Ta có

$$\mathbb{P}[E_i] = p^r \cdot (1 - p)^s, \quad 1 \le i \le n.$$

Chú ý rằng $$E_i$$ và $$E_j$$ không xảy ra đồng thời nếu i j , vì nếu ngược lại, thì sẽ có phần tử thuộc hoặc $$A_i \cap B_j$$, hoặc $$A_j \cap B_i$$, và nó không thể là $$A$$ cũng không thể là $$B$$, mâu thuẫn. Do

$$\sum_{i=1}^n \mathbb{P}[E_i] = n \cdot p^r(1 - p)^s.$$

Suy ra

$$1 \ge \mathbb{P}\left[\bigcup_{i=1}^n E_i\right] = \sum_{i=1}^n \mathbb{P}[E_i] = n \cdot p^r(1 - p)^s,$$

hay $$n \le p^r \cdot (1 - p)^s = \frac{(s+r)^{s+r}}{r^r \cdot s^s}$$. $$\square$$

**Bài 6.** Chứng minh rằng có một hằng số $$c > 0$$ với tính chất như sau. Cho $$A$$ là ma trận $$n \times n$$ có các phần tử đôi một khác nhau, thì có một hoán vị của các dòng p của $$A$$ sao cho không có cột nào trong ma trận hoán vị chứa một dãy con tăng độ dài ít nhất c n. *Lời giải.* Ta cần chứng minh hai bổ đề sau: **Bổ đề 2.** Với mọi số $$n$$ nguyên dương lớn hơn 1 thì

$$n! > \left(\frac{n}{e}\right)^n$$

*Chứng minh.* Bằng quy nạp, ta có

$$\begin{aligned}(n+1)! &= n!(n+1) > \left(\frac{n}{e}\right)^n \cdot (n+1) = \left(\frac{n+1}{e}\right)^{n+1} \cdot \left(\frac{n}{n+1}\right)^n \cdot e \\ &= \left(\frac{n+1}{e}\right)^{n+1} \cdot \frac{1}{\left(1 + \frac{1}{n}\right)^n} \cdot e > \left(\frac{n+1}{e}\right)^{n+1} \quad \left(\text{do } e^{\frac{1}{n}} > 1 + \frac{1}{n}.\right)\end{aligned}$$ $$\square$$

**Bổ đề 3.** *Với $$n$$ là số nguyên dương và $$n \ge k$$, ta có $$C_n^k < \left(\frac{en}{k}\right)^k$$.*

*Chứng minh.* $$C_n^k = \frac{n(n-1)\cdots(n-k+1)}{k!} < \frac{n^k}{\left(\frac{k}{e}\right)^k} = \left(\frac{ne}{k}\right)^k$$. $$\square$$

Trở lại bài toán, Xét hoán vị ngẫu nhiên các dòng của $$A$$. Cố định $$c > 0$$ (sẽ được giới hạn sau), p và ký hiệu $$\mathcal{E}_i$$ là $$\sqrt{n}$$ trong cột $$i$$. Hiển $$\frac{1}{(c\sqrt{n})!}$$, ta có

$$\mathbb{P}[\mathcal{E}_i] \le \frac{1}{(c\sqrt{n})!} \cdot C_n^{c\sqrt{n}}.$$

$$\left(c\sqrt{n}\right)! > n^{\frac{1}{4}} \cdot \left(\frac{c\sqrt{n}}{e}\right)^{c\sqrt{n}},$$

$$C_n^{c\sqrt{n}} < \left(\frac{en}{c\sqrt{n}}\right)^{c\sqrt{n}} = \left(\frac{e\sqrt{n}}{c}\right)^{c\sqrt{n}},$$

suy ra

$$\mathbb{P}[\mathcal{E}_i] \le \frac{1}{(c\sqrt{n})!} \cdot C_n^{c\sqrt{n}} < \left(\frac{e}{c}\right)^{2c\sqrt{n}} \cdot n^{-1/4}.$$

Do đó

$$\mathbb{P}\left[\bigcup_i \mathcal{E}_i\right] \le \sum_i \mathbb{P}[\mathcal{E}_i] < \left(\frac{e}{c}\right)^{2c\sqrt{n}} \cdot n^{\frac{3}{4}}.$$

Theo giả thiết bài toán, tức luôn có một hoán vị của các dòng pcủa $$A$$ sao cho không có cột nào

$$\mathbb{P}\left[\bigcup_i \mathcal{E}_i\right] < 1.$$

Vậy ta chỉ cần chọn $$c > e$$ đủ lớn, suy ra điều cần chứng minh. $$\square$$ **Bài 7.** Chứng minh rằng giữa $$2^{100}$$ người, không nhất thiết phải có $$200$$ người đôi một quen nhau hoặc 200 người đôi một không quen nhau. *Lời giải.* Ta sẽ cho một cặp hai người bất kì quen nhau hoặc đôi một không quen nhau bằng cách tung một đồng xu đối xứng. Trong một nhóm gồm $$200$$ người, xác suất để họ đôi một quen

$$C_{2^{100}}^{200}$$ cách chọn ra $$200$$ người, xác suất tồn tại $$200$$ người đôi một quen nhau hoặc đôi một
không quen nhau nhiều nhất băng:

$$C_{2^{100}}^{200} \cdot 2^{-19899} < \frac{(2^{100})^{200}}{200!} \cdot 2^{-19899} = \frac{2^{101}}{200!} < 1.$$

$$200$$!

Từ đây suy ra xác suất không tồn tại 200 người đôi một quen nhau hoặc đôi một không quen nhau lớn hơn 0. Nói cách khác, không nhất thiết phải có 200 người đôi một quen nhau hoặc đôi $$\square$$ một không quen nhau. Bài toán được chứng minh. Ta thấy ở đây phương pháp tổng quát để xây dựng ví dụ ngẫu nhiên: Nếu xác suất của tồn tại ví dụ ta cần là dương thì tồn tại ví dụ đó. **Bài 8.** Trong mỗi ô của bảng $$100 \times 100$$, ta viết một trong các số nguyên $$1, 2, \dots, 5000$$. Hơn nữa, mỗi một số nguyên trong bảng xuất hiện đúng hai lần. Chứng minh ta có thể chọn được 100 ô của bảng thỏa mãn ba điều kiện sau: 1. Mỗi một hàng được chọn đúng một ô. 2. Mỗi một cột được chọn đúng một ô. 3. Các số trong các ô được chọn đôi một khác nhau. *Lời giải.* Chọn hoán vị ngẫu nhiên $$a_1, \dots, a_{100}$$ của $$\{1, \dots, 100\}$$ và chọn ô thứ $$a_i$$ trong hàng thứ$$i$$. Cách chọn như vậy thõa mãn (1) và (2). Với mỗi $$j = 1, \dots, 5000$$, xác suất để chọn được hai ô có cùng số $$j$$ là $$0$$ nếu hai ô này cùng hàng hoặc cùng cột và là $$\frac{1}{100} \cdot \frac{1}{99}$$ trong trường hợp

ngược lại. Do đó xác suất để cách chọn này thỏa mãn (3) ít nhất là:

$$1 - 5000 \cdot \frac{1}{100 \cdot 99} > 0$$

và ta có điều phải chứng minh. $$\square$$ Tiếp theo ta dùng tính chất của xác suất để giải toán **Bài 9.** Cho $$p, q$$ là các số thực dương sao cho $$p + q = 1$$. Chứng minh rằng:

$$p + pq + pq^2 + pq^3 + \cdots = 1.$$

*Lời giải.* Xét thí nghiệm tung đồng xu với xác suất ra mặt ngửa là $$p$$ và mặt sấp là $$q$$. Ta thực hiện cho đến khi ra được mặt ngửa. Gọi $$X$$ là số lần tung, khi đó: $$P(X = n) = pq^{n-1}$$. Vế trái của đẳng thức bằng $$P(X = 1) + P(X = 2) + \cdots + P(X = n) + \cdots$$ và dĩ nhiên bằng 1: $$\square$$ **Bài 10.** (IMO Shortlist 2006) Cho $$S$$ là tập hữu hạn các điểm trên mặt phẳng sao cho không có ba điểm nào thẳng hàng. Với mỗi đa giác lồi $$P$$ với các điểm thuộc $$S$$, gọi $$a(P)$$ là số các điểm của $$P$$ và $$b(P)$$ là số các điểm của $$S$$ nằm ngoài $$P$$ . Chứng minh rằng với mọi số thực $$x$$, ta có đẳng thức:

$$\sum_P x^{a(P)}(1 - x)^{b(P)} = 1$$

Trong đó tổng được tính theo tất cả các đa giác lồi có đỉnh thuộc $$S$$ và quy ước đoạn thẳng, một điểm và tập rỗng được coi là đa giác lồi với $$2, 1, 0$$ đỉnh tương ứng). *Lời giải.* Ta tô màu một cách ngẫu nhiên các điểm bằng màu đen và màu trắng, trong đó các điểm được tô màu đen với xác suất x. Với mỗi đa giác lồi $$P$$ , gọi $$EP$$ là biến cố tất cả các đỉnh nằm treenchu vi của $$P$$ có màu đen và tất cả các đỉnh nằm ngoài $$P$$ có màu trắng. Các biến cố này đôi một xung khắc nhau, như thế vế trái là xác suất của sự kiện chắn chắn xảy ra: ta chỉ cần xét bao lồi của tất cả các điểm màu đen. $$\square$$ Để tính xác suất của một biến cố theo định nghĩa cổ điển ta thường phải giải quyết hai bài toán tổ hợp: tính số kết quả thuận lợi và tính số các kết quả có thể. Thông thường bài toán sau đơn giản hơn bài toán trước. Và chính điều này tạo ra một ứng dụng thú vị của xác suất: Nếu ta tính được số các kết quả có thể và xác suất thì sẽ tính đượ số kết quả thuận lợi. **Bài 11.** Trong số cách chọn ra ba đỉnh của hình lập phương đơn vị, có bao nhiêu cách chọn thỏa mãn điều kiện ba đỉnh được chọn là ba đỉnh của một tam giác đều. *Lời giải.* Ta lần lượt chọn các đỉnh: Đỉnh đầu tiên có thể là một đỉnh tùy ý. Với đỉnh Với đỉnh thứ hai, khi đỉnh thứ nhất đã được chọn thì ta có thể chọn một trong ba đỉnh có khoảng cách $$\sqrt{2}$$ đến đỉnh ban đầu. Xác suất thành công là $$\frac{3}{7}$$.

Ở lượt cuối cùng, xác suất thành công là $$\frac{2}{6}$$.

Như vậy xác suất để ba đỉnh được chọn là ba đỉnh của một tam giác đều sẽ là $$\frac{1}{7}$$. Vì số cách chọn ba đỉnh từ $$8$$ đỉnh là $$C_8^3$$ nên số cách chọn thỏa mãn điều kiện $$3$$ đỉnh được chọn là đỉnh của một tam giác đều sẽ bằng $$\frac{1}{7} C_8^3$$. $$\square$$

**Bài 12.** Trong một kì thi có $$n$$ môn thi, trong đó có đề tiếng Pháp và đề tiếng Anh. Thí sinh có thể thi bao nhiêu môn tùy ý, nhưng thí sinh chỉ có thể chọn một trong hai ngôn ngữ cho mỗi môn thi. Với hai môn thi bất kỳ, tồn tại một thí sinh thi hai môn này bằng các ngôn ngữ khác nhau. Nếu mỗi một môn có nhiều nhất 10 thí sinh dự thi. Chứng minh rằng $$n \le 1024$$. *Lời giải.* Ta gán ngẫu nhiên cho các thí sinh là "người Pháp" hoặc "người Anh". Gọi $$E_j$$ là biến cố "mọi thí sinh thi môn$$j$$" đều thi bằng đề đúng với quốc tích mình được gán". Vì có nhiều nhất $$10$$ thí sinh ở mỗi môn thi, ta có xác suất

$$P(E_j) \ge 2^{-10} = \frac{1}{1024}.$$

Vì với môn thi bất kì, tồn tại một thi sinh thi hai môn này bằng hai ngôn ngữ khác nhau, nên không có hai $$E_j$$ nào có thể xảy ra đồng thời. Từ đây suy ra

$$P(\text{ít nhất một trong các } E_j \text{ xảy ra}) = P(E_1) + \cdots + P(E_n) \ge \frac{n}{1024}.$$

Nhưng vì xác suất của một biến cố bất kì không vượt quá $$1$$ nên từ đây ta suy ra $$1 \ge \frac{n}{1024}$$ hay $$n \le 1024$$. $$\square$$

## 3. Phép chứng minh tồn tại sử dụng kỳ vọng
Một điều hiển nhiên rằng giá trị trung bình của một tập các số không bao giờ vượt quá số lớn
nhất trong tập này. Điều này cũng đúng cho kỳ vọng.
**Định lý 3.** Cho $$X : \Omega \to \mathbb{R}$$ là một biến ngẫu nhiên sao cho tập hợp $$S = \{X(u) / u \in \Omega\}$$ là
hữu hạn, và đặt $$j$$ là phần tử lớn nhất của$$S$$. Khi đó ta có $$j \ge \mathbb{E}[X]$$.
*Chứng minh.*
$$\mathbb{E}[X] = \sum_{i \in S} i \cdot \mathbb{P}[X = i] \le j \cdot \sum_{i \in S} \mathbb{P}[X = i] = j$$. Sau đây sẽ là một số ứng dụng của định lý

trên trong việc giải quyết các bài toán tồn tại. $$\square$$ **Bài 13.** *(Szele 1943)* Chứng minh rằng có một đồ thị đầy đủ có hướng $$n$$ đỉnh chứa ít nhất $$\frac{n!}{2^{n-1}}$$ đường Hamilton. Kết luận gì về số vòng Hamilton?

*Lời giải.* Lấy một đồ thị đầy đủ $$K_n$$ và định hướng mỗi cạnh của nó một cách ngẫu nhiên để được một đồ thị đầy đủ có hướng $$T$$. Nếu $$p$$ là một xích Hamilton trong $$K_n$$, thì đặt $$X_p(T) = 1$$ nếu $$p$$ trở thành một đường Hamilton trong $$T$$ và đặt $$X_p(T) = 0$$ nếu ngược lại. Vì $$p$$ có $$n - 1$$ cạnh, nên

$$\mathbb{E}[X_p] = \frac{1}{2^{n-1}}.$$

Đặt $$X = \sum_p X_p$$, $$p$$ chạy khắp $$n!$$ xích Hamilton trong $$K_n$$, thì $$X$$ chính là số đường Hamilton

trong $$T$$. Theo định lý về tính chất của kỳ vọng ta có

$$\mathbb{E}[X] = n! \cdot \mathbb{E}[X_p] = \frac{n!}{2^{n-1}},$$

và áp dụng định lý $$3$$ ta có điều phải chứng minh. Với vòng Hamilto$$n$$ thì chỉ khác với đường với ít nhất $$\frac{n!}{2^n}$$ vòng Hamilton. $$\square$$

**Bài 14.** Cho $$G$$ là một đồ thị đơn với tập đỉnh $$[n]$$, và có $$m$$ cạnh. Khi đó $$G$$ chứa một đồ thị con $$2$$ mảng với ít nhất $$\frac{m}{2}$$ cạnh. *Lời giải.* Đặt $$G = (V, E)$$, và chọn ngẫu nhiên một tập con $$T \subseteq V$$ (ở đây, các biến cố $$x \in T$$ là độc lập lẫn nhau với xác suất $$\frac{1}{2}$$ ). Với một cạnh $$e$$ cho trước, gọi $$X_e$$ là biến chỉ của biến cố có đúng một đỉnh của cạnh $$e$$ nằm trong $$T$$. Khi đó

$$\mathbb{E}[X_e] = \frac{1}{2}.$$

Nếu ký hiệu $$X$$ là số cạnh có đúng một đỉnh nằm trong $$T$$, thì

$$\mathbb{E}[X] = \sum_{e \in E} \mathbb{E}[X_e] = \frac{m}{2}.$$

Vậy với bất kì $$T \subseteq V$$, tồn tại ít nhất $$\frac{m}{2}$$ cạnh có một đỉnh trong $$T$$ và một đỉnh trong $$V \setminus T$$, tạo thành một đồ thị hai mảng. $$\square$$

Bà$$i$$ 15. Cho $$L = (L_1, L_2, \dots, L_k)$$ gồm các bộ ba thứ tự $$L_i = (a_i, b_i, c_i)$$ sao cho với i bất kì, các số $$a_i, b_i, c_i$$ là các phần tử khác nhau của $$[n]$$. Tuy nh$$i$$ên, các ký hiệu đó với các chỉ số i và $$j$$ khác nhau có thể ký hiệu cho cùng một số. Đặt $$p = p_1 p_2 \dots p_n$$ là một $$n$$-hoán vị. Ta nói rằng $$p$$ thỏa mãn $$L_i$$ nếu phần tử $$b_i$$ ở giữa $$a_i$$ và $$c_i$$ trong $$p$$ (không quan tâm đến thứ tự của $$3$$ phần tử này trong $$p$$ là $$a_i b_i c_i$$ hay $$c_i b_i a_i$$). Chứng minh rằng tồn tại một $$n$$-hoán vị $$p$$ thỏa mãn ít nhất $$\frac{1}{3}$$ của tất cả $$L_i$$ trong một $$L$$ cho trước. *Lời giải.* Đặt $$Y_i$$ là biến chỉ của biến cố một $$n$$-hoán vị $$p$$ được chọn ngẫu nhiên thỏa mãn $$L_i$$. Rõ ràng $$\mathbb{P}[Y_i = 1] = \frac{1}{3}$$, do đó

$$\mathbb{E}[Y_i] = 1 \cdot \frac{1}{3} + 0 \cdot \frac{2}{3} = \frac{1}{3}.$$

Nếu đặt $$Y = Y_1 + Y_2 + \cdots + Y_k$$ thì $$Y$$ chính là số $$L_i$$ trong $$L$$ được thỏa mãn bởi hoán vị $$p$$. Theo định lý về tính chất của kỳ vọng ta có

$$\mathbb{E}[Y] = \sum_{i=1}^k \mathbb{E}[Y_i] = k \cdot \mathbb{E}[Y_1] = \frac{k}{3}.$$

Áp dụng định lý trong mục 1, ta được điều phải chứng minh. $$\square$$ **Bài 16.** Cho đồ thị $$G = (V, E)$$. Một tập $$U \subseteq V$$ được gọi là độc lập trong $$G$$ nếu không tồn tại cạnh trong$$U$$. Chứng minh: nếu $$G$$ cóP$$n$$ đỉnh và ký hiệu $$d_v$$ là bậc của đỉnh $$v$$, $$v \in V$$, thì $$G$$ có một tập độc lập có lực lượng ít nhất $$\sum_v \frac{1}{d_v + 1}$$. Hơn nữa, nếu $$G$$ có $$e$$ cạnh thì $$G$$ có một tập độc lập có lực lượng ít nhất $$\frac{n^2}{2e + n}$$.

*Lời giải.* Xét một thứ tự ngẫu nhiên của các phần tử của $$V$$. Chú ý rằng với mỗi $$v \in V$$, thì tập chứa $$v$$ và tất cả các đỉnh kề với nó có lực lượng $$d_v + 1$$. Do đó

$$\mathbb{P}[v \text{ đứng trước tất cả các đỉnh kề với nó trong thứ tự trên}] = \frac{1}{d_v + 1}.$$

Nếu gọi $$S$$ là tập tất cả các đỉnh $$v$$ sao cho $$v$$ đứng trước tất cả các đỉnh kề của nó trong thứ tự trên, thì rõ ràng $$S$$ là độc lập, và

$$\mathbb{E}[\lvert S \rvert] = \sum_{v \in V} \frac{1}{d_v + 1},$$

do đó tồn tại ít nhất một tập độc lập có lực lượng ít nhất $$\sum_{v \in V} \frac{1}{d_v + 1}$$.

Trường hợp $$G$$ có $$e$$ cạnh. Ta chú ý rằng $$\sum_v d_v = 2e$$, nên

$$\sum_v (d_v + 1) = 2e + n,$$

và áp dụng tính lồi của hàm $$f(x) = \frac{1}{x}$$ trên $$(0, +\infty)$$, ta suy ra

$$\sum_v \frac{1}{d_v + 1} \ge \sum_v \frac{1}{(2e + n)/n} = \frac{n^2}{2e + n}.$$

Bài toán được chứng minh. $$\square$$ **Bài 17.** (Iran Team Selection Test 2008/6) Giả sử $$799$$ đối thủ tham gia vào một giải đấu, trong đó mỗi cặp đối thủ thi đấu với nhau đúng một lần. Chứng minh rằng tồn tại $$2$$ tập rời nhau $$A$$ và $$B$$ gồm $$7$$ đối thủ sao cho mỗi đối thủ trong $$A$$ đều thắng mỗi đối thủ trong $$B$$. *Lời giải.* Giải đấu này có thể diễn tả bằng một đồ thị đầy đủ có hướng $$G$$ có tập đỉnh $$E$$ gồm $$799$$ điểm (trong mặt phẳng hoặc trong không gian) tương ứng với $$799$$ đối thủ, hai đỉnh $$x, y$$ bất kì được nối với nhau bằng một cung từ $$x$$ đến $$y$$ nếu đối thủ $$x$$ thắng đối thủ $$y$$. Gọi $$A$$ là $$7$$-tập con của $$E$$ được chọn ngẫu nhiên. Đặt $$X$$ là số đỉnh có cung đi vào từ các đỉnh trong $$A$$. Ta chứng minh $$\mathbb{E}[X] \ge 7$$. Gọ$$i$$ $$X_i$$ là biến chỉ của biến cố đỉnh i có cung đi vào từ các đỉnh trong $$A$$, suy ra

$$\mathbb{E}[X_i] = \frac{C_{d_i^-}^7}{C_{799}^7}.$$

Theo tính tuyến tính của kỳ vọng, ta có

$$\mathbb{E}[X] = \sum_{i=1}^{799} \mathbb{E}[X_i] = \sum_i \frac{C_{d_i^-}^7}{C_{799}^7}.$$

Mà

$$\sum_i d_i^- = C_{799}^2 = \frac{798 \cdot 799}{2} = 399 \cdot 799,$$

điều này nghĩa là bậc vào trung bình của một đỉnh $$i$$ bất kì đúng bằng $$399$$, và áp dụng tính lồi của hàm $$f(x) = C_x^k$$ trên $$[k, +\infty)$$, ta được:

$$\mathbb{E}[X] = \sum_i \frac{C_{d_i^-}^7}{C_{799}^7} \ge 799 \cdot \frac{C_{399}^7}{C_{799}^7} \approx 6{,}025.$$

Vì $$X$$ là một số nguyên nên ta có điều phải chứng minh. $$\square$$ **Bài 18.** Trong một giải cờ vua có $$40$$ kỳ thủ. Có tổng cộng $$80$$ ván đã được đấu, và hai kỳ thủ bất kì đấu với nhau nhiều nhất một lần. Với mọi số nguyê$$n$$ $$n$$, chứng mình tồn tại n kỳ chưa hề đấu với nhau. (Tất nhiê$$n$$ là số n càng lớn càng tốt.) *Lời giải.* Ta gán một xếp hạng ngẫu nhiên cho $$40$$ kỳ thủ, và ta chỉ chọn ra những người chỉ chơi với người có thứ hạng thấp hơn. Chú ý rằng bằng cách này hai kỳ thủ bất kỳ được chọn không đấu vớ$$i$$ nhau. Giả sử kỳ thủ thứ i chơi $$d_i$$ ván. Vì có $$80$$ ván đấu ta có:

$$d_1 + d_2 + \cdots + d_{40} = 80 \cdot 2$$

Ta cũng thấy, kỳ thủ thứ $$i$$ được chọn nếu và chỉ nếu anh ta đước gán với thứ hạng cao nhất giữa chính anh ta và những người anh ta chơi với, và xác suất của sự kiện này là $$\frac{1}{d_i + 1}$$. Như vậy số

402

$$\frac{1}{d_1 + 1} + \cdots + \frac{1}{d_{40} + 1} \ge \frac{40^2}{d_1 + d_2 + \cdots + d_{40} + 40} = \frac{40^2}{160 + 40} = 8$$

Có nghĩa là tồn tại $$8$$ kỳ thủ đôi một không đấu với nhau. $$\square$$ **Bài 19.** (MOP Test 2007) Trong một ma trậ$$n$$ $$n \times n$$,pmỗi số $$1, 2, \dots, n$$ xuất hiện đúng n lần. Chứng minh rằng có một dòng hoặc cột chứa ít $$\sqrt{n}$$hất n số phân biệt. *Lời giải.* Chọn một dòng hoặc một cột ngẫu nhiên, có $$2n$$p cách chọn. Đặt $$\mathbb{E}[X] \ge \sqrt{n}$$ là số phần tử khác nhau trên dòng hoặc cột đã chọn, ta chứng minh E[X] \ge n. Gọ$$i$$ $$I_i$$ là biến chỉ phần tử i xuất hiện trên dòng hoặc cột đã chọn, khi đó

$$X = \sum_i I_i.$$

Hiển nhiên, $$\mathbb{E}[I_i] = \mathbb{P}[I_i \ge 1]$$. Đặt $$A = \{(p, q) / \text{ phần tử ở vị trí } (p, q) \text{ là } i\}$$ ở đây $$(p, q)$$ kí hiệu cho vị trí ở dòng thứ $$p$$, cột thứ $$q$$ trong ma trận $$n \times n$$. Khi đó $$\lvert A \rvert = n$$. Nhận thấy rằng số kết quả thuận lợ$$i$$ để i xuất hiện trên dòng hoặc cột đã chọn chính là số dòng hoặc cột chứa$$i$$. Gọi $$B = \{p \mid (p, q) \in A\}$$ và $$C = \{q \mid (p, q) \in A\}$$. Vì $$(p, q) \in A$$ suy ra $$p \in B$$ và $$q \in C$$ , do đó $$A \subseteq B \times C$$. Mà

$$\lvert B \rvert \cdot \lvert C \rvert = \lvert B \times C \rvert \ge \lvert A \rvert = n,$$

nên theo bất đẳng thức Côsi, thì

$$\lvert B \rvert + \lvert C \rvert \ge 2\sqrt{\lvert B \rvert \cdot \lvert C \rvert} \ge 2\sqrt{n}.$$

n

$$\mathbb{E}[X] = \sum_{i=1}^n \mathbb{E}[I_i] = n \cdot \mathbb{P}[I_i \ge 1] \ge n \cdot \frac{2\sqrt{n}}{2n} = \sqrt{n}.$$ $$\square$$

**Bài 20.** (Russia 1996/C4) Tại Duma có $$1600$$ đại biểu, thành lập $$16000$$ ủy ban. Mỗi ủy ban gồm $$80$$ đại biểu. Chứng minh rằng ta có thể tìm được $$2$$ ủy ban có ít nhất $$4$$ thành viên chung. 2 *Lời giải.* Chọn một cặp ủy ban ngẫu nhiên trong số $$C_{16000}^2$$ cặp. Đặt $$X$$ là số người thuộc vào cả

$$X = X_1 + X_2 + \cdots + X_{1600},$$

ở đây $$X_i$$ là biến chỉ của biến cố đạ$$i$$ biểu thứ i thuộc vào cả $$2$$ ủy ban được chọn. Theo tính chất tuyến tính của kỳ vọng, ta có

$$\mathbb{E}[X] = \mathbb{E}[X_1] + \mathbb{E}[X_2] + \cdots + \mathbb{E}[X_{1600}].$$

Để tính $$\mathbb{E}[X_i]$$, đặt $$n_i$$ là số ủy ban có ngườ$$i$$ thứ i tham gia, khi đó

$$\mathbb{E}[X_i] = \mathbb{P}[\text{Đại biểu thứ } i \text{ thuộc vào } 2 \text{ ủy ban được chọn}] = \frac{C_{n_i}^2}{C_{16000}^2}.$$

i $$\sum_i n_i = 16000 \cdot 80$$, do đó giá trị trung bình của các $$n_i$$ là

$$\bar{n} = \frac{16000 \cdot 80}{1600} = 800,$$

và theo tính lồi của hàm $$f(x) = C_x^k$$ trên $$[k, +\infty)$$, suy ra

$$\mathbb{E}[X] \ge 1600 \cdot \frac{C_{\bar{n}}^2}{C_{16000}^2} = 1600 \cdot \frac{800 \cdot 799}{16000 \cdot 15999} \approx 3{,}995.$$

Do $$X$$ luôn là số nguyên, nên ta có điều phải chứng minh. $$\square$$ **Bài 21.** (IMO Shortlist 1999/C4) Đặt $$A$$ là tập gồm $$n$$ thặng dư mod $$n^2$$. Chỉ ra rằng có một tập $$B$$ gồm $$n$$ thặng dư mod $$n^2$$ sao cho ít nhất một nửa thặng dư mod $$n^2$$ có thể viết dưới dạng $$a + b$$ với $$a \in A$$ và $$b \in B$$. *Lời giải.* Chọ$$n$$ ngẫu nhiên, độc lập n thặng dư từ $$n^2$$ thặng dư (ta có $$(n^2)^n$$ cách chọn) và sắp xếp chúng vào một tập $$B$$. Cần chú ý rằng, do quá trình chọn là độc lập nên tập cuối cùng thu được có thể có lực lượng nhỏ hơn $$n$$. Nhưng nếu vẫn xảy ra ít nhất một nửa thặng dư biểu diễn được dưới dạng $$a + b$$, $$a \in A$$ và $$b \in B$$, thì ta có thể làm đầy $$B$$ để $$\lvert B \rvert = n$$.

Ta chứng minh $$\mathbb{E}[X] \ge \frac{n^2}{2}$$.

Với mỗi thặng dư $$i$$, có đúng $$n$$ cách để chọn $$b$$ sao cho $$A + b \ni i$$ (vì $$\lvert A \rvert = n$$). Do đó, kết quả thuận lợ$$i$$ để thặng dư i không xuất hiện trong $$A + B$$ là $$(n^2 - n)^n$$. Khi đó

$$\mathbb{P}[\text{Thặng dư } i \text{ không xuất hiện trong } A + B] = \left(\frac{n^2 - n}{n^2}\right)^n.$$

Do đó

$$\mathbb{P}[\text{Thặng dư } i \text{ xuất hiện trong } A + B] = 1 - \left(\frac{n^2 - n}{n^2}\right)^n = 1 - \left(1 - \frac{1}{n}\right)^n.$$

Gọ$$i$$ $$I_i$$ là biến chỉ của biến cố thặng dư i xuất hiện trong $$A + B$$. Khi đó,

$$\mathbb{E}[X] = \sum_i \mathbb{E}[I_i] = n^2 \cdot \mathbb{P}[I_i = 1] = n^2\left[1 - \left(1 - \frac{1}{n}\right)^n\right].$$

Do $$e^x \ge 1 + x \; \forall x \in \mathbb{R}$$, nên $$1 - \frac{1}{n} \le e^{-\frac{1}{n}}$$, và sử dụng $$e \approx 2{,}718\dots$$, ta được

$$\mathbb{E}[X] = n^2\left[1 - \left(1 - \frac{1}{n}\right)^n\right] \ge n^2\left(1 - \frac{1}{e}\right) > \frac{n^2}{2}.$$ $$\square$$

**Bài 22.** (Taiwan 1997/9) Với $$n \ge k \ge 3$$, đặt $$X = \{1, 2, \dots, n\}$$ và $$\mathcal{F}_k$$ là họ các $$k$$-tập con của $$X$$ sao cho bất kì hai tập con trong $$\mathcal{F}_k$$ đều có nhiều nhất $$k - 2$$ phần tử chung. Chứng minh rằng tồn tại một tập con $$M_k$$ của $$X$$ với ít nhất $$\lfloor \log_2 n \rfloor + 1$$ phần tử mà không chứa tập con nào trong $$\mathcal{F}_k$$. *Lời giải.* Chú ý rằng, mỗi $$(k - 1)$$ phần tử đều chứa trong nhiều nhất một tập trong $$\mathcal{F}_k$$, mỗi tập trong $$\mathcal{F}_k$$ đều chứa đúng $$k$$ tập con có $$(k - 1)$$ phần tử. Do đó

$$\lvert \mathcal{F}_k \rvert \le \frac{1}{k} \cdot C_n^{k-1}.$$

Đặt $$t = \lfloor \log_2 n \rfloor + 1$$. Nếu $$t < k$$, ta có điều cần chứng minh, do đó ta giả sử $$t \ge k$$. Lấy ngẫu nhiên $$t$$-tập con của $$[n]$$, đặt $$X$$ là biến ngẫu nhiên chỉ số thành phần của $$\mathcal{F}_k$$ là tập con của $$t$$-tập. Gọi $$I_F$$ là biến chỉ một thành phần $$F$$ của $$\mathcal{F}_k$$ chứa trong t -tập, tức là

$$I_F = \begin{cases} 1 & \text{nếu } F \text{ chứa trong } t\text{-tập} \\ 0 & \text{ngoài ra.} \end{cases}$$

Khi đó

$$\mathbb{E}[X] = \sum_{F \in \mathcal{F}_k} \mathbb{E}[I_F] = \lvert \mathcal{F}_k \rvert \cdot \mathbb{P}[I_F = 1].$$

Để $$F$$ chứa tro$$n - k$$g t -tập đã chọn thì t -tập đó phải là hợp của $$F$$ và một $$(t - k)$$-tập phần tử. Do đó

$$\mathbb{P}[I_F = 1] = \frac{C_{n-k}^{t-k}}{C_n^t}.$$

k

Hiển nhiên $$C_t^k \le 2^t \le 2n$$, sử dụng cận trên của $$\lvert \mathcal{F}_k \rvert$$ và rút gọn ta thu được

$$\mathbb{E}[X] \le \frac{1}{n - k + 1} \cdot C_t^k.$$

$$\frac{1}{n - k + 1} \cdot C_t^k < 1 \Longleftrightarrow C_t^k < 2^{t-1} - k + 1,$$

do đó để chứng minh $$\mathbb{E}[X] < 1$$, ta đi chứng minh $$C_t^k < 2^{t-1} - k + 1$$. Ta có $$C_t^k = C_{t-1}^{k-1} + C_{t-1}^k$$, mà $$\sum_{i=0}^{t-1} C_{t-1}^i = 2^{t-1}$$, nên suy ra

$$2^{t-1} \ge C_t^k + (t - 2), \text{ hay } C_t^k \le 2^{t-1} - t + 2.$$

Do

$$C_t^k \le 2^{t-1} - t + 2 < 2^{t-1} - k + 1 \text{ với mọi } k < t - 1,$$

nên ta chỉ cần xét trường hợp $$k \ge t - 1$$. Có hai khả năng sau: Với $$k = t - 1$$. Ta chứng minh được $$2t < 2^{t-1} + 2 \; \forall t \ge 4$$. Thật vậy, khi $$t = 4$$, bất đẳng thức hiển nhiên. Giả sử bất đẳng thức đã đúng với $$t > 4$$, ta chứng minh nó đúng với $$t + 1$$. Vì

$$2^t - 2^{t-1} = 2^{t-1} > 2,$$

nên suy ra

$$2^t + 2 > 2^{t-1} + 2 + 2 > 2t + 2.$$

Với $$k = t$$. Chứng minh tương tự trên, ta được $$t < 2^{t-1} \; \forall t \ge 3$$, tức là

$$C_t^k < 2^{t-1} - k + 1, \quad k = t \ge 3.$$

$$\square$$
**Bài 23.** (Định lý sperner) Chứng minh rằng: Nếu $$\mathcal{F}$$ là họ các tập con của $$[n]$$ sao cho không
tồn tại $$2$$ tập $$A, B \in \mathcal{F}$$ thỏa mãn $$A \subset B$$, thì

$$\lvert \mathcal{F} \rvert \le C_n^{\lfloor n/2 \rfloor}.$$

*Lời giải.* Lấy $$\sigma \in S_n$$ là một hoán vị ngẫu nhiên của $$[n]$$ và xét biến ngẫu nhiên

$$X = \lvert \{i : \{\sigma(1), \sigma(2), \dots, \sigma(i)\} \in \mathcal{F}\} \rvert.$$

Dễ thấy $$X$$ bị chặn bởi $$1$$, suy ra $$\mathbb{E}[X] \le 1$$. Các tập $$\{\sigma(1), \sigma(2), \dots, \sigma(k)\} \in \mathcal{F}$$ rời nhau với $$k$$ phân biệt. Đặt $$N_k$$ là số $$k$$-tập con trong $$\mathcal{F}$$.

$$\mathbb{E}[X] = \sum_{k=1}^n \mathbb{P}[\{\sigma(1), \sigma(2), \dots, \sigma(k)\} \in \mathcal{F}] = \sum_{k=1}^n \frac{N_k}{C_n^k} \ge \sum_{k=1}^n \frac{N_k}{C_n^{\lfloor n/2 \rfloor}}.$$

Do $$\mathbb{E}[X] \le 1$$, nên suy ra

$$\sum_{k=1}^n N_k \le C_n^{\lfloor n/2 \rfloor}.$$

Ta có điều phải chứng minh. $$\square$$ **Bài 24.** Cho đồ thị $$G = (V, E)$$ có $$n$$ đỉnh và nd đỉnh và $$\frac{nd}{2}$$ cạnh, $$d \ge 1$$. Chứng minh rằng có một tập con $$U$$ gồm các đỉnh đôi một không kề nhau có lực lượng $$\ge \frac{n}{2d}$$.

*Lời giải.* Đặt $$S \subseteq V$$ là một tập con ngẫu nhiên được định nghĩa bởi

$$\mathbb{P}[v \in S] = p,$$

với $$p \in [0, 1]$$, các biến cố $$v \in S$$ là độc lập lẫn nhau. Đặt $$X = \lvert S \rvert$$ và $$Y$$ là số cạnh Pcủa $$G$$ trong $$Y_e$$ . Với bất Với bất kì $$e$$ như thế

$$\mathbb{E}[Y_e] = \mathbb{P}[i, j \in S] = p^2,$$

theo tính tuyến tính của kỳ vọng, ta có

$$\mathbb{E}[Y] = \sum_{e \in E} \mathbb{E}[Y_e] = \frac{nd}{2} \cdot p^2.$$

Rõ ràng, $$\mathbb{E}[X] = np$$, do đó theo tính tuyến tính của kỳ vọng

$$\mathbb{E}[X - Y] = np - \frac{nd}{2}p^2.$$

Ta sử dụng $$p = \frac{1}{d}$$, $$d \ge 1$$, thu được

$$\mathbb{E}[X - Y] = \frac{n}{2d}.$$

n Vậy tồn tại tập $$S$$ sao cho số đỉnh trong $$S$$ trừ số cạnh trong $$S$$ luôn lớn hơn bằng $$\frac{n}{2d}$$. với ít nhất $$\frac{n}{2d}$$ đỉnh. (Tất cả các cạnh trong $$U$$ đều bị phá hủy.) $$\square$$

2d

**Bài 25.** Cho đồ thị vô hướng $$G = (V, E)$$. Một tập $$U \subseteq V$$ được gọi là tập bao quát trong $$G$$ nếu mỗi đỉnh $$v \in V \setminus U$$ có ít nhất một đỉnh kề của nó nằm trong$$U$$. Chứng minh rằng: Nếu $$G$$ có $$n$$ đỉnh, với bậc nhỏ nhất $$\delta > 1$$, thì $$G$$ có một tập bao quát với nhiều nhất $$n \cdot \frac{1 + \ln(\delta + 1)}{\delta + 1}$$ đỉnh.

*Lời giải.* Lấy ngẫu nhiên một tậ$$p$$ con $$X$$ của $$V$$ gồm các đỉnh được chọn độc lập với xác suất p ($$p \in [0, 1]$$ sẽ được xác định sau). Đặt $$Y$$ là tập (ngẫu nhiên) của tất cả các đỉnh $$v \in V \setminus X$$ và không có đỉnh kề nào của $$v$$ nằm trong $$X$$. Rõ ràng, ta có:

$$\mathbb{E}[\lvert X \rvert] = np.$$

Với mỗi đỉnh $$v \in V$$, do $$v$$ có bậc ít nhất là $$\delta$$ nên

$$\mathbb{P}[v \in Y] = \mathbb{P}[v \text{ và các đỉnh kề của nó không nằm trong } X] \le (1 - p)^{\delta + 1}.$$

Hơn nữa, nếu gọi $$Y_v$$, $$v \in V$$, là biến chỉ của biến cố $$v \in Y$$, thì ta có

$$\mathbb{E}[\lvert Y \rvert] = \sum_{v \in V} \mathbb{E}[Y_v] = \sum_{v \in V} \mathbb{P}[v \in Y] \le n \cdot (1 - p)^{\delta + 1}.$$

Do đó

$$\mathbb{E}[\lvert X \cup Y \rvert] \le np + n(1 - p)^{\delta + 1},$$

tức là tồn tại ít nhất một cách chọn $$X \subseteq V$$ sao cho

$$\lvert X \rvert + \lvert Y \rvert \le np + n(1 - p)^{\delta + 1}.$$

Đặt $$U = X \cup Y$$, thì rõ ràng $$U$$ là một tập bao quát trong $$G$$, và sử dụng $$e^{-p} \ge 1 - p$$,

$$\lvert U \rvert \le np + n(1 - p)^{\delta + 1} \le np + ne^{-p(\delta + 1)}.$$

Do hàm $$f(p) = np + ne^{-p(\delta + 1)}$$ đạt giá trị nhỏ nhất tại $$p = \frac{\ln(\delta + 1)}{\delta + 1}$$, nên $$\lvert U \rvert \le f\left(\frac{\ln(\delta + 1)}{\delta + 1}\right) = n \cdot \frac{1 + \ln(\delta + 1)}{\delta + 1}$$. $$\square$$

**Bài 26.** (Singapore, 2012) Cho $$a_j, b_j, c_j, 1 \le j \le N$$ là các số nguyên. Giả sử rằng với mỗi $$j$$, trong ba số $$a_j, b_j, c_j$$ có một số lẻ. Chứng minh rằng tồn tại các số nguyên $$r, s, t$$ sao cho $$r a_j + s b_j + t c_j$$ là lẻ với ít nhất $$\frac{4N}{7}$$ giá trị của $$j, 1 \le j \le N$$.

*Lời giải.* Ta xét tất cả theo $$\bmod 2$$, vì trong bàì này chỉ quan tâm đến tính chẵn lẻ. Ta có $$7$$ cách chọn bộ $$(r, s, t)$$ không đồng thời bằng $$0$$; với mỗi bộ $$(a, b, c)$$, có đúng $$4$$ trong $$7$$ bộ sao cho:

$$ra + sb + tc \equiv 1$$

Suy ra với $$(a_i, b_i, c_i)$$ đã cho nếu chọn ngẫu nhiên $$(r, s, t) \ne (0, 0, 0)$$ thì giá trị kỳ vọng của số . Nhưng nếu đây là số trung bình thì phải có ít nhất một bộ $$(r, s, t)$$ có số này lớn hơn hay bằng $$\frac{4N}{7}$$.

Bài toán được chứng minh xong. $$\square$$ **Bài 27.** (APMO 1998) Cho $$F$$ là tập hợp các bộ $$(A_1, A_2, \dots, A_n)$$ trong đó mỗi $$A_i, i = 1, 2, \dots, n$$ là tập con của $$\{1, 2, \dots, 1998\}$$. Giả sử $$\lvert A \rvert$$ ký hiệu số phần tử của tập $$A$$, hãy tìm

$$\sum_{(A_1, A_2, \dots, A_n) \in F} \lvert A_1 \cup A_2 \cup \dots \cup A_n \rvert$$

*Lời giải.* Chú ý rằng tập hợp $$\{1, 2, \dots, 1998\}$$ có $$2^{1998}$$ tập con. Vì thế có tất cả $$2^{1998n}$$ số hạng trong tổng trên. Bây giờ ta tính giá trị trung bình của mỗ$$i$$ số hạng. Với mỗi $$i = 1, 2, \dots, 1998$$, ta có i là phần tử của $$A_1 \cup A_2 \cup \dots \cup A_n$$ nếu và chỉ nếu nó là phần tử của ít nhất một trong các $$A_1, A_2, \dots, A_n$$. Xác suất của biến cố này là $$1 - 2^{-n}$$. Do đó giá trị trung bình của mỗi số hạng trong tổng là $$1998(1 - 2^{-n})$$, và như thế đáp số $$2^{1998n} 1998(1 - 2^{-n})$$. $$\square$$

## 4. Một số bài toán Đại số, Số học
**Bài 28.** (Bulgaria MO 1984) Cho $$x_i, y_i \; (i = 1, 2, \dots, n)$$ là $$2n$$ số thực dương sao cho $$x_i + y_i = 1$$.
Chứng minh rằng với mọi số nguyên dương $$m$$, ta đều có: $$(1 - x_1 x_2 \dots x_n)^m + (1 - y_1^m)(1 - y_2^m)\dots(1 - y_n^m) \ge 1$$.

*Lời giải.* Xét thí nghiệm xác suất: Cho $$c_1, c_2, \dots, c_n$$ là các đồng xu sao cho với mỗi$$i$$, xác suất đẻ $$c_i$$ ra mặt sấp là $$x_i$$. Ta tung các xu này một cách độc lập $$m$$ lần . Khi đó $$(1 - x_1 x_2 \dots x_n)^m$$ là xác suất $$P(A)$$ của biến cố "với mỗi một trong $$m$$ lần tung, có ít nhất một đồng xu ra mặt ngửa". Chú ý rằng $$A = B \cup C$$, trong đó $$B$$ là biến cố "tồn tại một đồng xu ra mặt ngửa ở mỗi một trong $$m$$ lần tung" và $$C$$ là biến cố "có ít nhất một đồng xu ra mặt ngửa ở mỗi lần tung, nhưng đồng xu do đó: $$P(A) = P(B) + P(C)$$. Mặt khác, $$(1 - y_1^m)(1 - y_2^m)\dots(1 - y_n^m)$$ là xác suất của biến cố mỗi một đồng xu không ra mặt ngửa trong $$m$$ lần tung bằng $$P(\overline{B})$$, trong đó $$\overline{B}$$ là biến cố đốicủa biến cố $$B$$. Như vậy vế trái của bất đẳng thức đã cho là:

$$P(A) + P(\overline{B}) = P(B) + P(\overline{B}) + P(C) = 1 + P(C) \ge 1.$$

Chú ý đẳng thức xảy ra khi và chỉ khi $$n = 1$$. $$\square$$ **Bài 

**Bài 29.** (MOP Test 2008) Giả sử $$a, b, c$$ là các số thực dương sao cho với mọi $$n$$ nguyên dương thì: $$[an] + [bn] = [cn]$$. Chứng minh rằng ít nhất một trong ba số $$a, b, c$$ nguyên. *Lời giải.* Giả sử khô$$n$$g có số nào trong ba số $$a, b, c$$ là số nguyên. Chia hai vế cho $$n$$ và cho n dần đến vô cùng ta được $$a + b = c$$. Từ đó suy ra $$\{an\} + \{bn\} = \{cn\}$$ $$\qquad (*)$$ Nếu $$x$$ vô tỷ thì $$\{xn\}$$ phâ$$n$$ bố đều trên đoạn $$[0; 1]$$. Nói riêng nếu ta chọn n một cách ngẫu nhiên trong $$\{1, 2, \dots, N\}$$ thì $$E(\{xn\}) \to \frac{1}{2}$$ khi $$N \to \infty$$. Mặt khác, nếu $$x$$ là số hữu tỷ có dạng tối giản $$\frac{p}{q}$$ thì $$\{xn\}$$ có kỳ vọng tiến đến

$$\frac{q - 1}{2q} = \frac{1}{2} - \frac{1}{2q}.$$

Như vậy nó nằm trong khoảng $$\left[\frac{1}{4}; \frac{1}{2}\right)$$. Tóm lại, với mọi số không nguyên $$x$$, ta có $$E(\{xn\}) \to t$$ trong đó $$t \in \left[\frac{1}{4}; \frac{1}{2}\right)$$. Lấy kỳ vọng hai vế của $$(*)$$ và $$n$$ dần đền vô cùng, ta thấy rằng cách duy nhất để có đẳng thức là $$E(\{an\})$$ và $$E(\{bn\})$$ phải tiến đến $$\frac{1}{4}$$. Nhưng cách duy nhất để có kỳ vọng $$\frac{1}{4}$$ là khi $$a, b$$ hữu tỷ, còn cách duy nhất để có kỳ vọng $$\frac{1}{2}$$ là $$c$$ vô tỷ. Nhưng do $$a + b = c$$ nên ta không thể hai số hữu tỷ cộng ra số vô tỷ, mâu thuẫn. $$\square$$ ## 5. Một số bài tập tự luyện **Bài 30.** Cho $$S_1, S_2, \dots, S_m \subseteq S$$, $$\lvert S_i \rvert = l$$, $$\forall i = 1, 2, \dots, m$$. Chứng minh rằng nếu $$m < 2^{l-1}$$ thì luôn tồn tại $$2$$-tô màu tập $$S$$ sao cho không có $$S_i$$ nào được tô cùng màu. *Gợi ý.* Tương tự cách giải của bài toán đầu tiên. Mỗi phần tử của $$S$$ được tô bằng một trong hai màu đỏ hoặc xanh, do đó xác suất để phần tử này được tô đỏ hoặc xanh đều bằng $$\frac{1}{2}$$. Với mọi $$i$$, ta có

$$\mathbb{P}[S_i \text{ có cùng màu}] = \mathbb{P}[S_i \text{ có màu xanh}] + \mathbb{P}[S_i \text{ có màu đỏ}]$$

và và

$$\mathbb{P}[S_i \text{ bất kì có cùng màu}] \le \sum_i \mathbb{P}[S_i \text{ có cùng màu}] = \frac{m}{2^{l-1}} < 1.$$

P[Si bất kì đều có cùng màu] > 0; do đó $$\square$$ **Bài 

**Bài 31.** Cho $$G$$ là một đồ thị đơn. Nếu $$G$$ có $$2n$$ đỉnh và $$e$$ cạnh thì nó chứa một đồ thị con hai mảng với ít nhất $$\frac{en}{2n-1}$$ cạnh. Nếu $$G$$ có $$2n + 1$$ đỉnh và $$e$$ cạnh thì nó chứa một đồ thị con hai mảng với ít nhất $$\frac{e(n+1)}{2n+1}$$ cạnh.

*Gợi ý.* Trong bài toán này ta cần chọn $$T$$ là một $$n$$-tập con của $$V$$. $$\square$$ n 1

**Bài 32.** Giả sử $$n \ge 4$$ và $$H$$ là một $$n$$-siêu đồ thị đều với ít nhất $$\frac{4^{n-1}}{3^n}$$ cạnh. Chứng minh có một cách tô màu cho các đỉnh của $$H$$ bằng $$4$$ màu sao cho mỗi cạnh đều có $$4$$ màu. *Gợi ý.* Gọi $$E$$ là tập cạnh của $$H$$, tô màu mỗi đỉnh của $$H$$ bằng một trong bốn màu một cách độc lập, ngẫu nhiên (mỗi màu có xác suất được chọn bằng $$\frac{1}{4}$$). Với mỗi $$e \in E$$, đặt $$A_e$$ là biến cố chỉ các đỉnh trong cạnh $$e$$ được tô bằng nhiều nhất $$3$$ màu. Suy ra

$$\mathbb{P}[A_e] \le \frac{4 \cdot 3^n}{4^n}.$$

Áp dụng

$$\mathbb{P}\left[\bigcup_{e \in E} A_e\right] \le \sum_{e \in E} \mathbb{P}[A_e]$$

và giả thiết bài toán, suy ra điều cần chứng minh. $$\square$$ **Bài 33.** (Austrian-Polish Competition 1997/8) Cho $$\lvert X \rvert = n$$. Tìm số lớn nhất các tập con khác nhau của $$X$$ sao cho mỗi tập con này có $$3$$ phần tử và không có $$2$$ tập con nào rời nhau. *Gợi ý.* Ta xét hai trường hợp: $$n \le 5$$ và $$n \ge 6$$ suy ra yêu cầu bài toán. (Trong trường hợp $$n \ge 6$$, thì đây là một trường hợp riêng của Định lý Erdős - Ko - Rado) $$\square$$ **Bài 34.** Một giải đấu $$T$$ với $$n$$ đối thủ chính là một sự định hướng cho các cạnh của $$K_n$$. Ta nói rằng $$T$$ thỏa mã$$n$$ tính chất $$S_k$$ nếu với bất kì $$k$$-tập của n đối thủ, thì luôn có một đối thủ thắng tất cả các đối thủ còn lại. Chứng minh rằng: nếu $$C_n^k \cdot (1 - 2^{-k})^{n-k} < 1$$, thì có một giải đấu trên $$K_n$$ với tính chất $$S_k$$. *Gợi ý.* Xét $$1$$ giải đấu ngẫu nhiê$$n$$ trên tập n đối thủ $$V = \{1, 2, \dots, n\}$$ Với mỗi $$k$$-tập con $$K$$ của $$V$$, đặt $$A_K$$ là biến cố không có đối thủ nào thắng tất cả các đối thủ trong $$K$$. Do xác suất để một đối thủ $$v \in V \setminus K$$ không thắng tất cảc các đối thủ trong $$K$$ là $$1 - 2^{-k}$$, suy ra

$$\mathbb{P}[A_K] = \left(1 - 2^{-k}\right)^{n-k}.$$

Tiếp tục, ta chỉ ra

$$\mathbb{P}\left[\bigcup_{\substack{K \subset V \\ \lvert K \rvert = k}} A_K\right] < 1,$$

và suy ra điều cần chứng minh. $$\square$$ **Bài 35.** Đặt $$p = p_1 p_2 \cdots p_n$$ là một $$n$$-hoán vị. Chỉ số$$i$$ được gọi là chỉ số vượt của $$p$$ nếu $$p_i > i$$. Trung bình một $$n$$-hoán vị có bao nhiêu chỉ số vượt? Gợ$$i$$ ý. Đặt $$X_i$$ là biến chỉ của biến cố i là một chỉ số vượt của $$p$$. Suy ra

$$\mathbb{E}[X_i] = \frac{n - i}{n}.$$

Tiếp theo, ta đặt $$X(p)$$ là số chỉ số vượt của $$p$$, rồi tính $$\mathbb{E}[X]$$ và suy ra điều cần chứng minh. $$\square$$ **Bài 36.** Cho $$G$$ là một đồ thị có $$n \ge 10$$ đỉnh và giả sử rằng: nếu ta thêm vào $$G$$ bất kì một cạnh nào đó không nằm trong $$G$$ thì số đồ thị $$K_{10}$$ của $$G$$ tăng lên. Chứng minh rằng số cạnh trong $$G$$ ít nhất là $$8n - 36$$. *Gợi ý.* Gọi $$E$$ là tập cạnh trong $$\overline{G}$$. Với mỗi $$e \in E$$, ta xây dựng $$A_e, B_e$$ như sau: Đặt $$B_e$$ là các đầu mút của cạnh $$e$$, còn $$A_e$$ ta chọn một đồ thị $$K_{10}$$ tạo thành khi cạnh $$e$$ được thêm vào trong $$G$$, và đặt $$A_e$$ là tập đỉnh của $$G$$ không có trong $$K_{10}$$ này. Ta chỉ ra $$A_e$$ và $$B_e$$ thỏa yêu cầu, tức $$A_e \cap B_e = \varnothing$$ và $$A_f \cap B_e \ne \varnothing$$, suy ra

$$\lvert E \rvert \le C_{n-8}^2.$$

Từ đó suy ra số cạnh trong $$G$$ là

$$C_n^2 - \lvert E \rvert \ge C_n^2 - C_{n-8}^2 = 8n - 36.$$ $$\square$$

**Bài 37.** (IMO, 1970) Trên mặt phẳng cho $$100$$ điểm, trong đó không có $$3$$ điểm nào thẳng hàng. Xét tất cả các tam giác có đỉnh tại các điểm đã cho. Chứng minh rằng không quá 70% các tam giác này là tam giác nhọn. *Gợi ý.* Trước hết ta chứng minh rằng trong $$4$$ điểm, xác suất để một tam giác là nhọn không quá $$75\%$$. Sử dụng kết quả này hãy chứng minh rằng trong $$5$$ điểm thì xác suất một tam giác là nhọn không quá $$70\%$$. Cuối cùng sử dụng kết quả này để giải toán. $$\square$$ **Bài 38.** (IMO, 1971) Chứng minh rằng với mỗi số nguyên dương $$m$$, tồn tại tập hữu hạn $$S$$ các điể$$m$$ trên mặt phẳng với tính chất sau: Với mỗi điểm $$A$$ trong $$S$$, có đúng m điểm của $$S$$ có khoảng cách$$1$$ đến $$A$$. *Gợi ý.* Chọn $$m$$ vector ngẫu nhiên trên đường tròn đơn vị. Gọi $$S$$ là tập hợp các tổng của mỗi một trong $$2^m$$ tập con các vector. $$\square$$ **Bài 39.** (China MO, 1986) Cho $$z_1, z_2, \dots, z_n$$ là các số phức. Chứng minh rằng tồn tại tập con $$S \subseteq \{1, 2, \dots, n\}$$ sao cho

$$\left\lvert \sum_{j \in S} z_j \right\rvert \ge \frac{1}{\pi} \sum_{j=1}^n \lvert z_j \rvert$$

*Gợi ý.* Cho $$r$$ là một ia ngẫu nhiên xuất phát từ gốc tọa độ. Gọi $$S$$ là tập các chỉ số $$j$$ sao cho $$z_j$$ tạo một góc nhọn với $$r$$. Xét hình chiếu của mỗi $$z_j$$ lên $$r$$. Kỳ vọng cuả trị tuyết đối của mỗi hình chiếu là bao nhiêu? $$\square$$ **Bài 40.** (IMO Shorlist, 1987) Chứng minh rằng ta có thể tô màu các phần tử của tập hợp $$\{1, 2, \dots, 1987\}$$ bởi $$4$$ màu sao cho mọi cấp số cộng $$10$$ phần tử của tập hợp này đều không đơn sắc. *Gợi ý.* Xét một phép tô ngẫu nhiên các số từ $$1$$ đến $$1987$$ bằng $$4$$ màu. Xác suất để một cấp số cộng độ dài $$10$$ đơn sắc bằng bao nhiêu? Có bao nhiêu cấp số cộng độ dài $$10$$ trong $$1, 2, \dots, 1987$$? $$\square$$ **Bài 41.** (Zarankiewicz) Chứng minh rằng tồn tại một cách chia tập hợp các số nguyên dương thành hai tập con sao cho mỗi tập con đều không chứa cấp số cộng với vô số phần tử và không chứa ba số nguyên liên tiếp. *Gợi ý.* Tô màu mỗi số nguyên lẻ bằng hai màu đỏ và xanh một cách ngẫu nhiên. Tô màu mỗi số chẵn bằng màu đối của màu số lẻ trước nó. $$\square$$ **Bài 42.** (IMO 1987) Gọi $$p_n(k)$$ là số các hoán vị của tập hợp $$\{1, 2, \dots, n\}$$ ($$n \ge 1$$), có đúng $$k$$ điểm bất động. Chứng minh $$\sum_{k=0}^n k p_n(k) = n!$$

*Gợi ý.* Gọi $$f$$ là một hoán vị ngẫu nhiên của $$1, 2, \dots, n$$. Xác suất để $$1$$ là điểm bất động bằng bao nhiêu? Câu hỏi tương tự với $$2$$? Và cứ như thế cho đến $$n$$. Cộng các xác suất này lại để tìm kỳ vọng của số các điểm bất động của $$f$$. $$\square$$ **Bài 43.** (IMO 1998) Trong một cuộc thi, có $$a$$ thi sinh và $$b$$ giám khảo, trong đó $$b \ge 3$$ là một số nguyên lẻ. Một giám khảo sẽ đánh giá thí sinh "đậu" hoặc "rớt". Giả sử $$k$$ là số sao cho với mỗi cặp hai giám khảo, đánh giá của họ trùng ở nhiều nhất $$k$$ thí sinh. Chứng minh rằng:

$$\frac{k}{a} \ge \frac{b - 1}{2b}.$$

*Gợi ý.* Gọi $$C$$ là một thí sinh ngẫu nhiên. Gọi $$p$$ là số các giám khảo cho $$C$$ đậu và $$f$$ là số các Ta có $$C_p^2 + C_f^2 \ge \frac{(b-1)^2}{4}$$.

Lấy kỳ vọng của cả hai vế. Bạn có thể giải thích $$E(C_p^2)$$ thế nào theo ngôn ngữ bài toán ban đầu? $$E(C_f^2)$$? $$\square$$ **Bài 44.** (Bay Area MO 2004) Cho $$n$$ số thực không đồng thời bằng $$0$$ có tổng bằng $$0$$. Chứng minh rằng tồn tại một cách đánh số các số này là $$a_1, a_2, \dots, a_n$$ sao cho:

$$a_1 a_2 + a_2 a_3 + \dots + a_{n-1} a_n + a_n a_1 < 0.$$

*Gợi ý.* Giả sử $$a_1, a_2, \dots, a_n$$ là hoán vị ngẫu nhiên của các số ban đầu. Giá trị kỳ vọng của biểu thức vế trái bằng bao nhiêu? $$\square$$ **Bài 

**Bài 45.** Cho $$p, q$$ là các số không âm có tổng bằng $$1$$. Chứng minh rằng: $$(1 - p^m)^n + (1 - p^n)^m \ge$$ n /m \ge

*Gợi ý.* Xét một ma trận ngẫu nhiên kích thước $$m \times n$$ trong đó mỗi một ô được điền số $$1$$ với xác suất $$p$$ và số $$0$$ với xác suất là $$q$$. Xác suất để mỗi một dòng có ít nhất một số $$0$$ bằng bao nhiêu? $$\square$$

## Tài liệu tham khảo
- Phan Huy Khải (2007), Các bài toán hình học tổ hợp, NXB Giáo dục.
- Trần Nam Dũng, Võ Quốc Bá Cẩn, Lê Phúc Lữ, Các phương pháp giải toán qua các kỳ thi
Olympic, tháng 8 năm 2012.
- N. Alon, J. Spencer (2000), The Probabilistic Method, A Wiley-Interscience Pubblication.
John Wiley and Sons, Inc.
- M. Bóna (2002), A Walk Through Combinatoric, An Introduction to Enumeration and
Graph Theory, World Scientific Publishing Co. , Inc.
- M. Bóna, G. Tóth (1996), "A Ramsey-type problem on right - angles in space", Discrete
Math 1-3, 61-67.
- M. Bóna (1993), "A Euclidean Ramsey theorem", Discrete math, 349-352.
- A. Engel (1998), Problem - Solving Strategies, Springer.
- P. Erdős, R. L. Graham, P. Montgomery, B. L. Rothschild, J. Spencer and E. G. Straus
(1973), "Euclidean Ramsey theorems I", Journal of combinatorial Theory, Series A, 341363.
- http://www.princeton.edu/~ploh/docs/math/mop2008/
prob-comb-soln.pdf, 10/12/2008.
- http://www.math.ust.hk/~mabfchen/Math391I/pigeonhole.
pdf, 6/11/2008.
- Jole Spencer, sample chapters of the probabilistic method, Internet.
- Po-Shen Loh, probabilistic method in combinatorics, Internet.
