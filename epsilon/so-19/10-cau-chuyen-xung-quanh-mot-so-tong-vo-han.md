---
layout: epsilon_article
issue_slug: "so-19"
slug: "10-cau-chuyen-xung-quanh-mot-so-tong-vo-han"
section: "Toán học & Olympic"
title: "Câu chuyện xung quanh một số tổng vô hạn"
author: "Trần Nam Dũng"
pages: "60–78"
year: 2021
lang: vi
permalink: /epsilon/so-19/cau-chuyen-xung-quanh-mot-so-tong-vo-han/
---

*Trần Nam Dũng*  
*Trường Đại học KHTN ĐHQG Thành phố Hồ Chí Minh*

Ta bắt đầu từ bài toán sau:

**Bài toán 1.** Ký hiệu $$\varphi(n)$$ là số các số nguyên dương nhỏ hơn hay bằng $$n$$ và nguyên tố cùng nhau với $$n$$. Chứng minh rằng ta có đẳng thức

$$\sum_{n=1}^{\infty} \frac{\varphi(n)}{n^4} = \frac{\sum_{n=1}^{\infty} \frac{1}{n^3}}{\sum_{n=1}^{\infty} \frac{1}{n^4}}.$$

Thoạt nhìn ta không có định hướng gì để chứng minh đẳng thức kỳ lạ này. Vế phải không xuất hiện hàm $$\varphi$$ còn vế trái lại có. Làm thế nào để xử lý?

**Lời giải 1 (Nguyễn Mạc Nam Trung).** Sử dụng đồng nhất thức

$$\sum_{n=1}^{\infty} \frac{1}{n^k} = \prod_{p \in P} \left( \sum_{k=0}^{\infty} \frac{1}{p^k} \right) = \prod_{p \in P} \frac{1}{1 - p^{-k}},$$

trong đó tích được tính trên tập hợp $$P$$ tất cả các số nguyên tố. Đồng nhất thức này được suy ra từ định lý cơ bản của số học và sự kiện quen thuộc

$$\frac{1}{1 - p^{-k}} = 1 + \frac{1}{p^k} + \frac{1}{p^{2k}} + \cdots$$

Chú ý là khi ta khai triển tích $$\prod_{p \in P} \left(\sum_{i=0}^{\infty} \frac{1}{p^{ki}}\right)$$, sẽ được các số hạng có dạng

$$\frac{1}{p_1^{k \cdot k_1} \cdot p_2^{k \cdot k_2} \cdots p_s^{k \cdot k_s}}$$

và như thế sẽ thu được tổng $$\sum_{n=1}^{\infty} \frac{1}{n^k}$$.

Áp dụng điều này, ta có

$$\frac{\sum_{n=1}^{\infty} \frac{1}{n^3}}{\sum_{n=1}^{\infty} \frac{1}{n^4}} = \prod_{p \in P} \left(1 - \frac{1}{p^4}\right) \sum_{i=0}^{\infty} \frac{1}{p^{3i}} = \prod_{p \in P} \left(\sum_{i=0}^{\infty} \frac{1}{p^{3i}} - \sum_{i=0}^{\infty} \frac{1}{p^{3i+4}}\right) = \prod_{p \in P} \left(1 + \sum_{i=1}^{\infty} \frac{1}{p^{3i}} \left(1 - \frac{1}{p}\right)\right).$$

Bây giờ lại sử dụng ý tưởng của Euler và khai triển tích

$$\prod_{p \in P} \left(1 + \sum_{i=1}^{\infty} \frac{1}{p^{3i}} \left(1 - \frac{1}{p}\right)\right),$$

ta sẽ được các số hạng có dạng

$$\prod_{i=1}^{s} \frac{1}{p_i^{3k_i}} \left(1 - \frac{1}{p_i}\right) = \frac{\prod_{i=1}^{s} p_i^{k_i} \left(1 - \frac{1}{p_i}\right)}{\prod_{i=1}^{s} p_i^{4k_i}} = \frac{\varphi(n)}{n^4},$$

với $$n = p_1^{k_1} \cdots p_s^{k_s}$$. Và như thế

$$\prod_{p \in P} \left(1 + \sum_{i=1}^{\infty} \frac{1}{p^{3i}} \left(1 - \frac{1}{p}\right)\right) = \sum_{n=1}^{\infty} \frac{\varphi(n)}{n^4}.$$

Phép chứng minh kết thúc.

**Lời giải 2 (Lê Phúc Lữ).** Đặt $$f(n) = \frac{1}{n^4}$$, thì $$f(n)$$ là hàm nhân tính và điều cần chứng minh có thể viết lại thành

$$\left(\sum_{n=1}^{\infty} f(n)\right) \left(\sum_{n=1}^{\infty} \varphi(n) f(n)\right) = \sum_{n=1}^{\infty} n \cdot f(n).$$

Rõ ràng "hệ số" của $$f(n)$$ ở vế phải là $$n$$. Ta xét hệ số của $$f(n)$$ ở vế trái, tức là trong tích

$$(f(1) + f(2) + f(3) + \cdots)(\varphi(1)f(1) + \varphi(2)f(2) + \varphi(3)f(3) + \cdots)$$

Cố định số nguyên dương $$n$$ nào đó, nếu như $$d$$ không là ước của $$n$$ thì rõ ràng với mọi $$k$$ nguyên dương thì $$n \neq kd$$ nên $$f(n) \neq f(k)f(d)$$. Suy ra hệ số của $$f(n)$$ trong vế trái được đóng góp bởi các $$f(d)$$ mà $$d \mid n$$. Lại xét một ước số $$d$$ của $$n$$, ta có

$$f(d) f\left(\frac{n}{d}\right) = f(n),$$

nên số hạng chứa $$f(n)$$ của vế trái chính là

$$\sum_{d \mid n} f(d) \cdot \varphi\left(\frac{n}{d}\right) f\left(\frac{n}{d}\right) = f(n) \sum_{d \mid n} \varphi(d).$$

Cuối cùng, ta chứng minh thêm đẳng thức

$$\sum_{d \mid n} \varphi(d) = n$$

nữa thì bài toán kết thúc.

Thật vậy $$\{1, 2, \dots, n\}$$ sẽ được phân hoạch thành các tập con có ước chung lớn nhất với $$n$$ đúng bằng $$d$$ với $$d \mid n$$, và mỗi nhóm như thế có số phần tử bằng $$\varphi\left(\frac{n}{d}\right)$$, nên suy ra

$$n = \sum_{d \mid n} \varphi\left(\frac{n}{d}\right) = \sum_{d \mid n} \varphi(d).$$

Bài toán kết thúc.

Lời giải tiếp theo còn thú vị hơn nữa, vì không đi chi tiết vào công thức tính $$\varphi(n)$$, mà chỉ dựa vào định nghĩa của $$\varphi(n)$$. Lời giải này được rút từ lời giải một bài toán của cuộc thi AMTS (cuộc thi tìm kiếm tài năng toán học Mỹ).

**Lời giải 3.** Vì $$\varphi(n)$$ là số các số nguyên dương nhỏ hơn hay bằng $$n$$ và nguyên tố cùng nhau với $$n$$ nên

$$\sum_{n=1}^{\infty} \frac{\varphi(n)}{n^4},$$

