---
layout: epsilon_article
issue_slug: "so-02"
slug: "11-bat-dang-thuc-shapiro"
section: "Chuyên mục"
title: "Bất đẳng thức Shapiro"
author: "A. Khabrov, I. Bogdanov, V. Bugaenko, K. Kuiumdjan, K. Kokhas, A. Skopenkov, G. Chelnokov"
pages: "121–124"
year: 2015
lang: vi
permalink: /epsilon/so-02/bat-dang-thuc-shapiro/
---

*Trích đề toán từ Cuộc thi toán giữa các thành phố, năm 2004. Được đề nghị và giới thiệu bởi A. Khabrov, I. Bogdanov, V. Bugaenko, K. Kuiumdjan, K. Kokhas, A. Skopenkov, G. Chelnokov.*

## 1. Bất đẳng thức Shapiro

Tháng 10/1954, trong Tạp chí *American Mathematical Monthly* xuất hiện bài toán của nhà toán học Mỹ Harold Shapiro: Với các số dương $$x_1, x_2, \dots, x_n$$, hãy chứng minh bất đẳng thức

$$\frac{x_1}{x_2 + x_3} + \frac{x_2}{x_3 + x_4} + \dots + \frac{x_{n-1}}{x_n + x_1} + \frac{x_n}{x_1 + x_2} \ge \frac{n}{2}, \qquad (1)$$

với dấu bằng xảy ra khi và chỉ khi tất cả các mẫu số bằng nhau.

Trong tạp chí *Monthly*, khác với các tạp chí khác, ví dụ như *Kvant* hay *Toán học và tuổi trẻ*, cho phép đăng cả các bài toán mà chưa có ai giải được, và điều này không được báo trước cho độc giả. Và lần này cũng vậy. Tác giả bài toán khi gửi bài chỉ có lời giải cho $$n = 3$$ và $$4$$.

Trong các bài toán đề nghị dưới đây, thay vì đòi hỏi tính dương của tất cả các $$x_k$$, ta chỉ yêu cầu các số $$x_k$$ là không âm và tất cả các mẫu số khác $$0$$. Nếu như bất đẳng thức đúng cho các số dương thì từ đó có thể suy ra bất đẳng thức cho các số không âm làm cho các mẫu số khác $$0$$. Đặt:

$$f(x_1, x_2, \dots, x_n) = \frac{x_1}{x_2 + x_3} + \frac{x_2}{x_3 + x_4} + \dots + \frac{x_{n-1}}{x_n + x_1} + \frac{x_n}{x_1 + x_2}.$$

1. Chứng minh bất đẳng thức (1) cho $$n = 3, 4, 5, 6$$.
2. Chứng minh rằng bất đẳng thức (1) không đúng:
   a) cho $$n = 20$$;
   b) cho $$n = 14$$;
   c) cho $$n = 25$$.
3. Chứng minh bất đẳng thức (1) đúng cho các dãy đơn điệu.
4. Chứng minh rằng nếu bất đẳng thức (1) không đúng với $$n = m$$ thì nó cũng không đúng cho $$n = m + 2$$.
5. Chứng minh rằng nếu bất đẳng thức (1) không đúng với $$n = m$$, trong đó $$m$$ là số tự nhiên lẻ, thì nó cũng không đúng với mọi $$n$$ lớn hơn $$m$$.
6. Chứng minh rằng bất đẳng thức (1) đúng với $$n = 8, 10, 12$$ và $$n = 7, 9, 11, 13, 15, 17, 19, 21, 23$$. Theo mệnh đề 4, để thực hiện điều này, ta chỉ cần chứng minh cho hai trường hợp $$n = 12$$ và $$n = 23$$.
7. Chứng minh rằng $$f(x_1, x_2, \dots, x_n) + f(x_n, x_{n-1}, \dots, x_1) \ge n$$.
8. Giả sử rằng tại điểm $$a_1, \dots, a_n > 0$$, hàm số $$f(x_1, x_2, \dots, x_n)$$ đạt cực tiểu địa phương.
   a) Nếu $$n$$ chẵn, chứng minh rằng $$f(a_1, a_2, \dots, a_n) = \frac{n}{2}$$.
   b) (*) Chứng minh mệnh đề tương tự cho $$n$$ lẻ.
   c) Sử dụng a), b), chứng minh bất đẳng thức (1) cho $$n = 7$$ và $$n = 8$$.
9. Chứng minh bất đẳng thức $$f(x_1, x_2, \dots, x_n) \ge c n$$ cho các giá trị sau của hằng số $$c$$:
   a) $$c = \frac{1}{4}$$;
   b) $$c = \sqrt{2} - 1$$;
   c) $$c = \frac{5}{12}$$.

Khi cuộc thi diễn ra, các thí sinh đã giải quyết khá tốt các bài toán đề nghị ở mục 1, và Ban tổ chức đã quyết định bổ sung hai bài toán sau, thực chất là chứng minh một kết quả rất mạnh của V. Drinfeld về bất đẳng thức Shapiro (kết quả mạnh nhất cho các đánh giá dạng 9).

10. a) Với mọi số nguyên dương $$n$$, tồn tại số $$q_n > 1$$, sao cho với mọi số thực $$x_1, x_2, \dots, x_n$$ thuộc đoạn $$\left[\frac{1}{q_n}, q_n\right]$$ bất đẳng thức (1) đúng.
    b) (*) Tồn tại hay không số $$q > 1$$, sao cho với mọi số nguyên dương $$n$$ và với mọi $$x_i \in \left[\frac{1}{q}, q\right]$$ bất đẳng thức (1) đúng?

