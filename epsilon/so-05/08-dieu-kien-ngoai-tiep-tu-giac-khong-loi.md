---
layout: epsilon_article
issue_slug: "so-05"
slug: "08-dieu-kien-ngoai-tiep-tu-giac-khong-loi"
section: "Hình học"
title: "Điều kiện ngoại tiếp của một tứ giác không lồi và ứng dụng"
author: "Đỗ Thanh Sơn"
pages: "69–74"
year: 2015
lang: vi
permalink: /epsilon/so-05/dieu-kien-ngoai-tiep-tu-giac-khong-loi/
---

*Đỗ Thanh Sơn – THPT chuyên KHTN*

**TÓM TẮT**

Bài báo đưa ra khái niệm tứ giác không lồi ngoại tiếp cùng với một số ứng dụng.

## 1. Mở đầu

Chúng ta đã biết điều kiện ngoại tiếp của một tứ giác lồi. Điều kiện đó được phát biểu như sau:

**Điều kiện cần và đủ.** Một tứ giác lồi ngoại tiếp được một đường tròn khi và chỉ khi tổng độ dài các cặp cạnh đối bằng nhau.

Tuy nhiên trong việc giải toán, nhiều khi ta gặp phải những bài toán khảo sát tính chất tiếp xúc của các cạnh hoặc đường thẳng chứa các cạnh của một tứ giác không lồi với một đường tròn nào đó. Trong những trường hợp như vậy ta không thể sử dụng được điều kiện ngoại tiếp của một tứ giác lồi để khảo sát bài toán.

Nội dung của bài báo này đề cập đến điều kiện "ngoại tiếp" của một tứ giác không lồi có hình dạng được định nghĩa sau đây và ứng dụng nó để giải toán.

## 2. Các định nghĩa

**Định nghĩa 1.** Cho một tứ giác lồi $$ABCD$$ có các cặp cạnh đối không song song. Gọi $$M$$ là giao điểm của các đường thẳng $$AB$$ và $$CD$$, $$N$$ là giao điểm của các đường thẳng $$AD$$ và $$BC$$ (có thể coi $$B$$ nằm giữa $$A$$ và $$M$$; $$D$$ nằm giữa $$A$$ và $$N$$). Hình được tạo bởi các đoạn thẳng liên tiếp nhau $$AM, MC, CN, NA$$ là hình tứ giác lõm. Chúng ta sẽ chỉ khảo sát các vấn đề liên quan đến hình tứ giác này.

Nếu cấu hình trên được xem như một tập hợp gồm tứ giác lồi $$ABCD$$, tam giác $$BCM$$ và tam giác $$CDN$$, thì ta còn gọi nó là *tứ giác toàn phần*.

Để cho tiện, từ bây giờ ta sẽ gọi tứ giác có hình dạng đã được định nghĩa trên đây là tứ giác toàn phần và được ký hiệu là $$ABCDMN$$. Trong ký hiệu này các chữ $$A, B, C, D$$ là đỉnh của một tứ giác lồi, còn các điểm $$M, N$$ là các đỉnh được sinh ra từ các cặp đường thẳng chứa các cạnh đối diện của tứ giác $$ABCD$$ cắt nhau. Cũng vì thế, đôi khi ta còn nói tứ giác toàn phần $$ABCDMN$$ được sinh bởi tứ giác lồi $$ABCD$$.

Các điểm $$A, B, C, D, M, N$$ là đỉnh tứ giác, các đoạn $$AB, BC, CD, DA, AM, MC, CN, ND, AN$$ là cạnh tứ giác. Các đoạn thẳng $$AC, BD, MN$$ là đường chéo tứ giác.

Nếu không có chú thích gì, thì khi nói tới tứ giác toàn phần $$ABCDMN$$ ta hiểu rằng tứ giác đó có cấu hình như đã định nghĩa ở trên.

**Định nghĩa 2.** Ta nói tứ giác toàn phần $$ABCDMN$$ ngoại tiếp đường tròn $$(O)$$, nếu $$(O)$$ là đường tròn nội tiếp trong tứ giác $$ABCD$$. Để cho gọn, khi ta nói tứ giác toàn phần $$ABCDMN$$ ngoại tiếp, ta hiểu rằng tứ giác đó ngoại tiếp một đường tròn.

![Tứ giác toàn phần ngoại tiếp ABCDMN](/public/epsilon/so-05/figures/fig08-01.svg)