chính là tổng của $$\frac{1}{s^4}$$ qua tất cả các cặp $$(r, s)$$ với $$r \le s$$ và $$(r, s) = 1$$. Còn

$$\sum_{n=1}^{\infty} \frac{1}{n^3}$$

chính là tổng của $$\frac{1}{n^4}$$ qua tất cả các cặp $$(a, n)$$ mà $$1 \le a \le n$$.

Mỗi cặp $$(a, n)$$ mà $$1 \le a \le n$$ đều biểu diễn được duy nhất dưới dạng $$(kr, ks)$$ với $$r \le s$$, $$(r, s) = 1$$ và $$k$$ nguyên dương. Do đó

$$\sum_{n=1}^{\infty} \frac{1}{n^3} = \sum_{n=1}^{\infty} \sum_{a=1}^{n} \frac{1}{n^4} = \sum_{k=1}^{\infty} \sum_{(r,s)} \frac{1}{(ks)^4} = \sum_{k=1}^{\infty} \frac{1}{k^4} \sum_{(r,s)} \frac{1}{s^4} = \left(\sum_{k=1}^{\infty} \frac{1}{k^4}\right) \left(\sum_{s=1}^{\infty} \frac{\varphi(s)}{s^4}\right).$$

Từ đó suy ra đẳng thức cần chứng minh.

Sau khi giải quyết xong bài toán, tự dưng ta đặt câu hỏi. Tổng $$\sum_{n=1}^{\infty} \frac{\varphi(n)}{n^4}$$ có thể tính qua được hai tổng

$$\sum_{n=1}^{\infty} \frac{1}{n^3}, \quad \sum_{n=1}^{\infty} \frac{1}{n^4}.$$

Vậy hai tổng này có tính được không? Sử dụng Maple, ta sẽ rất ngạc nhiên khi biết được là

$$\sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90},$$

còn $$\sum_{n=1}^{\infty} \frac{1}{n^3}$$, thì không có đáp số cụ thể mà chỉ cho đáp số là $$\zeta(3)$$. Thực ra, nếu ta dùng lệnh `evalf(%)` thì sẽ cho ta kết quả $$1{,}202056903$$. Nhưng ta biết rằng, với dân toán $$1{,}202056903$$ không thể "đẹp" bằng $$\frac{\pi^4}{90}$$.

Tiếp theo ta sẽ chứng minh đẳng thức đẹp đẽ này:

$$\sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90}.$$

Để chứng minh đẳng thức này, ta sẽ dùng đến một công thức hơi cao cấp một chút, gọi là công thức Taylor. Cái này có thể nói là kết quả sơ cấp nhất trong cao cấp (ở chương trình một số nước như Singapore, AP Calculus, ... thì nằm ở bậc phổ thông). Cụ thể thì nếu hàm số $$f(x)$$ khả vi vô hạn lần tại $$0$$ thì ta sẽ có công thức

$$f(x) = f(0) + \frac{f'(0)}{1!} x + \frac{f''(0)}{2!} x^2 + \cdots + \frac{f^{(n)}(0)}{n!} x^n + O(x^n).$$

Với hàm $$f(x) = \sin x$$, ta có được khai triển sau

$$\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \cdots$$

Bây giờ ta sẽ sử dụng lý luận rất độc đáo của Euler sau đây.

Vì $$\frac{\sin x}{x}$$ có nghiệm là $$\pm \pi, \pm 2\pi, \pm 3\pi, \dots$$ và có hệ số tự do bằng $$1$$ nên ta có

$$\frac{\sin x}{x} = \left(1 - \frac{x}{\pi}\right)\left(1 + \frac{x}{\pi}\right)\left(1 - \frac{x}{2\pi}\right)\left(1 + \frac{x}{2\pi}\right)\cdots = \prod_{n=1}^{\infty} \left(1 - \frac{x^2}{n^2\pi^2}\right).$$

Chú ý là

$$\frac{\sin x}{x} = 1 - \frac{x^2}{3!} + \frac{x^4}{5!} - \frac{x^6}{7!} + \cdots$$

nên so sánh hệ số của $$x^2$$ ở hai vế, ta thu được

$$\frac{1}{6} = \frac{1}{\pi^2} + \frac{1}{4\pi^2} + \frac{1}{9\pi^2} + \cdots$$

Từ đó suy ra

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}.$$

Bằng cách so sánh hệ số của $$x^4$$ ở hai vế, ta thu được

$$\sum_{m < n} \frac{1}{m^2 n^2} = \frac{\pi^4}{120}.$$

Từ đó mà

$$\sum_{n=1}^{\infty} \frac{1}{n^4} = \left(\sum_{n=1}^{\infty} \frac{1}{n^2}\right)^2 - 2 \sum_{m < n} \frac{1}{m^2 n^2} = \frac{\pi^4}{36} - \frac{\pi^4}{60} = \frac{\pi^4}{90}.$$

Chứng minh hoàn tất.

Bằng cách làm tiếp như thế, ta có thể tính được các tổng tiếp theo, ví dụ như

$$\sum_{n=1}^{\infty} \frac{1}{n^6} = \frac{\pi^6}{945}.$$

Một cách tổng quát chúng ta tìm được

$$\sum_{n=1}^{\infty} \frac{1}{n^{2k}} = \frac{(-1)^{k+1} B_{2k} (2\pi)^{2k}}{2(2k)!},$$

với $$B_{2k}$$ là số Bernoulli thứ $$2k$$.

Các tổng $$\sum_{n=1}^{\infty} \frac{1}{n^k}$$, với $$k$$ nguyên dương chính là trường hợp đặc biệt của hàm $$\zeta$$ mang tên Euler-Riemann

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s},$$

một hàm biến số phức. Chuỗi này hội tụ nếu $$\operatorname{Re}(s) > 1$$ nhưng những điểm thú vị nhất lại nằm ở miền $$\operatorname{Re}(s) \le 1$$. Chẳng hạn $$\zeta(-1) = -\frac{1}{12}$$ (Ramanujan), $$\zeta(0) = -\frac{1}{2}$$, $$\zeta(-2) = 0$$.

Giả thiết Riemann, một trong những giả thuyết nổi tiếng nhất đương đại nói rằng mọi không điểm không tầm thường của hàm $$\zeta$$ đều nằm trên đường thẳng $$\operatorname{Re}(s) = \frac{1}{2}$$.

Công thức mà chúng ta đã sử dụng ở lời giải 1 được gọi là công thức tích Euler

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p} \left(\frac{1}{1 - p^{-s}}\right),$$

trong đó tích tính trên tập hợp tất cả các số nguyên tố.

Dưới đây ta sẽ nghiên cứu một chút về $$\zeta(1)$$, tức là tổng

$$\sum_{n=1}^{\infty} \frac{1}{n}.$$

Sự kiện tổng này phân kỳ thì rõ rồi, và có thể chứng minh rất sơ cấp nhờ vào đánh giá sau

$$\frac{1}{n+1} + \frac{1}{n+2} + \cdots + \frac{1}{2n} \ge \frac{n}{2n} = \frac{1}{2}.$$

Từ đó $$S_{2n} - S_n \ge \frac{1}{2}$$ với mọi $$n$$. Suy ra $$S_{2^k} \ge 1 + \frac{k}{2}$$ với mọi $$k$$, suy ra chuỗi phân kỳ. Ở đây như thường lệ ta đặt

