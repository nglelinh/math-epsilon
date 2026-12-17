---
layout: epsilon_article
issue_slug: "so-06"
slug: "10-moi-lien-he-euclide-afin-va-xa-anh"
section: "Toán học & Olympic"
title: "Mối liên hệ Euclide, Afin và Xạ ảnh qua một bài toán trong sách \"Các phương pháp giải toán qua các kỳ thi Olympic\""
author: "Nguyễn Ngọc Giang (TP. Hồ Chí Minh)"
pages: "89–101"
year: 2015
lang: vi
permalink: /epsilon/so-06/moi-lien-he-euclide-afin-va-xa-anh/
---

**Tóm tắt.** Bài viết đưa ra các cách giải khác nhau cũng như những khám phá và phát triển của một bài toán. Qua đó, thể hiện mối quan hệ biện chứng giữa hình học Euclide, Afin và xạ ảnh.

## 1. Giới thiệu

Chương trình "Gặp gỡ toán học 2015" đã kết thúc tốt đẹp. Ngoài những hoạt động như dạy học, giao lưu thì việc cho ra đời cuốn sách *"Các phương pháp giải toán qua các kỳ thi Olympic"* cũng đã phần nào nói lên sự thành công của chương trình. Với nội dung phong phú, sách đã đề cập đến các phương pháp giải và phát triển tư duy dành cho các em học sinh giỏi. Trong các đề toán ra cho các em học sinh giỏi tôi đặc biệt chú trọng đến bài toán sau:

**Bài toán 1.** ([1], tr. 205). Cho tam giác $$ABC$$. Các điểm $$M, N$$ thuộc $$BC$$. Các điểm $$P, Q$$ theo thứ tự thuộc $$AC, AB$$. Đặt $$O = MP \cap NQ$$, $$K = BO \cap NP$$, $$L = CO \cap MQ$$. Chứng minh rằng: $$AO, BL, CK$$ đồng quy.

Đây là một bài toán hay và gợi lên nhiều suy nghĩ. Vì bài toán chỉ đề cập đến các khái niệm, các tính chất như "tam giác", "đồng quy", "giao điểm" nên bài toán là một bài toán của hình học xạ ảnh. Vì là một bài toán hình học xạ ảnh nên hiển nhiên nó là một bài toán hình học afin và cũng là một bài toán trong hình học Euclide.

Trong bài báo, chúng tôi sẽ đề cập đến mối quan hệ giữa toán sơ cấp và cao cấp qua bài toán. Mối quan hệ đó thể hiện một dạng tư duy rất hay đó là tư duy sáng tạo. Trong thuyết Giáo dục Bloom mới thì tư duy sáng tạo là tư duy cao nhất và khó nhất. Đây là dạng tư duy rất cần thiết không những cho Giáo dục mà còn cho toàn bộ mọi lĩnh vực khoa học và đời sống. Sáng tạo và sáng tạo hơn nữa đó là kim chỉ nam cho mọi hành động của con người trong thế kỉ XXI.

## 2. Các cách giải toán

### 2.1. Phương pháp chiếu xuyên tâm

Đặt $$I = BL \cap CK$$, $$U = BO \cap MQ$$, $$V = CO \cap NP$$. Ta có

$$\begin{aligned}
B(ALOC) &= (QLUM) \\
&= (MULQ) \quad (\text{theo tính chất tỷ số kép của hàng điểm}) \\
&= (PKVN) \quad (\text{xét phép chiếu xuyên tâm } O) \\
&= C(AKOB).
\end{aligned}$$

![Hình minh họa phương pháp chiếu xuyên tâm](/public/epsilon/so-06/figures/hinh-10-1-chieu-xuyen-tam.svg)

Áp dụng định lí: Cho hai chùm $$s, a, b, c$$ và $$s, a', b', c'$$. Khi đó $$(sabc) = (sa'b'c')$$ khi và chỉ khi $$a \cap a', b \cap b', c \cap c'$$ thẳng hàng.

