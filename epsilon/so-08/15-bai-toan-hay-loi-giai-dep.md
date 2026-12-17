---
layout: epsilon_article
issue_slug: "so-08"
slug: "15-bai-toan-hay-loi-giai-dep"
section: "Chuyên mục"
title: "Bài toán hay lời giải đẹp: Định lý Fuss về tứ giác lưỡng tâm"
author: "Trần Nam Dũng"
pages: "151–154"
year: 2016
lang: vi
permalink: /epsilon/so-08/bai-toan-hay-loi-giai-dep/
---

*Trần Nam Dũng (Đại học Khoa học Tự nhiên – ĐHQG TP.HCM)*

## Lời giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Tên của chuyên mục được mượn từ tên nhóm yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập: *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*.

Như chúng ta đều biết, Leonhard Euler đã tìm ra công thức nổi tiếng liên hệ giữa bán kính đường tròn ngoại tiếp $$R$$, bán kính đường tròn nội tiếp $$r$$ và khoảng cách $$d = OI$$ giữa hai tâm trong một tam giác:

$$d^2 = R^2 - 2Rr.$$

Còn Nicolaus Fuss — học trò và người bạn của Euler — đã tìm ra một công thức tương tự nhưng đẹp không kém cho **tứ giác lưỡng tâm** (tứ giác vừa nội tiếp một đường tròn, vừa ngoại tiếp một đường tròn khác). Ông cũng mở rộng được các công thức cho ngũ giác, lục giác, bát giác lưỡng tâm,...

## Định lý Fuss

![Tứ giác lưỡng tâm ABCD với đường tròn ngoại tiếp (O, R) và nội tiếp (I, r)](/public/epsilon/so-08/figures/fig15-1.svg)

**Bài toán.** *Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn $$(I; r)$$ và nội tiếp đường tròn $$(O; R)$$. Đặt $$d = OI$$. Chứng minh rằng:*

$$\frac{1}{(R - d)^2} + \frac{1}{(R + d)^2} = \frac{1}{r^2}.$$

**Chứng minh.** Gọi $$K, L$$ lần lượt là tiếp điểm của $$(I; r)$$ lên $$AB, BC$$. Do tứ giác $$ABCD$$ nội tiếp nên $$\widehat{A} + \widehat{C} = 180^\circ$$, suy ra:

$$\widehat{BAI} + \widehat{ICB} = \frac{\widehat{A} + \widehat{C}}{2} = 90^\circ.$$

Chú ý rằng $$IK = IL = r$$, nên hai tam giác vuông $$\triangle AIK$$ và $$\triangle CIL$$ có thể ghép lại dọc theo cạnh bằng $$r$$ thành một tam giác vuông lớn có hai cạnh góc vuông là $$AI$$ và $$CI$$, cạnh huyền là $$AK + CL$$ và đường cao ứng với cạnh huyền bằng $$r$$.

Tính diện tích tam giác ghép đó theo hai cách:

$$r(AK + CL) = AI \cdot CI.$$

Mặt khác, theo định lý Pythagore trong tam giác vuông này:

$$(AK + CL)^2 = AI^2 + CI^2.$$

Từ hai đẳng thức trên suy ra:

$$r^2(AI^2 + CI^2) = AI^2 \cdot CI^2 \iff \frac{1}{r^2} = \frac{1}{AI^2} + \frac{1}{CI^2}.$$

Giả sử $$AI, CI$$ cắt đường tròn $$(O; R)$$ lần lượt tại $$F, E$$. Vì $$AI, CI$$ là phân giác trong của $$\widehat{A}, \widehat{C}$$ nên $$F, E$$ là điểm chính giữa hai cung $$BD$$, suy ra $$EF$$ là một đường kính của $$(O; R)$$.

Theo công thức đường trung tuyến trong $$\triangle EFI$$ (với $$O$$ là trung điểm $$EF$$):

$$EI^2 + FI^2 = 2IO^2 + \frac{EF^2}{2} = 2(d^2 + R^2).$$

Theo tính chất phương tích của điểm $$I$$ đối với $$(O; R)$$:

$$AI \cdot FI = CI \cdot EI = R^2 - d^2.$$

Do đó:

$$\frac{1}{r^2} = \frac{1}{AI^2} + \frac{1}{CI^2} = \frac{FI^2 + EI^2}{(R^2 - d^2)^2} = \frac{2(R^2 + d^2)}{(R^2 - d^2)^2} = \frac{(R + d)^2 + (R - d)^2}{(R^2 - d^2)^2} = \frac{1}{(R + d)^2} + \frac{1}{(R - d)^2}. \quad \blacksquare$$

## Hệ quả

Từ định lý Fuss, ta suy ra ngay bất đẳng thức $$R \ge r\sqrt{2}$$ trong mọi tứ giác lưỡng tâm:

$$\frac{1}{r^2} = \frac{1}{(R + d)^2} + \frac{1}{(R - d)^2} \ge \frac{2}{\sqrt{(R + d)^2(R - d)^2}} = \frac{2}{R^2 - d^2} \ge \frac{2}{R^2},$$

nên $$R \ge r\sqrt{2}$$. Đẳng thức xảy ra khi $$d = 0$$, khi đó dễ dàng chứng minh $$ABCD$$ là hình vuông. Định lý này cũng cho điều kiện cần và đủ về vị trí tương đối giữa $$(I; r)$$ và $$(O; R)$$ để tồn tại một tứ giác lưỡng tâm (theo định lý đóng kín Poncelet).