$$S_n = \sum_{k=1}^{n} \frac{1}{k},$$

là tổng riêng của chuỗi.

Ta có thể đánh giá kỹ hơn về tổng này bằng cách áp dụng định lý Lagrange cho hàm $$f(x) = \ln x$$ trên đoạn $$[n, n+1]$$. Ta sẽ có

$$\ln(n+1) - \ln(n) = \frac{1}{c}, \quad c \in (n, n+1).$$

Từ đó suy ra

$$\frac{1}{n+1} < \ln(n+1) - \ln(n) < \frac{1}{n}.$$

Cho $$n$$ chạy từ $$1$$ đến $$N$$ rồi cộng lại, ta có

$$S_{N+1} - 1 < \ln(N+1) < S_N.$$

Từ đó suy ra $$S_N > \ln(N+1)$$, suy ra chuỗi phân kỳ.

Cũng từ bất đẳng thức trên, ta suy ra (với $$N > 1$$)

$$0 < S_N - \ln N < 1,$$

hơn nữa

$$(S_N - \ln N) - (S_{N+1} - \ln(N+1)) = \ln(N+1) - \ln N - \frac{1}{N+1} > 0.$$

Từ đây dãy $$S_N - \ln N$$ giảm và bị chặn dưới bởi $$0$$. Do đó dãy có giới hạn, giới hạn này được gọi là hằng số Euler-Mascheroni và ký hiệu là $$\gamma$$ hoặc $$C$$. Ta chứng minh được $$C$$ là số vô tỷ và tính được gần đúng $$C \approx 0{,}577215664901532$$ (thêm nữa cũng được nhưng không cần thiết).

Như vậy ta có công thức $$S_N = \ln N + C + O(1)$$, trong đó $$O(1)$$ ký hiệu đại lượng vô cùng nhỏ so với $$1$$ khi $$n$$ dần đến vô cùng.

Sử dụng công thức này và công thức tích Euler cho $$s = 1$$, ta sẽ chứng minh được một kết quả đẹp đẽ là tổng nghịch đảo của các số nguyên tố là phân kỳ.

**Bài toán 2 (Việt Nam TST 1998).** Cho số nguyên dương $$m > 3$$. Giả sử $$p_1, p_2, \dots, p_k$$ là tất cả các số nguyên tố không vượt quá $$m$$. Chứng minh rằng

$$\sum_{i=1}^{k} \left(\frac{1}{p_i} + \frac{1}{p_i^2}\right) > \ln(\ln m).$$

**Lời giải.** Xét tích

$$\prod_{i=1}^{k} \left(1 + \frac{1}{p_i} + \frac{1}{p_i^2} + \cdots\right).$$

Khi khai triển tích này ra, ta sẽ được các phân số có dạng $$\frac{1}{p_1^{\alpha_1} \cdots p_k^{\alpha_k}}$$ với $$\alpha_i$$ là các số nguyên không âm. Vì $$p_1, p_2, \dots, p_k$$ là tất cả các số nguyên tố không vượt quá $$m$$ nên trong các phân số có dạng nói trên có tất cả các phân số dạng $$\frac{1}{k}$$ với $$k \le m$$. Từ đó ta có

$$\prod_{i=1}^{k} \left(1 + \frac{1}{p_i} + \frac{1}{p_i^2} + \cdots\right) > \sum_{k=1}^{m} \frac{1}{k}.$$

Lấy logarit tự nhiên của hai vế, chú ý rằng

$$\sum_{k=1}^{m} \frac{1}{k} = S_m > \ln m,$$

và

$$1 + \frac{1}{p_i} + \frac{1}{p_i^2} + \cdots = 1 + \frac{1}{p_i - 1},$$

ta có

$$\sum_{i=1}^{k} \ln\left(1 + \frac{1}{p_i - 1}\right) > \ln(\ln m).$$

Để kết thúc phép chứng minh, ta chỉ cần chỉ ra

$$\ln\left(1 + \frac{1}{x - 1}\right) < \frac{1}{x} + \frac{1}{x^2}, \quad \forall x > 2.$$

Xét hàm số

$$f(x) = \frac{1}{x} + \frac{1}{x^2} - \ln\left(1 + \frac{1}{x - 1}\right).$$

Ta có

$$f'(x) = -\frac{1}{x^2} - \frac{2}{x^3} + \frac{1}{x - 1} - \frac{1}{x} = \frac{2 - x}{(x - 1)x^3}.$$

Vậy $$f'(x) < 0$$ với mọi $$x > 2$$, nên $$f$$ là hàm giảm trên $$(2, +\infty)$$. Do đó

$$f(x) > \lim_{x \to \infty} f(x) = 0,$$

với mọi $$x > 2$$.

Với lời giải bài toán trên, bản chất ta đã chứng minh được các định lý sau:

**Định lý 1.** Ta có

$$\sum_{p \le x} \frac{1}{p} = \ln(\ln x) + O(1).$$

**Định lý 2 (Mertens).** Ta có

$$\prod_{p \le x} \left(1 - \frac{1}{p}\right) = \Theta\left(\frac{1}{\ln x}\right).$$

Quay lại với hàm $$\varphi(n)$$. Ở trên ta đã sử dụng hai công thức liên quan đến $$\varphi(n)$$, đó là công thức tính $$\varphi(n)$$ và công thức

$$\sum_{d \mid n} \varphi(d) = n.$$

Công thức thứ hai (đây là kết quả được tìm ra bởi Gauss) đã được chứng minh bằng một phương pháp rất đẹp ở trên, ta bàn thêm ở đây về công thức tính $$\varphi(n)$$ và một số hệ quả của nó:

$$\varphi(n) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right).$$

Cách truyền thống để chứng minh công thức này là chứng minh $$\varphi$$ là hàm nhân tính số học, tức là $$\varphi(mn) = \varphi(m)\varphi(n)$$ với mọi $$m, n$$ nguyên tố cùng nhau. Sau đó thì sử dụng một công thức khá hiển nhiên: $$\varphi(p^k) = p^k - p^{k-1}$$ với $$p$$ là số nguyên tố và $$k$$ là số nguyên dương. Đến đây chỉ cần sử dụng định lý cơ bản của số học nữa là xong.

Bỏ qua các chứng minh này, thay vào đó nêu ra một cách chứng minh tổ hợp cho nó. Gọi $$p_1, p_2, \dots, p_k$$ là các ước nguyên tố của $$n$$, gọi $$A(i)$$ là tập các số nguyên dương nhỏ hơn hay bằng $$n$$ và chia hết cho $$p_i$$, khi đó thì

$$\varphi(n) = n - \left\lvert \bigcup_{i=1}^{k} A_i \right\rvert.$$

Sử dụng công thức bao hàm và loại trừ, ta có

$$\left\lvert \bigcup_{i=1}^{k} A_i \right\rvert = \sum_{i=1}^{k} \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert + \sum_{i < j < t} \lvert A_i \cap A_j \cap A_t \rvert - \cdots$$

Nhưng rõ ràng

$$\lvert A_i \rvert = \frac{n}{p_i}, \quad \lvert A_i \cap A_j \rvert = \frac{n}{p_i p_j}, \dots$$