*Hình 8.1: Tứ giác toàn phần ngoại tiếp $$ABCDMN$$ và các tiếp điểm $$K, L, E, F$$.*

## 3. Điều kiện ngoại tiếp

**Định lý 1.** Tứ giác toàn phần $$ABCDMN$$ ngoại tiếp khi và chỉ khi

$$AM + CN = AN + CM.$$

*Chứng minh.* Giả sử $$ABCDMN$$ ngoại tiếp. Theo định nghĩa, tồn tại một đường tròn $$(O)$$ nội tiếp trong tứ giác lồi $$ABCD$$. Ta ký hiệu các điểm $$K, L, E, F$$ lần lượt là tiếp điểm của $$(O)$$ và các cạnh tương ứng $$AB, BC, CD, DA$$. Khi đó ta có $$AM = AK + KM$$, $$CN = NL - CL$$, $$AN = AF + FN$$, $$CM = ME - CE$$. Vậy $$AM + CN = AN + CM$$ suy ra

$$AK + KM + NL - CL = AF + FN + ME - CE. \qquad (1)$$

Vì $$AK = AF$$, $$MK = ME$$, $$NF = NL$$, $$CE = CL$$, nên (1) đúng.

Giả sử $$AM + CN = AN + CM$$. Ta cần chứng minh rằng $$ABCD$$ là tứ giác ngoại tiếp. Gọi $$(O)$$ là đường tròn nội tiếp trong $$\triangle MAD$$. Ta chứng minh rằng $$(O)$$ cũng là đường tròn nội tiếp trong $$\triangle NAB$$. Ta ký hiệu $$K, E, F$$ là tiếp điểm của $$(O)$$ với các cạnh tương ứng $$AM, MD, DA$$ của $$\triangle MAD$$. Từ $$N$$ kẻ tới $$(O)$$ tiếp tuyến $$NL$$ khác $$NA$$ ($$L$$ là tiếp điểm). Đường thẳng $$NL$$ cắt $$MD$$ tại $$C'$$ và ta coi $$C$$ nằm giữa $$C'$$ và $$M$$. Theo điều kiện cần ta có $$AM + NC' = AN + MC'$$ suy ra $$AM - AN = MC' - NC'$$ (2). Từ giả thiết ta suy ra $$AM - AN = CM - CN$$ (3).

Từ (2) và (3) ta có $$CM - CN = MC' - NC'$$ suy ra $$CM - CN = CM + CC' - NC'$$ hay $$NC' = C'C + CN$$. Đẳng thức này chứng tỏ rằng $$C$$ và $$C'$$ trùng nhau. Tức là cạnh $$BC$$ tiếp xúc với $$(O)$$. $$\square$$

**Định lý 2.** Tứ giác toàn phần $$ABCDMN$$ ngoại tiếp khi và chỉ khi

$$BM + BN = DM + DN.$$

*Chứng minh.* Ta vẫn sử dụng các ký hiệu như trong chứng minh định lý 1 để chứng minh định lý 2. Giả sử $$ABCDMN$$ ngoại tiếp, khi đó ta có $$BM = MK - BK$$, $$BN = BL + LN$$, $$DM = DE + ME$$, $$DN = NF - DF$$. Rõ ràng $$BM + BN = DM + DN$$ suy ra

$$MK - BK + BL + LN = DE + ME + NF - DF. \qquad (*)$$

Vì $$MK = ME$$, $$NL = NF$$, $$BK = BL$$, $$DE = DF$$, nên (*) đúng.

Ngược lại nếu $$BM + BN = DM + DN$$ ta cần chứng minh $$ABCD$$ ngoại tiếp. Gọi $$(O)$$ là đường tròn nội tiếp $$\triangle MAD$$. Ta kẻ tiếp tuyến $$NL$$ tới $$(O)$$ và khác $$NA$$. Đường thẳng $$NL$$ cắt $$AM$$ tại $$B'$$ và coi $$B$$ nằm giữa $$M$$ và $$B'$$. Theo điều kiện cần ta có $$B'M + B'N = DM + DN$$ suy ra $$B'B + BM + B'N = DM + DN$$. Theo giả thiết ta có $$BM + BN = DM + DN$$. Từ đó ta suy ra $$B'B + BM + B'N = BM + BN$$ hay $$B'B + B'N = BN$$. Đẳng thức này chứng tỏ $$B'$$ trùng với $$B$$. Tức là $$ABCD$$ ngoại tiếp. $$\square$$