Với $$s = BC, a = BA, a' = CA, b = BL, b' = CK, c = BO, c' = CO$$ thì ta có $$A, I, O$$ thẳng hàng. Vậy $$AO, BL, CK$$ đồng quy. [1]

Ngoài cách giải này ta còn có thể giải bài toán bằng các phương pháp tọa độ. Phương pháp tọa độ có ưu điểm là phương pháp có tính chất thuật toán. Dù việc tính toán trong nhiều bài toán nhiều khi gặp khó khăn nhưng ngày nay ta đã có các phần mềm trợ giúp tính toán nên cách giải bằng phương pháp tọa độ vẫn là cách giải được ưa dùng.

### 2.2. Phương pháp tọa độ khối tâm thuần nhất

Tọa độ khối tâm thuần nhất (Homogeneous barycentric coordinates) là phương pháp tọa độ do Mobius tìm ra. Nội dung của phương pháp như sau. Cho tam giác $$ABC$$, điểm $$P$$ bất kì có tọa độ là bộ ba các số $$(u : v : w)$$ hiểu theo nghĩa đó là hệ các khối tâm $$u$$ tại $$A$$, $$v$$ tại $$B$$, và $$w$$ tại $$C$$ sao cho điểm cân bằng của tam giác tại $$P$$. Các khối tâm tỉ lệ với diện tích tam giác $$PBC, PCA$$ và $$PAB$$. Khi điểm $$P$$ nằm ngoài tam giác, ta sử dụng diện tích có dấu của các tam giác định hướng. Các tọa độ khối tâm thuần nhất của $$P$$ với tam giác tham chiếu $$ABC$$ là bộ ba các số $$(x : y : z)$$ thỏa mãn

$$x : y : z = \Delta PBC : \Delta PCA : \Delta PAB.$$

Ví dụ:
1. Trọng tâm $$G$$ của tam giác có tọa độ khối tâm thuần nhất là $$G = (1 : 1 : 1)$$.
2. Tâm đường tròn nội tiếp $$I$$ có tọa độ khối tâm thuần nhất là $$I = (a : b : c)$$.

Sau đây là lời giải bài toán bằng phương pháp tọa độ khối tâm thuần nhất.

![Hình minh họa phương pháp tọa độ khối tâm thuần nhất](/public/epsilon/so-06/figures/hinh-10-2-toa-do-khoi-tam.svg)

Ta kí hiệu phương trình đường thẳng $$XY$$ có các thành phần tọa độ $$x, y, z$$ là $$XY = [x : y : z]$$.

Phương trình đường thẳng $$MP$$ có tọa độ là

$$\left[ \begin{vmatrix} 0 & 1 \\ 1 & m \end{vmatrix} : \begin{vmatrix} 1 & p \\ m & 0 \end{vmatrix} : \begin{vmatrix} p & 0 \\ 0 & 1 \end{vmatrix} \right] = [1 : mp : -p].$$

Tương tự, phương trình đường thẳng $$NP$$ có tọa độ là

$$[1 : np : -p].$$

Phương trình đường thẳng $$NQ$$ có tọa độ là

$$\left[ \begin{vmatrix} q & 0 \\ 1 & n \end{vmatrix} : \begin{vmatrix} 0 & 1 \\ n & 0 \end{vmatrix} : \begin{vmatrix} 1 & q \\ 0 & 1 \end{vmatrix} \right] = [qn : -n : 1].$$

Tương tự, phương trình đường thẳng $$MQ$$ có tọa độ là

$$[qm : -m : 1].$$

$$O = MP \cap NQ$$ nên tọa độ điểm $$O$$ thỏa mãn hệ phương trình

$$\begin{cases} nqx_1 - nx_2 + x_3 = 0 \\ x_1 + mpx_2 - px_3 = 0 \end{cases}$$