nên từ đây ta suy ra

$$\varphi(n) = n - \sum_{i=1}^{k} \frac{n}{p_i} + \sum_{i < j} \frac{n}{p_i p_j} - \sum_{i < j < t} \frac{n}{p_i p_j p_t} + \cdots = n \prod_{i=1}^{k} \left(1 - \frac{1}{p_i}\right).$$

Công thức đã được chứng minh.

Điều thú vị là công thức này lại gần như là tương đương với hệ thức

$$\sum_{d \mid n} \varphi(d) = n.$$

Ta sẽ giải thích rõ ở phần sau đây.

Cho $$f$$ là một hàm số học, tức là hàm xác định trên tập hợp các số nguyên dương (và nhận giá trị trong $$\mathbb{C}$$). Khi đó ta có thể định nghĩa hàm tổng theo các ước của $$f$$ như sau:

$$F(n) = \sum_{d \mid n} f(d).$$

Ví dụ nếu $$f(n) = 1$$ thì ta được $$F(n) = \tau(n)$$ – số các ước số của $$n$$; còn nếu $$f(n) = n$$ thì ta được $$F(n) = \sigma(n)$$ – tổng các ước số của $$n$$.

Với hai hàm số $$f$$ và $$g$$, ta định nghĩa tích Dirichlet của hai hàm $$f$$ và $$g$$ như sau:

$$(f * g)(n) = \sum_{d \mid n} f(d) \cdot g\left(\frac{n}{d}\right).$$

Ta cũng xét một số hàm số học đặc biệt như sau:

- Hàm $$\mathbf{1}(n)$$ là hàm bằng $$1$$ với mọi $$n$$ nguyên dương.
- Hàm $$I(n)$$ là hàm bằng $$1$$ với $$n = 1$$ và bằng $$0$$ với mọi $$n > 1$$.
- Hàm $$\mu(n)$$, gọi là hàm Möbius, là hàm bằng $$1$$ nếu $$n = 1$$; bằng $$0$$ nếu $$n$$ có một ước chính phương ($$> 1$$) và bằng $$(-1)^r$$ nếu $$n$$ là tích của $$r$$ số nguyên tố phân biệt.

Ý nghĩa của các hàm đặc biệt này như sau:

$$f * \mathbf{1} = \mathbf{1} * f = F, \quad I * f = f * I = f.$$

Như vậy phép tổng theo các ước chính là phép nhân Dirichlet với $$\mathbf{1}$$. Còn $$I$$ chính là phần tử đơn vị đối với phép nhân Dirichlet. Ta có thể chứng minh dễ dàng rằng tích Dirichlet có tính giao hoán, tính kết hợp và tính phân phối đối với phép cộng. Bây giờ ta quan tâm đến sự tồn tại phần tử nghịch đảo của hàm số theo tích Dirichlet, tức là hàm số $$g$$ sao cho $$f * g = I$$.

Trước hết ta sẽ chứng minh $$\mu$$ là nghịch đảo của $$\mathbf{1}$$. Để chứng minh điều này, ta cần chứng minh

$$\sum_{d \mid n} \mu(d) = 0, \quad n > 1.$$

Thật vậy, nếu $$n > 1$$ có các ước nguyên tố phân biệt là $$p_1, p_2, \dots, p_k$$ thì trong tổng $$\sum_{d \mid n} \mu(d)$$, đa số các số hạng sẽ bằng $$0$$ ngoại trừ $$\mu(1)$$ và $$\mu(d)$$ với $$d$$ là tích của một hay vài thừa số $$p_i$$. Từ đó

$$\sum_{d \mid n} \mu(d) = 1 - k + C_k^2 - C_k^3 + \cdots = (1 - 1)^k = 0.$$

Phép chứng minh hoàn tất. Như vậy $$\mu * \mathbf{1} = I$$. Bây giờ ta sẽ dùng tính chất này để suy ra một công thức rất quan trọng:

**Định lý 3 (Công thức nghịch đảo Möbius).** Nếu $$F = \mathbf{1} * f$$ thì $$f = \mu * F$$; nói cách khác nếu

$$F(n) = \sum_{d \mid n} f(d) \quad \text{thì} \quad f(n) = \sum_{d \mid n} \mu(d) F\left(\frac{n}{d}\right).$$

Điều ngược lại cũng đúng, tức là nếu $$f = \mu * F$$ thì $$F = \mathbf{1} * f$$.

*Chứng minh.* Vì $$F = \mathbf{1} * f$$ nên nhân hai vế cho $$\mu$$, ta được

$$\mu * F = \mu * (\mathbf{1} * f) = (\mu * \mathbf{1}) * f = I * f = f.$$

Phép chứng minh hoàn tất.

Bây giờ ta đi tìm nghịch đảo của hàm số $$f$$ đối với tích Dirichlet. Cho $$f$$ là hàm số học với $$f(1) \neq 0$$. Khi đó xét hàm số $$g$$ được xác định (bằng truy hồi) như sau:

$$g(1) = \frac{1}{f(1)}, \quad g(n) = -\frac{1}{f(1)} \sum_{d \mid n,\, d < n} f\left(\frac{n}{d}\right) g(d).$$

Đặt $$e = f * g$$. Với $$n = 1$$ thì $$e(1) = f(1) \cdot g(1) = 1$$. Với $$n > 1$$ ta có

$$e(n) = \sum_{d \mid n} f\left(\frac{n}{d}\right) g(d) = f(1)g(n) + \sum_{d \mid n,\, d < n} f\left(\frac{n}{d}\right) g(d) = -\sum_{d \mid n,\, d < n} f\left(\frac{n}{d}\right) g(d) + \sum_{d \mid n,\, d < n} f\left(\frac{n}{d}\right) g(d) = 0.$$

Cuối cùng, ta sẽ chứng minh tính chất được đề cập ở phần dẫn nhập cho mục này bằng ngôn ngữ công thức nghịch đảo Möbius.

Trên ngôn ngữ tích Dirichlet, tính chất này được viết dưới dạng $$\varphi * \mathbf{1} = N$$, trong đó $$N$$ là hàm số xác định bởi $$N(n) = n$$ với mọi $$n$$. Theo công thức nghịch đảo Möbius, điều này tương đương với $$\varphi = \mu * N$$. Xét $$\mu * N$$ là tổng

$$\sum_{d \mid n} \mu(d) N\left(\frac{n}{d}\right).$$

Trong tổng này $$\mu(d)$$ sẽ bằng $$0$$ khi $$d$$ có ước chính phương, do đó nếu $$n$$ có các ước nguyên tố là $$p_1, p_2, \dots, p_k$$ thì $$\mu(d)$$ chỉ khác $$0$$ khi $$d = 1$$ hoặc $$d$$ là ước của một số số $$p_i$$, từ đó thì

$$\sum_{d \mid n} \mu(d) N\left(\frac{n}{d}\right) = n - \sum_{i=1}^{k} \frac{n}{p_i} + \sum_{i < j} \frac{n}{p_i p_j} - \sum_{i < j < t} \frac{n}{p_i p_j p_t} + \cdots = \varphi(n).$$

Vậy $$\mu * N = \varphi$$ và ta có điều phải chứng minh.