## 4. Ứng dụng

Bây giờ ta sẽ chỉ ra ứng dụng của hai định lý trên vào giải toán.

**Bài toán 1.** Đường tròn tâm $$I$$ nội tiếp trong $$\triangle ABC$$ tiếp xúc với các cạnh $$BC, CA, AB$$ lần lượt tại $$M, N, E$$.
- a) Chứng minh rằng các tứ giác $$IMBE$$ và $$IMCN$$ ngoại tiếp.
- b) Chứng minh rằng tiếp tuyến chung trong của hai đường tròn nội tiếp trong các tứ giác trên và khác đường thẳng $$IM$$ đi qua $$A$$.

![Bài toán 1](/public/epsilon/so-05/figures/fig08-02.svg)

*Hình 8.2: Tiếp tuyến chung trong $$AK$$ của $$(O_1)$$ và $$(O_2)$$.*

*Lời giải.*
- a) Rõ ràng ta có $$IM = IE$$ và $$BM = BE$$, nên tứ giác lồi $$IMBE$$ thỏa mãn điều kiện $$IM + BE = IE + BM$$. Từ đó suy ra tứ giác $$IMBE$$ ngoại tiếp. Ta ký hiệu $$(O_1)$$ là đường tròn nội tiếp trong tứ giác đó. Tương tự, ta cũng suy ra tứ giác $$IMCN$$ ngoại tiếp và $$(O_2)$$ là đường tròn nội tiếp tứ giác đó.
- b) Ta thấy rằng $$IM$$ là một tiếp tuyến chung trong của $$(O_1)$$ và $$(O_2)$$. Kẻ qua $$A$$ đường thẳng tiếp xúc với $$(O_2)$$ và khác $$AC$$. Gọi $$K$$ là giao điểm của đường thẳng này với $$IM$$. Ta thấy rằng tứ giác không lồi $$ACMK$$ ngoại tiếp $$(O_2)$$ nên ta có $$AC + MK = AK + MC$$. Để chứng minh $$AK$$ cũng tiếp xúc với $$(O_1)$$ ta cần nghiệm lại điều kiện $$AK + MB = MK + AB$$ hay $$AK - MK = AB - MB$$. Thật vậy, điều kiện $$AC + MK = AK + MC$$ tương đương với

$$AK - MK = AC - MC = (AN + NC) - MC = AN + (NC - MC) = AN = AE = AB - BE = AB - BM.$$

Đây là điều cần chứng minh. Ta cũng thấy rằng $$(O_1)$$ và $$(O_2)$$ khác phía đối với tiếp tuyến chung $$AK$$, nên $$AK$$ là tiếp tuyến chung trong của hai đường tròn. $$\square$$

**Bài toán 2.** Tứ giác $$ABCD$$ ngoại tiếp đường tròn. Trên cạnh $$AB$$ ta lấy điểm $$M$$. Đường thẳng $$CM$$ cắt đường thẳng $$AD$$ tại $$N$$ (ta coi $$A$$ nằm giữa $$D$$ và $$N$$). Gọi $$I, J, K$$ lần lượt là tâm các đường tròn nội tiếp trong các tam giác $$NCD, BMC$$ và $$AMN$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$IJK$$ đi qua $$A$$.

*Lời giải.* Ta thấy rằng đường thẳng $$IK$$ chứa các đường phân giác của các tam giác $$BMC$$ và $$AMN$$ được kẻ từ $$M$$. Đường thẳng $$KI$$ chứa phân giác của $$\widehat{ANM}$$. Ta gọi $$2\alpha = \widehat{ANM}$$, $$2\beta = \widehat{AMN}$$, khi đó ta có $$\widehat{IKJ} = \alpha + \beta$$ (góc ngoài của $$\triangle KMN$$). Mặt khác ta có $$\widehat{BAD} = 2\alpha + 2\beta$$ (góc ngoài của $$\triangle AMN$$). Từ $$A$$ ta kẻ tiếp tuyến $$AT$$ tới đường tròn $$(J)$$ (khác $$AB$$). Gọi $$P$$ là giao điểm của $$AT$$ và $$CM$$. Vì $$(J)$$ nội tiếp trong tứ giác không lồi $$BAPC$$, nên ta có $$AB + CP = BC + AP$$ tương đương $$AB - BC = AP - CP$$. Vì $$ABCD$$ ngoại tiếp, nên $$AB - BC = AD - CD$$. Từ các kết quả trên suy ra $$AP - CP = AD - CD$$ hay $$AP + CD = AD + CP$$. Đẳng thức này chứng tỏ tứ giác lồi $$ADCP$$ ngoại tiếp đường tròn. Tức là $$AT$$ tiếp xúc với $$(I)$$. Do đó tia $$AI$$ là phân giác của $$\widehat{DAP}$$. Xét $$\widehat{IAJ}$$, ta có $$\widehat{IAJ} = \widehat{IAP} + \widehat{PAJ} = \alpha + \beta$$. Do đó $$\widehat{IKJ} = \widehat{IAJ}$$. Hơn nữa các điểm $$K$$ và $$A$$ cùng phía đối với $$IJ$$, nên $$A, J, I, K$$ đồng viên. Đó là điều phải chứng minh. $$\square$$