Giải hệ ta có $$O = (p(n-m) : npq+1 : n(1+mpq))$$.

Phương trình đường thẳng $$AO$$ có tọa độ là

$$\left[ \begin{vmatrix} npq+1 & n(1+mpq) \\ 0 & 0 \end{vmatrix} : \begin{vmatrix} n(1+mpq) & p(n-m) \\ 0 & 1 \end{vmatrix} : \begin{vmatrix} p(n-m) & npq+1 \\ 1 & 0 \end{vmatrix} \right] = [0 : n(1+mpq) : -(npq+1)].$$

Phương trình đường thẳng $$BO$$ có tọa độ là

$$\left[ \begin{vmatrix} npq+1 & n(1+mpq) \\ 1 & 0 \end{vmatrix} : \begin{vmatrix} n(1+mpq) & p(n-m) \\ 0 & 0 \end{vmatrix} : \begin{vmatrix} p(n-m) & npq+1 \\ 0 & 1 \end{vmatrix} \right] = [-n(1+mpq) : 0 : p(n-m)].$$

Phương trình đường thẳng $$CO$$ có tọa độ là

$$\left[ \begin{vmatrix} npq+1 & n(1+mpq) \\ 0 & 1 \end{vmatrix} : \begin{vmatrix} n(1+mpq) & p(n-m) \\ 1 & 0 \end{vmatrix} : \begin{vmatrix} p(n-m) & npq+1 \\ 0 & 0 \end{vmatrix} \right] = [npq+1 : p(m-n) : 0].$$

$$K = NP \cap BO$$ nên tọa độ điểm $$K$$ thỏa mãn hệ phương trình

$$\begin{cases} x_1 + npx_2 - px_3 = 0 \\ -n(1+mpq)x_1 + p(n-m)x_3 = 0 \end{cases}$$

Giải hệ ta có

$$K = (np(n-m) : m(npq+1) : n^2(1+mpq)).$$

Phương trình đường thẳng $$CK$$ có tọa độ là $$[m(npq+1) : np(m-n) : 0]$$.

$$L = CO \cap MQ$$ nên tọa độ điểm $$L$$ thỏa mãn hệ phương trình

$$\begin{cases} (npq+1)x_1 + p(m-n)x_2 = 0 \\ mqx_1 - mx_2 + x_3 = 0 \end{cases}$$

Giải hệ ta có

$$L = (p(n-m) : npq+1 : m(1+mpq)).$$

Phương trình đường thẳng $$BL$$ có tọa độ là

$$[-m(1+mpq) : 0 : p(n-m)].$$

Xét định thức

$$\begin{aligned}
\Delta &= \begin{vmatrix} m(npq+1) & np(m-n) & 0 \\ -m(1+mpq) & 0 & p(n-m) \\ 0 & n(1+mpq) & -(npq+1) \end{vmatrix} \\
&= m(npq+1)(-n(1+mpq))p(n-m) + m(1+mpq)np(m-n)(-(npq+1)) \\
&= mnp(npq+1)(1+mpq)(n-m)(-1+1) \\
&= 0.
\end{aligned}$$

Vậy $$BL, CK, AI$$ đồng quy tại một điểm.

### 2.3. Phương pháp tọa độ afin

Các tính toán trong cách giải này được trợ giúp bởi phần mềm Maple XVIII.

![Hình minh họa phương pháp tọa độ afin](/public/epsilon/so-06/figures/hinh-10-3-toa-do-afin.svg)

Xét mục tiêu afin $$\{A; \overrightarrow{AB}, \overrightarrow{AC}\}$$, ta có

$$A = (0; 0), B = (1; 0), C = (0; 1).$$

Phương trình đường thẳng $$BC$$ là

$$(BC): x + y - 1 = 0.$$

$$M, N \in BC$$ nên $$M = (m; 1-m)$$, $$N = (n; 1-n)$$.

$$P \in AC$$ nên tọa độ điểm $$P$$ là $$P = (0; p)$$.