11. Gọi $$S = f(x_1, x_2, \dots, x_n)$$ là vế trái của bất đẳng thức Shapiro. Ký hiệu $$a_1, a_2, \dots, a_n$$ là các số $$\frac{x_1}{x_2}, \frac{x_2}{x_3}, \dots, \frac{x_{n-1}}{x_n}, \frac{x_n}{x_1}$$ được xếp theo thứ tự tăng dần.
    a) Chứng minh rằng

    $$S \ge \frac{1}{a_1(1 + a_n)} + \frac{1}{a_2(1 + a_{n-1})} + \dots + \frac{1}{a_n(1 + a_1)};$$

    b) Đặt:

    $$b_k = \begin{cases} \dfrac{1}{a_k a_{n+1-k}}, & a_k a_{n+1-k} \ge 1, \\[6pt] \dfrac{2}{\sqrt{a_k a_{n+1-k}} + a_k a_{n+1-k}}, & a_k a_{n+1-k} < 1. \end{cases}$$

    Chứng minh rằng $$2S \ge b_1 + b_2 + \dots + b_n$$.

    c) Gọi $$g$$ là hàm lồi lớn nhất không vượt quá các hàm $$e^{-x}$$ và $$2\left(e^x + e^{\frac{x}{2}}\right)^{-1}$$. Chứng minh rằng

    $$2S \ge g(\ln a_1 a_n) + g(\ln a_2 a_{n-1}) + \dots + g(\ln a_n a_1) \ge n \cdot g(0).$$

    d) Chứng minh rằng với mọi $$\lambda > \frac{1}{2} \cdot g(0)$$, tồn tại số nguyên dương $$n$$ và các số dương $$x_1, x_2, \dots, x_n$$, sao cho $$S \le \lambda n$$.

## 2. Các bất đẳng thức hữu dụng liên quan

Chứng minh các bất đẳng thức dưới đây với điều kiện tất cả các số $$x_k$$ dương. Hãy kiểm tra rằng các hằng số được in đậm không thể thay thế bằng các số lớn hơn (với mỗi $$n$$).

1. **Bất đẳng thức Mordell.**
   a) Với mọi số không âm $$x_1, x_2, \dots, x_n$$, ta có bất đẳng thức

   $$\left(\sum_{k=1}^n x_k\right)^2 \ge \min\left\{\frac{n}{2}, \mathbf{3}\right\} \cdot \sum_{k=1}^n x_k (x_{k+1} + x_{k+2}).$$

   b) Hãy xác định với những giá trị không âm nào của $$x_1, \dots, x_n$$, bất đẳng thức Mordell trở thành đẳng thức.

2. Với mọi số thực không âm $$x_1, x_2, \dots, x_n$$, hãy chứng minh bất đẳng thức sau:

   $$\left(\sum_{k=1}^n x_k\right)^2 \ge \min\left\{\frac{n}{3}, \mathbf{\frac{8}{3}}\right\} \cdot \sum_{k=1}^n x_k (x_{k+1} + x_{k+2} + x_{k+3}).$$

3. a) Với $$n \le 8$$, hãy chứng minh bất đẳng thức

   $$\frac{x_1}{x_2 + x_3 + x_4} + \frac{x_2}{x_3 + x_4 + x_5} + \dots + \frac{x_n}{x_1 + x_2 + x_3} \ge \frac{n}{3}.$$

   b) (*) Bất đẳng thức trên còn đúng với giá trị nào khác của $$n$$ hay không?

4. $$(x_1 + x_2 + \dots + x_n)^2 \ge \mathbf{4}(x_1 x_2 + x_2 x_3 + \dots + x_n x_1), \quad \forall n \ge 4.$$

5. $$\sum_{k=1}^n \frac{x_k}{x_{k+1} + x_{k+2}} \ge \sum_{k=1}^n \frac{x_{k+1}}{x_k + x_{k+1}}.$$

6. $$\frac{x_1}{x_n + x_2} + \frac{x_2}{x_1 + x_3} + \dots + \frac{x_{n-1}}{x_{n-2} + x_n} + \frac{x_n}{x_{n-1} + x_1} \ge \mathbf{2}, \quad \forall n \ge 4.$$

7. $$\frac{x_1 + x_2}{x_1 + x_3} + \frac{x_2 + x_3}{x_2 + x_4} + \dots + \frac{x_{n-1} + x_n}{x_{n-1} + x_1} + \frac{x_n + x_1}{x_n + x_2} \ge \mathbf{4}, \quad \forall n \ge 4.$$

8. $$\frac{x_1}{x_n + x_3} + \frac{x_2}{x_1 + x_4} + \dots + \frac{x_{n-1}}{x_{n-2} + x_1} + \frac{x_n}{x_{n-1} + x_2} \ge \mathbf{3}, \quad n \ge 6.$$

9. $$\frac{x_1 + x_2}{x_1 + x_4} + \frac{x_2 + x_3}{x_2 + x_5} + \dots + \frac{x_n + x_1}{x_n + x_3} \ge \mathbf{6}, \quad \forall n \ge 6.$$

10. $$\frac{x_1 + x_2}{x_1 + x_4} + \frac{x_2 + x_3}{x_2 + x_5} + \dots + \frac{x_{2004} + x_1}{x_{2004} + x_3} \ge \mathbf{6}.$$

11. $$\frac{x_1}{x_n + x_4} + \frac{x_2}{x_1 + x_5} + \dots + \frac{x_n}{x_{n-1} + x_3} \ge \mathbf{4}, \quad \text{với } n > 5,\ n \text{ chẵn}.$$

12. $$\sum_{k=1}^n \left[\frac{x_k^2}{x_{k+1}^2 - x_{k+1} x_{k+2} + x_{k+2}^2}\right] \ge \frac{n+1}{2}.$$