Bây giờ ta quay lại với mấy đẳng thức kỳ lạ là $$\zeta(-1) = -\frac{1}{12}$$, $$\zeta(0) = -\frac{1}{2}$$, $$\zeta(-2) = 0$$. Viết dưới dạng hàm $$\zeta$$ thì không để ý, nhưng viết lại dưới dạng tổng thì thật kỳ lạ:

$$1 + 2 + 3 + \cdots = -\frac{1}{12}, \quad 1 + 1 + 1 + \cdots = -\frac{1}{2}, \quad 1^2 + 2^2 + 3^2 + \cdots = 0.$$

Ta lập luận như sau. Đặt

$$\begin{aligned}
A &= 1 - 1 + 1 - 1 + 1 - 1 + \cdots \\
B &= 1 - 2 + 3 - 4 + 5 - 6 + \cdots \\
C &= 1 + 2 + 3 + 4 + 5 + 6 + \cdots
\end{aligned}$$

Ta có

$$A = 1 - (1 - 1 + 1 - 1 + \cdots) = 1 - A.$$

Suy ra $$A = \frac{1}{2}$$. Tiếp theo

$$\begin{aligned}
A + B &= (1 - 1 + 1 - 1 + 1 - 1 + \cdots) + (1 - 2 + 3 - 4 + 5 - 6 + \cdots) \\
&= (1 + 1) - (1 + 2) + (1 + 3) - (1 + 4) + (1 + 5) - (1 + 6) + \cdots \\
&= 2 - 3 + 4 - 5 + 6 - 7 + \cdots = 1 - B.
\end{aligned}$$

Suy ra $$B = \frac{1}{4}$$. Cuối cùng ta có

$$\begin{aligned}
C - B &= (1 + 2 + 3 + 4 + 5 + 6 + \cdots) - (1 - 2 + 3 - 4 + 5 - 6 + \cdots) \\
&= (1 - 1) + (2 + 2) + (3 - 3) + (4 + 4) + (5 - 5) + (6 + 6) + \cdots \\
&= 4(1 + 2 + 3 + \cdots) = 4C.
\end{aligned}$$

Suy ra $$3C = -B = -\frac{1}{4}$$. Suy ra $$C = -\frac{1}{12}$$.

Tiếp theo, đặt $$D = 1 + 1 + 1 + 1 + \cdots$$ thì

$$D - A = (1 + 1 + 1 + 1 + \cdots) - (1 - 1 + 1 - 1 + \cdots) = 2(1 + 1 + 1 + 1 + \cdots) = 2D.$$

Suy ra $$D = -A = -\frac{1}{2}$$.

Đây chính là các biến đổi mà Ramanujan đã sử dụng để tìm ra các tổng mà thực ra không... tồn tại (chuỗi tương ứng không hội tụ). Nhưng các con số này đều có những ý nghĩa nhất định.

Lưu ý rằng, bằng cách biến đổi khác đi, ta có thể thu được các giá trị khác cho các tổng nói trên, hay nói mạnh hơn là gần như muốn chúng bằng mấy cũng được.

Xem nhé, ví dụ

$$B = 1 - 2 + 3 - 4 + 5 - 6 + \cdots = (1 - 2) + (3 - 4) + (5 - 6) + \cdots = -1 - 1 - 1 - \cdots = -D = \frac{1}{2}.$$

Còn nếu xét

$$B = 1 + (-2 + 3) + (-4 + 5) + (-6 + 7) + \cdots = 1 + 1 + 1 + 1 + 1 + \cdots = D = -\frac{1}{2}.$$

Bây giờ xét

$$\begin{aligned}
E &= 1^2 - 2^2 + 3^2 - 4^2 + 5^2 - 6^2 + \cdots \\
F &= 1^2 + 2^2 + 3^2 + 4^2 + 5^2 + 6^2 + \cdots
\end{aligned}$$

Thì ta có

$$E = -3 - 7 - 11 - \cdots = -4(1 + 2 + 3 + \cdots) + (1 + 1 + 1 + \cdots) = -4C + D = -\frac{1}{6}.$$

Và $$F - E = 2(2^2 + 4^2 + \cdots) = 8F$$. Suy ra $$F = -\frac{E}{7}$$.

Ta có thể "điều chỉnh" cách tính để $$E = 0$$ và suy ra $$F = 0$$. Nói chung là ta đùa giỡn với các tổng vô hạn một chút.

Thực ra thì những đẳng thức như $$\zeta(-1) = -\frac{1}{12}, \zeta(0) = -\frac{1}{2}, \zeta(-2) = 0$$ đều có những nguồn gốc sâu xa và chặt chẽ của nó dưới góc độ hàm biến số phức (chú ý, một hàm biến phức thì không đơn trị, ví dụ $$\ln(1)$$ không phải chỉ bằng $$0$$ mà bằng $$(2k + 1)\frac{\pi i}{2}$$ với $$k$$ là số nguyên và $$i$$ là đơn vị ảo, $$i^2 = -1$$).

Tuy nhiên, do câu chuyện của chúng ta chỉ xoay quanh những vấn đề sơ cấp hoặc khởi đầu của cao cấp nên chúng ta sẽ không đi quá xa như vậy.

Quay trở lại với hằng số Euler-Mascheroni với định nghĩa là

$$C = \lim_{n \to \infty} \left(1 + \frac{1}{2} + \cdots + \frac{1}{n} - \ln n\right).$$

Ngoại trừ công thức mang tính định nghĩa này, $$C$$ còn xuất hiện trong nhiều công thức tính dưới dạng chuỗi có tốc độ hội tụ mạnh hơn, cho phép chúng ta tính $$C$$ gần đúng nhanh hơn mà không phải tính quá nhiều số hạng. Trong đó có hai công thức có dạng rất giống nhau như sau:

$$\begin{aligned}
C &= \sum_{m=2}^{\infty} (-1)^m \frac{\zeta(m)}{m} \qquad \text{(A.M. Gliksman)}, \\
C &= 2\left(1 - \ln 2 - \sum_{m=1}^{\infty} \frac{\xi(2m+1)}{2m+1}\right), \quad \text{với } \xi(r) = \sum_{i=1}^{\infty} \frac{1}{(2i+1)^r} \qquad \text{(Otto Dunkel)}.
\end{aligned}$$

Ta chứng minh đẳng thức đầu tiên. Đẳng thức thứ hai được chứng minh tương tự. Sử dụng công thức khai triển Taylor