$$Q \in AB$$ nên tọa độ điểm $$Q$$ là $$Q = (q; 0)$$.

Phương trình đường thẳng $$MQ$$ là

$$\frac{x - x_M}{x_M - x_Q} = \frac{y - y_M}{y_M - y_Q}$$

hay

$$(MQ): \frac{x - m}{m - q} - \frac{y - 1 + m}{1 - m} = 0.$$

Tương tự, phương trình đường thẳng $$MP$$ là

$$\frac{x - m}{m} - \frac{y - 1 + m}{1 - m - p} = 0.$$

Phương trình đường thẳng $$NQ$$ là

$$\frac{x - n}{n - q} - \frac{y - 1 + n}{1 - n} = 0.$$

Phương trình đường thẳng $$NP$$ là

$$\frac{x - n}{n} - \frac{y - 1 + n}{1 - n - p} = 0.$$

Vì $$O = MP \cap NQ$$ nên tọa độ của điểm $$O$$ thỏa mãn hệ phương trình

$$\begin{cases} \frac{x - m}{m} - \frac{y - 1 + m}{1 - m - p} = 0 \\ \frac{x - n}{n - q} - \frac{y - 1 + n}{1 - n} = 0 \end{cases}$$

Giải hệ ta có

$$O = \left(-\frac{m(np - nq - pq + q)}{mq - np + pq - m + n - q}; \frac{mnp - mnq - npq - mp + mq + nq + pq - q}{mq - np + pq - m + n - q}\right).$$

Phương trình đường thẳng $$CO$$ là

$$\frac{x(mq - np + pq - m + n - q)}{m(np - nq - pq + q)} - \frac{y - 1}{1 - \frac{mnp - mnq - npq - mp + mq + nq + pq - q}{mq - np + pq - m + n - q}} = 0.$$

Phương trình đường thẳng $$BO$$ là

$$\frac{x - 1}{1 + \frac{m(np - nq - pq + q)}{mq - np + pq - m + n - q}} + \frac{y(mq - np + pq - m + n - q)}{mnp - mnq - npq - mp + mq + nq + pq - q} = 0.$$

$$L = CO \cap MQ$$, nên tọa độ điểm $$L$$ là $$L = (x_L; y_L)$$ với

$$x_L = -\frac{(np - nq - pq + q)m^2}{m^2p - 2mnp + mnq + npq - m^2 + mn - nq},$$

$$y_L = \frac{(m^2p - m^2q - mpq - mp + 2mq + pq - q)n}{m^2p - 2mnp + mnq + npq - m^2 + mn - nq}.$$

$$K = BO \cap NP$$, nên tọa độ điểm $$K$$ là $$K = (x_K; y_K)$$ với

$$x_K = \frac{(mnp - mnq - mpq + mq - np + nq + pq - q)n}{mnp - 2mnq - mpq + n^2q + mn + 2mq - n^2 - np + pq - m + n - q},$$

$$y_K = \frac{-(mn^2p - mn^2q - n^2pq - 2mnp + 2mnq + n^2q + 2npq + mp - mq - 2nq - pq + q)}{mnp - 2mnq - mpq + n^2q + mn + 2mq - n^2 - np + pq - m + n - q}.$$

Phương trình đường thẳng $$CK$$ là

$$-\frac{x(mnp - 2mnq - mpq + n^2q + mn + 2mq - n^2 - np + pq - m + n - q)}{(mnp - mnq - mpq + mq - np + nq + pq - q)n} - \frac{y - 1}{1 + \frac{(mn^2p - mn^2q - n^2pq - 2mnp + 2mnq + n^2q + 2npq + mp - mq - 2nq - pq + q)}{mnp - 2mnq - mpq + n^2q + mn + 2mq - n^2 - np + pq - m + n - q}} = 0.$$

Phương trình đường thẳng $$BL$$ là