**Bài toán 3.** Cho tam giác $$ABC$$. Giả sử đường elip $$(E)$$ với các tiêu điểm $$B, C$$ cắt các cạnh $$AB, AC$$ lần lượt tại $$M, N$$. Dựng các tiếp tuyến với $$(E)$$ tại các điểm $$M$$ và $$N$$. Gọi $$I$$ là giao điểm các tiếp tuyến đó. Chứng minh rằng tia $$AI$$ là phân giác của $$\widehat{BAC}$$.

![Bài toán 3](/public/epsilon/so-05/figures/fig08-03.svg)

*Hình 8.3: Elip $$(E)$$ tiêu điểm $$B, C$$ và tứ giác toàn phần $$AMPNBC$$.*

*Lời giải.* Gọi $$P$$ là giao điểm của các đoạn thẳng $$BN$$ và $$CM$$. Trong tứ giác toàn phần $$AMPNBC$$ ta có $$MB + MC = NB + NC$$. Do đó tứ giác này ngoại tiếp. Theo định nghĩa tồn tại một đường tròn nội tiếp trong tứ giác $$AMPN$$. Cần lưu ý rằng $$MI$$ và $$NI$$ là các tia phân giác của các góc tại đỉnh $$M$$ và $$N$$ của tứ giác $$AMPN$$. Vậy thì $$I$$ là tâm đường tròn nội tiếp trong tứ giác $$AMPN$$. Tức là $$AI$$ là tia phân giác của $$\widehat{BAC}$$. $$\square$$

**Bài toán 4.** Cho hai đường tròn $$(O_1)$$ và $$(O_2)$$ có bán kính khác nhau và nằm ngoài nhau. $$T_1T_2$$ và $$T_3T_4$$ là các tiếp tuyến chung trong của hai đường tròn ($$T_1$$ và $$T_3$$ là tiếp điểm thuộc $$(O_1)$$, $$T_2$$ và $$T_4$$ thuộc $$(O_2)$$). Gọi $$O$$ là giao điểm của các đường thẳng $$T_1T_2$$ và $$T_3T_4$$. Trên đoạn $$OT_1$$ ta lấy điểm $$M$$ và $$OT_4$$ lấy điểm $$N$$. Gọi $$MM_1$$ là tiếp tuyến với $$(O_1)$$ khác $$T_1T_2$$, $$MM_2$$ là tiếp tuyến với $$(O_2)$$ khác $$T_1T_2$$, $$NN_1$$ là tiếp tuyến với $$(O_1)$$ khác $$T_3T_4$$, $$NN_2$$ là tiếp tuyến với $$(O_2)$$ khác $$T_3T_4$$. Gọi $$A$$ là giao điểm của $$MM_1$$ và $$NN_1$$, $$B$$ là giao điểm của $$NN_2$$ và $$MM_2$$, $$C$$ là giao điểm của $$MM_2$$ và $$NN_1$$, $$D$$ là giao điểm của $$MM_1$$ và $$NN_2$$. Chứng minh rằng đường thẳng $$AB$$ và các tiếp tuyến chung ngoài của hai đường tròn đồng quy.

Lời giải của ví dụ này được dành cho bạn đọc.

## Tài liệu tham khảo

- [1] Đỗ Thanh Sơn, *Các phép biến hình trong mặt phẳng*, NXBGD 2001.
- [2] Đỗ Thanh Sơn, *Toán nâng cao hình học 11*, NXBGD 2013.
