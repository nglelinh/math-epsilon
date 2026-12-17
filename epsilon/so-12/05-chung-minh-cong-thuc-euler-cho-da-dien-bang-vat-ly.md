---
layout: epsilon_article
issue_slug: "so-12"
slug: "05-chung-minh-cong-thuc-euler-cho-da-dien-bang-vat-ly"
section: "Toán học & Vật lý"
title: "Chứng minh công thức Euler cho đa diện bằng vật lý"
author: "Đàm Thanh Sơn"
pages: "36–38"
year: 2016
lang: vi
permalink: /epsilon/so-12/chung-minh-cong-thuc-euler-cho-da-dien-bang-vat-ly/
---

*Đàm Thanh Sơn (Đại học Chicago)*

*Bài viết được trích từ bài đăng tại `https://damtson.wordpress.com/2016/10/22/euler-formula/` của tác giả.*

## Giới thiệu

Nhân dịp giải Nobel Vật lý năm 2016 được trao cho Thouless, Haldane và Kosterlitz về các chuyển pha và trạng thái tôpô, tác giả giới thiệu một chứng minh mang màu sắc vật lý cho công thức Euler của đa diện: với một đa diện bất kỳ có số đỉnh $$V$$, số mặt $$F$$ và số cạnh $$E$$, ta luôn có

$$V + F - E = 2.$$

Chẳng hạn với hình lập phương: $$V = 8$$, $$F = 6$$, $$E = 12$$, nên $$8 + 6 - 12 = 2$$.

## Chứng minh bằng mạch điện

Ta dựng một mạng điện từ hình đa diện bằng cách thay mỗi cạnh bởi một điện trở $$1\,\Omega$$ (giá trị điện trở cụ thể không quan trọng, miễn là đồng nhất để đơn giản hóa tính toán). Chọn hai đỉnh bất kỳ $$A$$ và $$B$$ rồi nối hai cực của một nguồn điện vào hai đỉnh này sao cho tổng cường độ dòng điện qua mạch bằng $$1\text{ A}$$.

![Hình 1 — Mạch điện hình lập phương với các điện trở 1 Ω](/public/epsilon/so-12/figures/fig05-1.svg)

Với mỗi cạnh $$AB$$, ký hiệu $$I_{AB}$$ là cường độ dòng điện chạy từ $$A$$ sang $$B$$ (như vậy $$I_{AB} = -I_{BA}$$). Tổng cộng có $$E$$ ẩn số ứng với $$E$$ cạnh. Ta thiết lập hệ phương trình từ hai định luật Kirchhoff:

1. **Phương trình nút (định luật Kirchhoff 1):** Tại mỗi đỉnh $$A$$ có các đỉnh kề $$B, C, D, \dots$$, ta có

   $$I_{AB} + I_{AC} + I_{AD} + \dots = 0 \text{ hoặc } 1 \text{ hoặc } -1,$$

   trong đó vế phải bằng $$1$$ nếu $$A$$ nối cực dương, $$-1$$ nếu $$A$$ nối cực âm, và $$0$$ với các đỉnh còn lại. Có tất cả $$V$$ phương trình dạng này, nhưng khi cộng toàn bộ lại ta thu được đồng nhất thức $$0 = 0$$ (vì mỗi $$I_{AB}$$ đi kèm $$I_{BA} = -I_{AB}$$ ở vế trái, còn vế phải có $$1 + (-1) + 0 = 0$$). Do đó chỉ có $$V - 1$$ phương trình độc lập.

2. **Phương trình vòng theo từng mặt (định luật Kirchhoff 2):** Với mỗi mặt đa giác (chẳng hạn tứ giác $$ABCD$$), do mỗi cạnh có điện trở $$1\,\Omega$$ nên $$I_{AB} = U_A - U_B$$ (hiệu điện thế giữa hai đầu cạnh). Suy ra tổng dòng điện theo chu vi khép kín bằng $$0$$:

   $$I_{AB} + I_{BC} + I_{CD} + I_{DA} = 0.$$

   Có tất cả $$F$$ phương trình tương ứng với $$F$$ mặt. Tuy nhiên, nếu cộng tất cả $$F$$ phương trình này lại (với định hướng nhất quán trên bề mặt đa diện), mỗi cạnh chung của hai mặt được tính hai lần theo hai chiều ngược nhau nên triệt tiêu, cho ra đồng nhất thức $$0 = 0$$. Vì thế chỉ có $$F - 1$$ phương trình loại hai độc lập.

Tổng số phương trình độc lập thu được là $$(V - 1) + (F - 1) = V + F - 2$$. Vì mạch điện vật lý luôn xác định một phân bố dòng điện duy nhất cho $$E$$ ẩn số, số phương trình độc lập phải bằng số ẩn số:

$$V + F - 2 = E \iff V + F - E = 2.$$

Đây chính là công thức Euler cần chứng minh. $$\blacksquare$$