$$\frac{x - 1}{1 + \frac{(np - nq - pq + q)m^2}{m^2p - 2mnp + mnq + npq - m^2 + mn - nq}} + \frac{y(m^2p - 2mnp + mnq + npq - m^2 + mn - nq)}{(m^2p - m^2q - mpq - mp + 2mq + pq - q)n} = 0.$$

Phương trình đường thẳng $$AO$$ là

$$AO = -\frac{\left(x + \frac{m(np - nq - pq + q)}{mq - np + pq - m + n - q}\right)(mq - np + pq - m + n - q)}{m(np - nq - pq + q)} - \frac{\left(y - \frac{mnp - mnq - npq - mp + mq + nq + pq - q}{mq - np + pq - m + n - q}\right)(mq - np + pq - m + n - q)}{mnp - mnq - npq - mp + mq + nq + pq - q} = 0.$$

$$I = CK \cap BL$$ nên tọa độ điểm $$I = (x_I; y_I)$$ là

$$x_I = -\frac{(mnp - mnq - mpq + mq - np + nq + pq - q)mn}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq},$$

$$y_I = \frac{n(m^2np - m^2nq - mnpq - m^2p + m^2q - mnp + 2mnq + mpq + npq + mp - 2mq - nq - pq + q)}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq}.$$

Xét hiệu $$\Delta = (x_A - x_I)(y_O - y_I) - (y_A - y_I)(x_O - x_I)$$.

$$\Delta = \left(\frac{(mnp - mnq - mpq + mq - np + nq + pq - q)mn\left(\frac{mnp - mnq - npq - mp + mq + nq + pq - q}{mq - np + pq - m + n - q} - \frac{n(m^2np - m^2nq - mnpq - m^2p + m^2q - mnp + 2mnq + mpq + npq + mp - 2mq - nq - pq + q)}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq}\right)}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq}\right) + \frac{n(m^2np - m^2nq - mnpq - m^2p + m^2q - mnp + 2mnq + mpq + npq + mp - 2mq - nq - pq + q)\left(-\frac{m(np - nq - pq + q)}{mq - np + pq - m + n - q} + \frac{(mnp - mnq - mpq + mq - np + nq + pq - q)mn}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq}\right)}{m^2nq + m^2pq - mn^2p - mnpq + n^2pq - m^2n - m^2p - m^2q + mn^2 + 2mnp - n^2q - npq + m^2 - mn + nq}.$$

Đơn giản hóa $$\Delta$$ bằng lệnh `simplify` của Maple XVIII, ta được $$\Delta = 0$$.

Vậy $$AO, BL, CK$$ đồng quy.

### 2.4. Phương pháp tọa độ xạ ảnh

![Hình minh họa phương pháp tọa độ xạ ảnh](/public/epsilon/so-06/figures/hinh-10-4-toa-do-xa-anh.svg)

Xét mục tiêu xạ ảnh $$\{A, B, C; O\}$$. Ta có:

$$A = (1, 0, 0);\quad B = (0, 1, 0);\quad C = (0, 0, 1).$$

Phương trình đường thẳng $$AB$$ là $$x_3 = 0$$.
Phương trình đường thẳng $$AC$$ là $$x_2 = 0$$.
Phương trình đường thẳng $$BC$$ là $$x_1 = 0$$.
Vì $$M$$ thuộc $$BC$$ nên $$[M] = \lambda[B] + \mu[C]$$ hay ta có hệ phương trình

$$\begin{bmatrix} m_1 \\ m_2 \\ m_3 \end{bmatrix} = \lambda \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} + \mu \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}.$$

Vậy $$M = (0, 1, m)$$.
Tương tự, ta cũng có $$N = (0, 1, n)$$.
Phương trình đường thẳng $$MO$$ có tọa độ là