$$\ln(1 + x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \cdots$$

Cho $$x = 1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \dots, \frac{1}{n}$$ rồi cộng lại vế theo vế, ta được

$$\ln(1+1) + \ln\left(1 + \frac{1}{2}\right) + \cdots + \ln\left(1 + \frac{1}{n}\right) = \left(1 + \frac{1}{2} + \cdots + \frac{1}{n}\right) - \frac{1}{2}\left(1 + \frac{1}{2^2} + \cdots + \frac{1}{n^2}\right) + \frac{1}{3}\left(1 + \frac{1}{2^3} + \cdots + \frac{1}{n^3}\right) - \cdots$$

Chú ý là

$$\ln(1+1) + \ln\left(1 + \frac{1}{2}\right) + \cdots + \ln\left(1 + \frac{1}{n-1}\right) = \ln n,$$

nên từ đây ta suy ra

$$1 + \frac{1}{2} + \cdots + \frac{1}{n} - \ln n - \ln\left(1 + \frac{1}{n}\right) = \frac{1}{2}\left(1 + \frac{1}{2^2} + \cdots + \frac{1}{n^2}\right) - \frac{1}{3}\left(1 + \frac{1}{2^3} + \cdots + \frac{1}{n^3}\right) + \cdots$$

Chuyển đẳng thức trên qua giới hạn, ta được điều phải chứng minh.

Đẳng thức thứ hai được chứng minh dựa vào đẳng thức

$$\sum_{i=1}^{\infty} \frac{1}{i(2i + 1)} = 2(1 - \ln 2)$$

và khai triển

$$\ln\left(1 + \frac{1}{n}\right) = \ln\left(1 + \frac{1}{2n+1}\right) - \ln\left(1 - \frac{1}{2n+1}\right) = 2 \sum_{k=1}^{\infty} \frac{1}{(2k - 1)(2n + 1)^{2k-1}}.$$

Hai đẳng thức trên, tuy nhiên không có nhiều ý nghĩa về tính toán, vì thứ nhất còn phải thông qua tính giá trị các hàm $$\zeta$$ và $$\xi$$, và quan trọng hơn tốc độ hội tụ thấp. Ta có một công thức đẹp hơn cho $$C$$, cũng dưới dạng chuỗi, cũng có hàm $$\zeta$$, nhưng có tốc độ hội tụ nhanh hơn đáng kể:

$$C = \ln \frac{4}{\pi} + \sum_{m=2}^{\infty} (-1)^m \frac{\zeta(m)}{2^{m-1} m} \qquad \text{(Euler)}.$$

Chứng minh công thức này, được trình bày dưới đây, được lấy từ bài viết của Jonathan Sondow năm 2005, *Double Integrals for Euler's Constant and $$\frac{\pi}{4}$$ and Analog of Hadjicostas Formula*.

Theo định nghĩa ta có

$$C = \sum_{n=1}^{\infty} \left(\frac{1}{n} - \ln\left(\frac{n+1}{n}\right)\right).$$

Áp dụng công thức khai triển $$\ln(1 + x)$$ cho $$x = 1$$, ta có

$$\sum_{n=1}^{\infty} (-1)^{n-1} \frac{1}{n} = \ln 2.$$

Mặt khác, theo công thức tích Wallis thì

$$\prod_{n=1}^{\infty} \left(\frac{n+1}{n}\right)^{(-1)^{n-1}} = \frac{\pi}{2}.$$

Từ đó mà

$$\sum_{n=1}^{\infty} (-1)^{n-1} \ln\left(\frac{n+1}{n}\right) = \ln \frac{\pi}{2}.$$

Suy ra

$$\sum_{n=1}^{\infty} (-1)^{n-1} \left(\frac{1}{n} - \ln\left(\frac{n+1}{n}\right)\right) = \ln 2 - \ln \frac{\pi}{2} = \ln \frac{4}{\pi}.$$

Từ đó

$$C - \ln \frac{4}{\pi} = 2 \sum_{m=1}^{\infty} \left(\frac{1}{2m} - \ln\left(\frac{2m+1}{2m}\right)\right).$$

Một lần nữa lại sử dụng khai triển

$$\frac{1}{2m} - \ln\left(\frac{2m+1}{2m}\right) = -\sum_{n=2}^{\infty} (-1)^n \frac{1}{n(2m)^n}.$$

Cho $$m = 1, 2, 3, \dots$$ rồi cộng lại, ta có

$$\sum_{m=1}^{\infty} \left(\frac{1}{2m} - \ln\left(\frac{2m+1}{2m}\right)\right) = -\sum_{m=1}^{\infty} \sum_{n=2}^{\infty} (-1)^n \frac{1}{n(2m)^n} = -\sum_{n=2}^{\infty} (-1)^n \frac{1}{n 2^n} \sum_{m=1}^{\infty} \frac{1}{m^n} = -\sum_{n=2}^{\infty} (-1)^n \frac{\zeta(n)}{n 2^n}.$$

Từ đó suy ra

$$C - \ln \frac{4}{\pi} = -2 \sum_{n=2}^{\infty} (-1)^n \frac{\zeta(n)}{n 2^n} = \sum_{n=2}^{\infty} (-1)^{n-1} \frac{\zeta(n)}{n 2^{n-1}}.$$

Và đó chính là điều phải chứng minh.

Bây giờ lại nảy sinh ra công thức tích Wallis. Sao lại có điều kỳ lạ như vậy được nhỉ? Tích của các phân số

$$\frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdots = \frac{\pi}{2}.$$

Một cách gọn hơn, ta có

$$\prod_{n=1}^{\infty} \left(\frac{n+1}{n}\right)^{(-1)^{n-1}} = \prod_{n=1}^{\infty} \frac{4n^2}{4n^2 - 1} = \frac{\pi}{2}.$$

Wallis đã tìm được công thức này bằng cách nào? Hóa ra là ông đã tìm được nó một cách tình cờ, trong khi giải một bài toán tích phân. Cụ thể là tích phân

$$I_n = \int_{0}^{\pi} \sin^n x \, dx.$$

Ta dễ dàng tính được $$I_0 = \pi, I_1 = 2, I_2 = \frac{\pi}{2}$$. Để tính $$I_n$$ một cách tổng quát, ta sẽ sử dụng phương pháp tích phân từng phần để tìm công thức truy hồi.

Đặt $$u = \sin^{n-1} x, dv = \sin x \, dx$$ thì $$du = (n-1)\sin^{n-2} x \cos x \, dx, v = -\cos x$$, khi đó

$$I_n = \left. -\sin^{n-1} x \cos x \right|_0^\pi + (n-1) \int_{0}^{\pi} \sin^{n-2} x \cos^2 x \, dx = (n-1) \int_{0}^{\pi} \sin^{n-2} x (1 - \sin^2 x) \, dx = (n-1)(I_{n-2} - I_n).$$

Từ đó suy ra $$I_n = \frac{n-1}{n} I_{n-2}, \forall n \ge 2$$. Từ đó ta dễ dàng tìm được

$$I_{2n} = \frac{2n-1}{2n} \cdot \frac{2n-3}{2n-2} \cdots \frac{1}{2} \cdot I_0, \qquad I_{2n+1} = \frac{2n}{2n+1} \cdot \frac{2n-2}{2n-1} \cdots \frac{2}{3} \cdot I_1.$$

Chia hai đẳng thức trên vế theo vế, ta được

$$\frac{I_{2n+1}}{I_{2n}} = \left(\prod_{k=1}^{n} \frac{4k^2}{4k^2 - 1}\right) \frac{I_1}{I_0} = \left(\prod_{k=1}^{n} \frac{4k^2}{4k^2 - 1}\right) \frac{2}{\pi}.$$

Chú ý rằng $$\frac{2n}{2n+1} = \frac{I_{2n+1}}{I_{2n-1}} \le \frac{I_{2n+1}}{I_{2n}} \le 1$$ nên $$\lim \frac{I_{2n+1}}{I_{2n}} = 1$$, do đó trong đẳng thức trên, cho $$n$$ dần đến vô cùng, ta thu được điều phải chứng minh.

Trong tạp chí AMM, số tháng 12 năm 2007, có đăng phép chứng minh sơ cấp của Johan Wästlund cho công thức tích Wallis như sau: Ta xét dãy số

$$(s_n): \quad s_1 = 1, \quad s_n = \frac{3}{2} \cdot \frac{5}{4} \cdots \frac{2n - 1}{2n - 2}, \quad \forall n \ge 2.$$

Tích riêng của tích Wallis với số thừa số là số lẻ có thể viết dưới dạng

$$o_n = \frac{2^2 \cdot 4^2 \cdots (2n-2)^2 \cdot 2n}{1 \cdot 3^2 \cdots (2n-1)^2} = \frac{2n}{s_n^2}, \tag{1}$$

trong khi đó tích riêng đó với số thừa số là số chẵn sẽ có dạng

$$e_n = \frac{2^2 \cdot 4^2 \cdots (2n-2)^2}{1 \cdot 3^2 \cdots (2n-3)^2 \cdot (2n-1)} = \frac{2n-1}{s_n^2}. \tag{2}$$

Ta quy ước $$e_1 = 1$$. Rõ ràng là $$e_n < e_{n+1}$$ và $$o_n > o_{n+1}$$. So sánh (1) và (2), ta suy ra $$e_n < o_n$$. Từ đó ta phải có

$$e_1 < e_2 < e_3 < \cdots < o_3 < o_2 < o_1,$$

vì $$\frac{2i}{s_i^2} = o_i \ge o_n$$, $$\frac{2i-1}{s_i^2} = e_i \le e_n$$. Ta suy ra

$$\frac{2i}{o_n} \le s_i^2 \le \frac{2i - 1}{e_n}, \quad 1 \le i \le n. \tag{3}$$

Sẽ tiện lợi nếu quy ước $$s_0 = 0$$, chú ý rằng theo định nghĩa thì (3) đúng cho cả trường hợp $$i = 0$$.

Đặt $$a_n = s_{n+1} - s_n$$ thì $$a_0 = 1$$ và

$$a_n = s_{n+1} - s_n = s_n \left(\frac{2n+1}{2n} - 1\right) = \frac{s_n}{2n} = \frac{1}{2} \cdot \frac{3}{4} \cdots \frac{2n-1}{2n}.$$

Sử dụng các hệ thức $$a_{i+1} = \frac{2i+1}{2(i+1)} a_i, a_{j+1} = \frac{2j+1}{2(j+1)} a_j$$, ta chứng minh được hệ thức

$$a_i a_j = \frac{j+1}{i+j+1} a_i a_{j+1} + \frac{i+1}{i+j+1} a_{i+1} a_j. \tag{4}$$

Nếu ta bắt đầu từ $$a_0^2$$ và áp dụng liên tiếp (4), ta thu được hệ thức

$$1 = a_0 a_n + a_1 a_{n-1} + \cdots + a_n a_0. \tag{5}$$

Tiếp theo là một thiết kế hình học độc đáo: ta chia góc phần tư thứ nhất của mặt phẳng tọa độ thành các hình chữ nhật bằng cách vẽ các đường thẳng $$x = s_n$$ và $$y = s_n$$.

Gọi $$R_{i,j}$$ là hình chữ nhật với góc dưới bên trái $$(s_i, s_j)$$ và góc trên bên phải $$(s_{i+1}, s_{j+1})$$. Diện tích của $$R_{i,j}$$ bằng $$a_i a_j$$. Như vậy đẳng thức (5) khẳng định là tổng diện tích các hình chữ nhật $$R_{i,j}$$ mà $$i + j = n$$ bằng $$1$$. Ta gọi $$P_n$$ là miền đa giác tạo bởi tất cả các hình chữ nhật $$R_{i,j}$$ với $$i + j < n$$, thế thì diện tích của $$P_n$$ bằng $$n$$.

![Miền đa giác P_n tạo bởi các hình chữ nhật R_{i,j}](/public/epsilon/so-19/figures/fig10-1.svg)

Các điểm góc bên ngoài của $$P_n$$ là các điểm $$(s_i, s_j)$$ với $$i + j = n + 1$$ và $$1 \le i, j \le n$$. Theo định lý Pythagore, khoảng cách từ các điểm đó đến gốc tọa độ bằng $$\sqrt{s_i^2 + s_j^2}$$. Theo (3), các khoảng cách này bị chặn trên bởi

$$\sqrt{\frac{2(i+j)}{o_n}} = \sqrt{\frac{2(n+1)}{o_n}}.$$

Tương tự, các điểm góc bên trong của $$P_n$$ là các điểm $$(s_i, s_j)$$ với $$i + j = n$$ và $$0 \le i, j \le n$$. Khoảng cách từ các điểm đó đến gốc tọa độ bị chặn dưới bởi

$$\sqrt{\frac{2(i+j-1)}{e_n}} = \sqrt{\frac{2(n-1)}{e_n}}.$$

Như vậy $$P_n$$ chứa một phần tư đường tròn có tâm tại gốc tọa độ và có bán kính $$\sqrt{\frac{2(n-1)}{e_n}}$$ và chứa trong một phần tư đường tròn có tâm tại gốc tọa độ và có bán kính $$\sqrt{\frac{2(n+1)}{o_n}}$$.

Vì diện tích của một phần tư đường tròn bán kính $$r$$ bằng $$\frac{1}{4}\pi r^2$$, trong khi đó diện tích của $$P_n$$ bằng $$n$$ nên ta có

$$\frac{(n-1)\pi}{2e_n} < n < \frac{(n+1)\pi}{2o_n} \implies \frac{(n-1)\pi}{2n} < e_n < o_n < \frac{(n+1)\pi}{2n}.$$

Từ đây rõ ràng là khi $$n$$ dần đến vô cùng thì cả $$e_n$$ và $$o_n$$ đều dần đến $$\frac{\pi}{2}$$.

Ở trên, ta đã làm việc với các tổng vô hạn như là với các tổng hữu hạn, từ đó mà ra được nhiều kết quả kỳ quái như

$$1 + 2 + 3 + 4 + \cdots = -\frac{1}{12}.$$

Trong mục này, ta sẽ chỉ ra rằng ngay cả với những tổng hội tụ thì việc hoán đổi vị trí các số hạng cũng có thể làm thay đổi giá trị của tổng, thậm chí thay đổi tính hội tụ.

Ví dụ ta đã biết

$$A = 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots = \ln 2.$$

Thế nhưng nếu gom lại thành tổng có dạng

$$B = \left(1 + \frac{1}{3} - \frac{1}{2}\right) + \left(\frac{1}{5} + \frac{1}{7} - \frac{1}{4}\right) + \left(\frac{1}{9} + \frac{1}{11} - \frac{1}{6}\right) + \cdots$$

ta sẽ được một kết quả khác. Thật vậy, tổng riêng thứ $$n$$ của tổng trên sẽ bằng

$$\sum_{k=1}^{n} \left(\frac{1}{4k-3} + \frac{1}{4k-1} - \frac{1}{2k}\right) = \left(1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots + \frac{1}{4n-3} - \frac{1}{4n-2} + \frac{1}{4n-1} - \frac{1}{4n}\right) + \left(\frac{1}{2(n+1)} + \cdots + \frac{1}{4n}\right).$$

Dấu ngoặc thứ nhất bằng tổng riêng thứ $$4n$$ của tổng $$A$$ ban đầu, nên dần đến $$\ln 2$$ còn dấu ngoặc thứ hai sẽ dần đến $$\frac{1}{2}(\ln 2n - \ln n) = \frac{1}{2}\ln 2$$ khi $$n$$ dần đến vô cùng. Do đó $$B = \frac{3}{2}\ln 2$$.

Nếu ta lại gom 3 số hạng dương rồi mới lấy một số hạng âm thành tổng $$C$$:

$$C = \left(1 + \frac{1}{3} + \frac{1}{5} - \frac{1}{2}\right) + \left(\frac{1}{7} + \frac{1}{9} + \frac{1}{11} - \frac{1}{4}\right) + \left(\frac{1}{13} + \frac{1}{15} + \frac{1}{17} - \frac{1}{6}\right) + \cdots$$

thì ta sẽ tính được $$C = \ln 2 + \frac{1}{2}\ln 3$$.

Thậm chí ta có thể gom để mỗi dấu ngoặc đều có giá trị lớn hơn $$1$$ như sau:

$$D = \left(1 + \frac{1}{3} + \frac{1}{5} - \frac{1}{2}\right) + \left(\frac{1}{7} + \frac{1}{9} + \cdots + \frac{1}{79} - \frac{1}{4}\right) + \left(\frac{1}{81} + \cdots + \frac{1}{839} - \frac{1}{6}\right) + \cdots$$

và kết quả là được một dãy phân kỳ.

Điều thú vị là với dãy số

$$E = 1 - \frac{1}{2^2} + \frac{1}{3^2} - \frac{1}{4^2} + \cdots = \frac{\pi^2}{12},$$

thì sự gom số hạng như thế không dẫn đến sự thay đổi tổng. Cụ thể là tổng

$$F = \left(1 + \frac{1}{3^2} - \frac{1}{2^2}\right) + \left(\frac{1}{5^2} + \frac{1}{7^2} - \frac{1}{4^2}\right) + \cdots$$

vẫn bằng $$\frac{\pi^2}{12}$$.

Vấn đề nằm ở chỗ nào? Tại sao với tổng $$A$$ thì có sự thay đổi, còn với tổng $$E$$ thì không? Câu trả lời xin dành cho bạn đọc.

Tôi kết thúc phần này bằng một bài toán mà thầy Đỗ Bá Khang đã ra cho đội tuyển IMO 1983 trong đợt tập huấn vào mùa hè năm 1983.

**Bài toán 3.** Cho chuỗi số $$a_1 + a_2 + a_3 + \cdots$$ hội tụ nhưng không hội tụ tuyệt đối. Chứng minh rằng với mọi số thực $$s$$ cho trước, luôn luôn tìm được một song ánh $$\varphi: \mathbb{N}^* \to \mathbb{N}^*$$ sao cho chuỗi $$a_{\varphi(1)} + a_{\varphi(2)} + a_{\varphi(3)} + \cdots$$ hội tụ và có tổng là $$s$$.

Cuối cùng là một số kết quả liên quan đến những vấn đề nêu trên được nêu ra mà không chứng minh, xem như các bài tập dành cho bạn đọc:

- (a) $$\sum_{k=1}^{n} \left\lfloor \frac{n}{k} \right\rfloor \varphi(k) = \frac{n(n+1)}{2}$$.
- (b) $$\sum_{d \mid n} \frac{\mu^2(d)}{\varphi(d)} = \frac{n}{\varphi(n)}$$.
- (c) $$\sum_{1 \le k \le n,\, (k,n)=1} k = \frac{1}{2} n \varphi(n)$$.
- (d) (Menon, 1965) $$\sum_{1 \le k \le n,\, (k,n)=1} (k - 1, n) = \varphi(n)\tau(n)$$.
- (e) $$\sigma(n) = \sum_{d \mid n} \varphi(d)\tau(n/d)$$, nói cách khác $$\sigma = \varphi * \tau$$.
- (f) $$\sum_{d \mid n} \mu(d)\tau(n/d) = 1$$, nói cách khác $$\mu * \tau = \mathbf{1}$$.
- (g) $$\sum_{d \mid n} \mu(d)\sigma(n/d) = n$$, nói cách khác $$\mu * \sigma = N$$.
- (h) Hàm số học $$f$$ được gọi là nhân tính số học nếu $$f(1) = 1$$ và $$f(mn) = f(m) \cdot f(n)$$, với mọi $$m, n$$ nguyên tố cùng nhau. Tích Dirichlet của hai hàm nhân tính số học là một hàm nhân tính số học. Trường hợp riêng, nếu $$f$$ là hàm nhân tính số học thì hàm tổng theo các ước của nó, tức là $$F(n) = \sum_{d \mid n} f(d)$$ cũng là hàm nhân tính số học.
- (i) Cho $$f$$ là một hàm nhân tính số học và $$n = p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k}$$ là phân tích của $$n$$ ra thừa số nguyên tố. Khi đó
  $$\sum_{d \mid n} \mu(d) f(d) = (1 - f(p_1))(1 - f(p_2)) \cdots (1 - f(p_k)).$$
