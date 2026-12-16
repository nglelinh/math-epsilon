---
layout: epsilon_article
issue_slug: "so-03"
slug: "13-dinh-ly-buom-kep-doi-voi-tu-giac"
section: "Hình học"
title: "Định lý bướm kép đối với tứ giác"
author: "Nguyễn Ngọc Giang, Trịnh Huy Vũ"
pages: "205–210"
year: 2015
lang: vi
permalink: /epsilon/so-03/dinh-ly-buom-kep-doi-voi-tu-giac/
---

*Nguyễn Ngọc Giang (TP. Hồ Chí Minh), Trịnh Huy Vũ (THPT Chuyên KHTN Hà Nội)*

> **Tóm tắt:** Chúng ta sẽ khám phá chứng minh định lí bướm đơn và định lí bướm kép cho tứ giác. Các kết quả này là mở rộng các kết quả trong [1] của tác giả Zvonko Cerin.

## 1. Định lí bướm đơn đối với tứ giác

Zvonko Cerin [1] đã chứng minh được kết quả sau gọi là định lí bướm đơn đối với tứ giác.

**Định lý 1 (Định lí bướm đơn đối với tứ giác).** Cho $$A'B'C'D'$$ là tứ giác nội tiếp của $$ABCD$$. Giả sử $$ABCD$$ và $$A'B'C'D'$$ cùng chung giao điểm $$I$$ của các đường chéo. $$U$$ và $$V$$ lần lượt là các giao điểm của đường thẳng $$AC$$ với các đường thẳng $$D'A'$$ và $$B'C'$$. Định lí con bướm đối với tứ giác được thiết lập:

$$\frac{AU}{UI}\cdot\frac{IV}{VC} = \frac{AI}{IC}. \qquad (1)$$

Zvonko Cerin cũng đã mở rộng hệ thức $$(1)$$ thành định lí tổng quát sau:

**Định lý 2.** Gọi $$A'B'C'D'$$ là tứ giác nội tiếp của $$ABCD$$. $$E$$ là giao của $$A'C'$$ và $$B'D'$$. $$I$$ là giao của $$AC$$ và $$BD$$. $$U$$ là giao của $$AC$$ và $$D'A'$$. $$V$$ là giao của $$AC$$ và $$B'C'$$. Nếu $$E$$ nằm trên đường thẳng $$AC$$, thì

$$\frac{AU}{UE}\cdot\frac{EV}{VC} = \frac{AI}{IC}. \qquad (2)$$

Cerin chứng minh hệ thức $$(2)$$ bằng phương pháp tọa độ với sự trợ giúp của phần mềm Maple. Cách chứng minh của Cerin có ưu điểm là cách chứng minh có tư duy thuật toán. Nhược điểm của nó là lời giải dài, tính toán phức tạp. Chính vì thế để khắc phục nhược điểm này, chúng tôi đã nghiên cứu và đưa ra cách chứng minh thuần túy hình học.

![Hình minh họa Định lý 2](/public/epsilon/so-03/figures/fig13-1.svg)

**Chứng minh định lý 2.** Đặt $$B'D'$$ cắt $$AB$$ tại $$F$$; $$A'C'$$ cắt $$AD$$ tại $$G$$; $$FG$$ cắt $$AC$$ tại $$H$$; $$FG$$ cắt $$B'C'$$ tại $$J$$, $$A'C'$$ cắt $$BD$$ tại $$M$$.

Xét $$\triangle AFG$$ và $$\triangle CB'C'$$ có $$AC, FB', GC'$$ đồng quy tại $$E$$. Theo định lí Desargues, suy ra $$J, D, B$$ thẳng hàng. Nói cách khác là $$J$$ nằm trên $$BD$$.

Xét tứ giác toàn phần $$AD'EA'FG$$, ta có

$$(HU, AE) = -1 \quad \text{suy ra} \quad \frac{HA}{HE} = \frac{UA}{UE}.$$

Từ đây ta có

$$(HI, AE) = G(HI, AE) = (JI, DM) = C'(JI, DM) = (VI, CE).$$

Suy ra

$$\frac{HA}{HE}\cdot\frac{IE}{IA} = \frac{VC}{VE}\cdot\frac{IE}{IC} \quad \text{suy ra} \quad \frac{AU}{UE}\cdot\frac{EV}{VC} = \frac{AI}{IC}.$$

Đây chính là điều phải chứng minh. $$\square$$

---

## 2. Định lí bướm kép đối với tứ giác

Từ định lí 1, chúng tôi nảy sinh ra ý tưởng mở rộng định lí bướm đơn đối với tứ giác thành định lí bướm kép như sau:

**Định lý 3 (Định lí bướm kép đối với tứ giác).** Cho tứ giác $$ABCD$$. Gọi $$I$$ là giao điểm của hai đường chéo $$AC$$ và $$BD$$. Qua $$I$$ dựng các đường thẳng $$d_1, d_2, d_3$$; $$d'_1, d'_2, d'_3$$ lần lượt cắt các cạnh $$AB, BC, CD, DA$$ tại $$M, R, G$$; $$N, S, H$$; $$P, T, F$$; $$Q, L, J$$. Gọi giao điểm của $$RL, GJ$$; $$ST, HF$$ với $$AC$$ lần lượt là $$U_2, U_3$$; $$V_2, V_3$$. Gọi giao điểm của $$MU_3$$ với $$AD$$ là $$W$$; $$QU_2$$ với $$AB$$ là $$X$$. Gọi giao điểm của $$NV_3$$ với $$DC$$ là $$Z$$; $$PV_2$$ với $$BC$$ là $$Y$$. Gọi giao điểm của $$XW$$ với $$AC$$ là $$U$$; $$YZ$$ với $$AC$$ là $$V$$. Chứng minh rằng

$$\frac{AU}{UI}\cdot\frac{IV}{VC} = \frac{AI}{IC}. \qquad (3)$$

![Hình minh họa Định lý 3](/public/epsilon/so-03/figures/fig13-2.svg)

Chúng tôi mở rộng định lý 3 thành định lý 4 tổng quát hơn như sau:

**Định lý 4.** Cho tứ giác $$ABCD$$. Gọi $$I$$ là giao điểm của hai đường chéo $$AC$$ và $$BD$$. Gọi $$E$$ là điểm bất kì nằm trên $$AC$$. Qua $$E$$ dựng các đường thẳng $$d_1, d_2, d_3$$; $$d'_1, d'_2, d'_3$$ lần lượt cắt các cạnh $$AB, BC, CD, DA$$ tại $$M, R, G$$; $$N, S, H$$; $$P, T, F$$; $$Q, L, J$$. Gọi giao điểm của $$RL, GJ$$; $$ST, HF$$ với $$AC$$ lần lượt là $$U_2, U_3$$; $$V_2, V_3$$. Gọi giao điểm của $$MU_3$$ với $$AD$$ là $$W$$; $$QU_2$$ với $$AB$$ là $$X$$. Gọi giao điểm của $$NV_3$$ với $$DC$$ là $$Z$$; $$PV_2$$ với $$BC$$ là $$Y$$. Gọi giao điểm của $$XW$$ với $$AC$$ là $$U$$; $$YZ$$ với $$AC$$ là $$V$$. Chứng minh rằng

$$\frac{AU}{UE}\cdot\frac{EV}{VC} = \frac{AI}{IC}. \qquad (4)$$

![Hình minh họa Định lý 4](/public/epsilon/so-03/figures/fig13-3.svg)

**Chứng minh định lý 4.** Gọi giao điểm của $$WE$$ và $$BC$$ là $$W_1$$; $$XE$$ cắt $$DC$$ tại $$X_1$$; $$X_1W_1$$ cắt $$YZ$$ tại $$V'$$.

Áp dụng định lí 2 cho tứ giác $$GHFJ$$ nội tiếp tứ giác $$ABCD$$ ta có

$$\frac{AU_3}{U_3E}\cdot\frac{EV_3}{V_3C} = \frac{AI}{IC}. \qquad (5)$$

Áp dụng định lí 2 cho tứ giác $$MW_1PW$$ nội tiếp tứ giác $$ABCD$$ và kết hợp với $$(5)$$, ta suy ra $$P, W_1, V_3$$ thẳng hàng. Hoàn toàn tương tự ta cũng chứng minh được $$N, X_1, V_2$$ thẳng hàng.

Áp dụng định lí Pappus cho 3 cặp điểm thẳng hàng là $$P, Z, X_1$$ và $$N, W_1, Y$$ có $$PW_1$$ cắt $$ZN$$ tại $$V_3$$; $$ZY$$ cắt $$X_1W_1$$ tại $$V'$$; $$PY$$ cắt $$X_1N$$ tại $$V_2$$ nên $$V', V_2, V_3$$ thẳng hàng. Nói cách khác là $$V'$$ nằm trên $$AC$$. Do đó $$V'$$ chính là giao điểm của $$ZY$$ với $$AC$$. Suy ra $$V'$$ trùng $$V$$ hay $$V$$ thuộc $$X_1W_1$$.

Áp dụng định lí 2 cho tứ giác $$XW_1X_1W$$ nội tiếp tứ giác $$ABCD$$ ta thu được

$$\frac{AU}{UE}\cdot\frac{EV}{VC} = \frac{AI}{IC}.$$

Đây là điều phải chứng minh. $$\square$$

**Nhận xét.** Khi $$E \equiv I$$ thì định lí 4 trở thành định lí 3.

---

## Tài liệu tham khảo

1. Zvonko Cerin, *On Butterflies inscribed in a quadrilateral*, Forum Geom., 6 (2006), 241–246.