$$\left[ \begin{vmatrix} 1 & 1 \\ 1 & m \end{vmatrix}, \begin{vmatrix} 1 & 1 \\ m & 0 \end{vmatrix}, \begin{vmatrix} 1 & 1 \\ 0 & 1 \end{vmatrix} \right] = [m-1, -m, 1].$$

Tương tự, phương trình đường thẳng $$NO$$ là $$[n-1, -n, 1]$$.
$$P = MO \cap AC$$ nên tọa độ điểm $$P$$ thỏa mãn hệ phương trình

$$\begin{cases} (m-1)x_1 - mx_2 + x_3 = 0 \\ x_2 = 0 \end{cases}$$

Vậy $$P = (-1, 0, m-1)$$.
$$Q = NO \cap AB$$ nên tọa độ điểm $$Q$$ thỏa mãn hệ phương trình

$$\begin{cases} (n-1)x_1 - nx_2 + x_3 = 0 \\ x_3 = 0 \end{cases}$$

Vậy $$Q = (n, n-1, 0)$$.
Phương trình đường thẳng $$MQ$$ có tọa độ là

$$\left[ \begin{vmatrix} 1 & m \\ n-1 & 0 \end{vmatrix}, \begin{vmatrix} m & 0 \\ 0 & n \end{vmatrix}, \begin{vmatrix} 0 & 1 \\ n & n-1 \end{vmatrix} \right] = [m(1-n), mn, -n].$$

Phương trình đường thẳng $$NP$$ có tọa độ là

$$\left[ \begin{vmatrix} 0 & m-1 \\ 1 & n \end{vmatrix}, \begin{vmatrix} m-1 & -1 \\ n & 0 \end{vmatrix}, \begin{vmatrix} -1 & 0 \\ 0 & 1 \end{vmatrix} \right] = [1-m, n, -1].$$

Phương trình đường thẳng $$BO$$ là $$x_1 - x_3 = 0$$.
Phương trình đường thẳng $$CO$$ là $$x_1 - x_2 = 0$$.
$$K = BO \cap NP$$ nên tọa độ điểm $$K$$ thỏa mãn hệ phương trình

$$\begin{cases} (1-m)x_1 + nx_2 - x_3 = 0 \\ x_1 - x_3 = 0 \end{cases}$$

Vậy $$K = (n, m, n)$$.
$$L = CO \cap MQ$$ nên tọa độ điểm $$L$$ thỏa mãn hệ phương trình

$$\begin{cases} m(1-n)x_1 + mnx_2 - nx_3 = 0 \\ x_1 - x_2 = 0 \end{cases}$$

Vậy $$L = (n, n, m)$$.
Đường thẳng $$BL$$ có tọa độ là

$$\left[ \begin{vmatrix} 1 & 0 \\ n & m \end{vmatrix}, \begin{vmatrix} 0 & 0 \\ m & n \end{vmatrix}, \begin{vmatrix} 0 & 1 \\ n & n \end{vmatrix} \right] = [m, 0, -n].$$

Đường thẳng $$CK$$ có tọa độ là

$$\left[ \begin{vmatrix} 0 & 1 \\ m & n \end{vmatrix}, \begin{vmatrix} 1 & 0 \\ n & n \end{vmatrix}, \begin{vmatrix} 0 & 0 \\ n & m \end{vmatrix} \right] = [-m, n, 0].$$

Đường thẳng $$AI$$ có tọa độ là

$$\left[ \begin{vmatrix} 0 & 0 \\ 1 & 1 \end{vmatrix}, \begin{vmatrix} 0 & 1 \\ 1 & 0 \end{vmatrix}, \begin{vmatrix} 1 & 0 \\ 0 & 1 \end{vmatrix} \right] = [0, -1, 1].$$

Xét định thức

$$\Delta = \begin{vmatrix} m & 0 & -n \\ -m & n & 0 \\ 0 & -1 & 1 \end{vmatrix} = m \cdot n - (-m) \cdot (-n) = 0.$$

Vậy $$AI, BL, CK$$ đồng quy tại một điểm.
