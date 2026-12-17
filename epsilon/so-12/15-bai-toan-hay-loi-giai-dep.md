---
layout: epsilon_article
issue_slug: "so-12"
slug: "15-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay — Lời giải đẹp"
author: "Ban Biên tập Epsilon"
pages: "153–154"
year: 2016
lang: vi
permalink: /epsilon/so-12/bai-toan-hay-loi-giai-dep/
---

*Ban Biên tập Epsilon*

## Giới thiệu

Chuyên mục giới thiệu những bài toán chọn lọc cùng lời giải ngắn gọn, tinh tế. Kỳ này chuyên mục trình bày **Bài toán 5 của kỳ thi IMO 2014** (do Luxembourg đề xuất, thuộc phần Số học nhưng lại mang đậm tư duy thuật toán tổ hợp).

## Bài toán chính (IMO 2014, Bài 5)

**Bài toán.** *Với mỗi số nguyên dương $$n$$, Ngân hàng Cape Town phát hành những đồng xu mệnh giá $$\frac{1}{n}$$. Cho một bộ hữu hạn các đồng xu như vậy (không nhất thiết phải có mệnh giá khác nhau) có tổng giá trị không quá $$99 + \frac{1}{2}$$. Chứng minh rằng ta có thể chia các đồng xu này thành $$100$$ nhóm hoặc ít hơn, sao cho mỗi nhóm có tổng giá trị không quá $$1$$.*

Lời giải sử dụng hướng tiếp cận xây dựng thuật toán theo 3 bước:
1. Tổng quát hóa bài toán để quy nạp/rút gọn.
2. "Rút gọn" bộ đồng xu bằng cách ghép các đồng xu nhỏ thành đồng xu lớn hơn có dạng $$\frac{1}{k}$$ và loại bỏ các đồng xu mệnh giá $$1$$.
3. Phân chia các đồng xu lớn vào các nhóm cố định và thực hiện thuật toán tham lam phân phối các đồng xu nhỏ.

**Lời giải.** Ta chứng minh tổng quát: với mọi số nguyên dương $$N$$, mọi bộ hữu hạn các đồng xu có tổng mệnh giá không quá $$N - \frac{1}{2}$$ đều có thể chia thành tối đa $$N$$ nhóm, mỗi nhóm có tổng giá trị không quá $$1$$ (bài toán ban đầu là trường hợp $$N = 100$$).

- **Bước 1 (Ghép xu):** Nếu tồn tại một số đồng xu trong bộ có tổng mệnh giá đúng bằng $$\frac{1}{k}$$ với $$k$$ nguyên dương nào đó, ta ghép chúng lại thành một đồng xu mới mệnh giá $$\frac{1}{k}$$. Nếu bộ mới chia được thỏa yêu cầu thì bộ cũ cũng chia được. Lặp lại thao tác này cho đến khi không thể ghép thêm nữa (số đồng xu giảm nghiêm ngặt sau mỗi bước nên quá trình dừng). Khi đó, với mỗi số nguyên dương chẵn $$k$$, có tối đa một đồng xu mệnh giá $$\frac{1}{k}$$ (nếu có hai đồng thì ghép thành $$\frac{1}{\frac{k}{2}}$$).
- **Bước 2 (Loại bỏ xu mệnh giá $$1$$):** Mỗi đồng xu mệnh giá $$1$$ phải lập thành một nhóm riêng. Nếu có $$d$$ đồng xu mệnh giá $$1$$, ta loại chúng ra khỏi bộ và thay $$N$$ bởi $$N - d$$ (tổng mệnh giá phần còn lại vẫn không quá $$(N - d) - \frac{1}{2}$$). Do đó ta có thể giả sử không còn đồng xu mệnh giá $$1$$.
- **Bước 3 (Phân nhóm và phân phối xu nhỏ):** Với mỗi $$k = 1, 2, \dots, N$$, xếp tất cả các đồng xu mệnh giá $$\frac{1}{2k-1}$$ và $$\frac{1}{2k}$$ vào nhóm $$G_k$$. Vì từ Bước 1 có tối đa một đồng xu mệnh giá $$\frac{1}{2k}$$ và tối đa $$2k - 2$$ đồng xu mệnh giá $$\frac{1}{2k-1}$$ (nếu có $$2k-1$$ đồng thì đã ghép thành $$1$$), tổng giá trị của nhóm $$G_k$$ không vượt quá

  $$(2k - 2) \cdot \frac{1}{2k-1} + \frac{1}{2k} < 1.$$

  Lúc này chỉ còn lại các đồng xu "nhỏ" có mệnh giá nhỏ hơn $$\frac{1}{2N}$$ (tức là $$\frac{1}{m}$$ với $$m \ge 2N + 1$$). Ta phân phối lần lượt từng đồng xu nhỏ vào các nhóm $$G_1, \dots, G_N$$: ở mỗi bước, tổng giá trị tất cả các đồng xu đã xếp trong $$N$$ nhóm cộng với đồng xu nhỏ đang xét không quá $$N - \frac{1}{2}$$, nên tổng giá trị hiện tại trong $$N$$ nhóm nhỏ hơn $$N - \frac{1}{2}$$. Do đó theo nguyên lý Dirichlet phải tồn tại ít nhất một nhóm có tổng giá trị không quá

  $$\frac{N - \frac{1}{2}}{N} = 1 - \frac{1}{2N},$$

  nên ta có thể bỏ thêm đồng xu nhỏ (mệnh giá $$< \frac{1}{2N}$$) vào nhóm đó mà tổng vẫn không vượt quá $$1$$. Lặp lại cho đến hết các đồng xu nhỏ, ta hoàn tất phép chia. $$\square$$