- (j) Với $$\lvert x \rvert < 1$$ thì
  $$\sum_{n=1}^{\infty} \frac{\varphi(n)x^n}{1 - x^n} = \frac{x}{(1 - x)^2}, \qquad \sum_{n=1}^{\infty} \frac{\varphi(n)x^n}{1 + x^n} = \frac{x(1 + x^2)}{(1 - x^2)^2} \quad \text{(Liouville)}.$$
- (k) Với $$\lvert x \rvert < 1$$ thì
  $$\sum_{n=1}^{\infty} \frac{\mu(n)x^n}{1 - x^n} = x.$$
- (l) $$\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \frac{\varphi(k)}{k} = \frac{6}{\pi^2}$$.
- (m) $$\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \frac{\varphi(k)}{k} \left(\frac{k}{n}\right)^r = \frac{6}{(1 + r)\pi^2}$$.
- (n) *(Chuỗi Dirichlet và tích Dirichlet)* Cho hàm số học $$f$$, khi đó Chuỗi Dirichlet của $$f$$ là hàm số
  $$F(s) = \sum_{n=1}^{\infty} \frac{f(n)}{n^s}.$$
  Giữa chuỗi Dirichlet và tích Dirichlet được định nghĩa ở phần 4 có mối quan hệ sau: Nếu các hàm $$f$$ và $$g$$ có các chuỗi Dirichlet tương ứng là $$F(s), G(s)$$ thì tích Dirichlet $$f * g$$ có chuỗi Dirichlet là $$F(s) \cdot G(s)$$.
- (o) Nếu $$s > 1$$, thì
  $$\sum_{n=1}^{\infty} \frac{\mu(n)}{n^s} = \frac{1}{\zeta(s)}, \qquad \sum_{n=1}^{\infty} \frac{\tau(n)}{n^s} = \zeta^2(s),$$
  và nếu $$s > 2$$, thì
  $$\sum_{n=1}^{\infty} \frac{\sigma(n)}{n^s} = \zeta(s)\zeta(s - 1).$$
