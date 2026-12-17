---
layout: epsilon_article
issue_slug: "so-09"
slug: "18-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay lời giải đẹp"
title: "Bài toán hay lời giải đẹp"
author: "Trần Nam Dũng"
pages: "165–166"
year: 2016
lang: vi
permalink: /epsilon/so-09/bai-toan-hay-loi-giai-dep/
---

*Trần Nam Dũng — Đại học Khoa học Tự nhiên - ĐHQG TP.HCM*

## Lời giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập “Bài toán hay – Lời giải đẹp – Đam mê toán học”. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng tôi sẽ giới thiệu với bạn đọc về bài toán số 6 trong đề thi toán quốc tế năm 1995 với những lời giải sau này đã được đưa vào những sách giáo khoa về phương pháp giải toán.

**Bài toán.** *(IMO 1995, bài toán 6)* Cho $$p$$ là số nguyên tố lẻ. Có bao nhiêu tập con $$A$$ gồm $$p$$ phần tử của tập hợp $$\{1, 2, \ldots, 2p\}$$ có tổng các phần tử chia hết cho $$p$$?

**Chứng minh 1.** Đặt $$X = \{1, 2, \ldots, p\}$$, $$Y = \{p + 1, p + 2, \ldots, 2p\}$$. Với tập con $$A \subset X$$ ta định nghĩa phép tịnh tiến theo số $$k$$ là $$k + A = \{y \in X : y \equiv k + x \pmod p, \text{ với } x \in A \text{ nào đó}\}$$. Ta cũng định nghĩa điều tương tự trong $$Y$$.

Bây giờ ta chú ý rằng nếu $$P \subset \{1, 2, \ldots, 2p\}$$ và $$\lvert P \rvert = p$$ thì $$P = X$$, $$P = Y$$ hoặc $$0 < \lvert P \cap X \rvert, \lvert P \cap Y \rvert$$.

Tiếp theo ta xét $$P \neq X, Y$$ và định nghĩa

$$k + P = (k + (P \cap X)) \cup (P \cap Y), \quad k \in X.$$

Chú ý rằng vì $$0 < \lvert P \cap X \rvert < p$$ nên tổng của các phần tử của $$k + P$$ sẽ lấy mọi thặng dư modulo $$p$$, trong đó chỉ có một thặng dư là thỏa mãn bài toán của chúng ta. Ta có thể định nghĩa quan hệ tương đương trên các tập hợp $$P \subset \{1, 2, \ldots, 2p\}$$ với $$p$$ phần tử, $$P \neq X, Y$$ như sau:

$$P \sim Q \iff (P \cap Y = Q \cap Y \quad \text{và} \quad k + P \cap X = Q \cap X, \; k \in X).$$

Quan hệ tương đương này xác định một phân hoạch của họ các tập con $$p$$ phần tử của $$\{1, 2, \ldots, 2p\}$$ khác với $$X$$ và $$Y$$. Mỗi một lớp tương đương của phân hoạch có $$p$$ phần tử và từ mỗi lớp có đúng một phần tử thỏa mãn điều kiện của bài toán.

Suy ra đáp số của bài toán là

$$\frac{C_{2p}^p - 2}{p} + 2.$$

**Chứng minh 2.** Gọi $$\omega$$ là căn nguyên thủy bậc $$p$$ của đơn vị. Khi đó

$$\prod_{i=1}^{2p} (x - \omega^i) = (x^p - 1)^2 = x^{2p} - 2x^p + 1.$$

So sánh hệ số của $$x^p$$ ta có

$$2 = \sum \omega^{i_1 + i_2 + \cdots + i_p} = \sum_{j=0}^{p-1} n_j \omega^j.$$

Trong đó tổng thứ nhất tính theo tất cả các tập con $$p$$ phần tử $$\{i_1, i_2, \ldots, i_p\}$$ của $$\{1, 2, \ldots, 2p\}$$ và $$n_j$$ trong tổng thứ hai là số các tập con sao cho

$$i_1 + i_2 + \cdots + i_p \equiv j \pmod p.$$

Từ đây suy ra rằng $$\omega$$ là nghiệm của

$$G(x) = (n_0 - 2) + \sum_{j=1}^{p-1} n_j x^j,$$

là một đa thức có bậc $$p - 1$$. Vì đa thức tối tiểu của $$\omega$$ trên trường các số hữu tỷ là $$F(x) = 1 + x + \cdots + x^{p-1}$$, cũng có bậc $$p - 1$$. Từ đây suy ra $$G(x)$$ phải có dạng $$k \cdot F(x)$$ với $$k$$ là hằng số. Như thế $$n_0 - 2 = n_1 = n_2 = \cdots = n_{p-1}$$. Vì

$$n_0 + n_1 + \cdots + n_{p-1} = C_{2p}^p,$$

nên từ đây ta suy ra $$n_0 = \frac{C_{2p}^p - 2}{p} + 2$$.

Lời giải thứ nhất, sử dụng phân hoạch và song ánh, thuộc về tác giả bài toán, Marcin Kuczma, trưởng đoàn Ba Lan. Lời giải thứ hai, sử dụng số phức, cụ thể là căn đơn vị, thuộc về Roberto Dvornicich, trưởng đoàn Ý. Nikolay Nikolov, học sinh người Bulgaria đã được trao giải đặc biệt cho lời giải của mình, khá giống với lời giải thứ hai nhưng trình bày cô đọng hơn nữa, chỉ trong 2 dòng. Nikolay đã đoạt 2 huy chương vàng và 1 huy chương bạc trong các kỳ IMO trước đó và tại kỳ IMO năm 1995 đã đoạt giải quán quân với số điểm tuyệt đối. Đoàn Việt Nam năm đó có bạn Ngô Đắc Tuấn giải được bài này.