## Bình luận và các bài toán tương tự

Lời giải hoàn toàn sơ cấp nhưng thể hiện tư duy thuật toán tinh tế: dù bài toán đóng gói (bin packing) tổng quát thuộc lớp NP-khó, ràng buộc mệnh giá dạng $$\frac{1}{k}$$ cho phép bước chuẩn bị ghép xu loại bỏ "bùng nổ tổ hợp" không bản chất.

Dưới đây là một số bài toán tương tự sử dụng ý tưởng sắp xếp và điều chỉnh dữ liệu:

**Bài toán 1.** *Có một số hòn đá, mỗi hòn đá có khối lượng không quá $$0.5\text{ kg}$$. Tổng khối lượng các hòn đá không vượt quá $$3\text{ kg}$$. Chứng minh rằng ta có thể chia các hòn đá thành $$4$$ nhóm, mỗi nhóm có tổng khối lượng không vượt quá $$1\text{ kg}$$.*

**Bài toán 2.** *Cho $$50$$ số nguyên dương có tổng bằng $$99$$. Chứng minh rằng với mọi số nguyên dương $$S < 100$$, tồn tại một số số trong các số đó có tổng bằng $$S$$.*

**Bài toán 3.** *Một số tự nhiên $$n$$ thỏa mãn điều kiện: với các số thực bất kỳ $$a_1, a_2, \dots, a_d$$ thỏa mãn $$a_1 + a_2 + \dots + a_d = 2013$$ và $$0 \le a_i \le 1$$ ($$i = 1, \dots, d$$), luôn có một cách chia tập hợp các số thực đó thành $$n$$ tập con đôi một phân biệt (cho phép tập rỗng), sao cho tổng các số trong mỗi tập hợp luôn không vượt quá $$1$$. Hãy tìm số $$n$$ nhỏ nhất thỏa mãn tính chất trên.*

**Bài toán 4.** *Tại một hội nghị quốc tế, các đại biểu tham dự biết ít nhất một trong $$3$$ thứ tiếng Anh, Pháp, Đức. Biết rằng có đúng $$50$$ đại biểu biết tiếng Anh, đúng $$50$$ đại biểu biết tiếng Pháp và đúng $$50$$ đại biểu biết tiếng Đức. Chứng minh rằng có thể chia các đại biểu thành $$5$$ nhóm sao cho trong mỗi nhóm có đúng $$10$$ đại biểu biết tiếng Anh, đúng $$10$$ đại biểu biết tiếng Pháp và đúng $$10$$ đại biểu biết tiếng Đức.*
