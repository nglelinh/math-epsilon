---
layout: epsilon_article
issue_slug: "so-18"
slug: "17-mot-tong-quat-cho-dinh-ly-musselman"
section: "Hình học"
title: "Một tổng quát cho định lý Musselman"
author: "Trần Quang Hùng"
pages: "166–169"
year: 2020
lang: vi
permalink: /epsilon/so-18/mot-tong-quat-cho-dinh-ly-musselman/
---

*Trần Quang Hùng, Hà Nội*

**Tóm tắt.** Bài báo này đưa ra một tổng quát cho định lý Musselman, cùng với chứng minh hình học.

Trong [1, 2] đề cập tới một định lý của Musselman:

**Định lý 1.** Cho tam giác $$ABC$$ có tâm đường tròn ngoại tiếp $$O$$. Ký hiệu $$A^*, B^*, C^*$$ là đối xứng của $$A, B, C$$ qua các cạnh $$BC, CA, AB$$. Thì các đường tròn ngoại tiếp tam giác $$AOA^*, BOB^*, COC^*$$ cắt nhau tại điểm nghịch đảo qua đường tròn ngoại tiếp tam giác $$ABC$$ điểm đẳng giác của tâm đường tròn chín điểm.

Trong đợt tập huấn cho đội tuyển toán Việt Nam tham dự kỳ thi Olympic toán quốc tế năm 2006, tác giả bài viết sử dụng một bài toán và lời giải trong [4]. Trong quá trình sử dụng bài toán này, tác giả có phát triển thêm bài toán đó thành hai ý 1) và 2) (ở định lý dưới đây). Điều thú vị là việc phát triển đó lại vô tình tạo ra một mở rộng thú vị cho Định lý 1. Hơn nữa, khi tác giả ra đề cho các em ở đội tuyển năm ấy, tác giả lại nhận được sự đóng góp nhiệt tình của nhiều thành viên đội tuyển với những lời giải thú vị khác nhau. Cuối cùng nhờ có sự cần mẫn và nhiệt tình biên tập của bạn **Ngô Quang Dương** học trò của tác giả ở chuyên toán K48 THPT chuyên KHTN, tác giả đã hoàn thành bài viết này. Xin giới thiệu lại với bạn đọc tạp chí Epsilon, bài toán đó dưới dạng định lý như sau:

**Định lý 2.** Cho tam giác $$ABC$$ có $$P, Q$$ là hai điểm đẳng giác. $$PA, PB, PC$$ cắt các đường tròn $$(PBC), (PCA), (PAB)$$ lần lượt tại $$X, Y, Z$$ khác $$P$$. $$XQ, YQ, ZQ$$ cắt $$YZ, ZX, XY$$ theo thứ tự tại $$U, V, W$$. Khi đó

i) các đường thẳng $$AU, BV, CW$$ đồng quy tại một điểm ký hiệu là $$T$$.

ii) sáu đường tròn $$(AQX), (BQY), (CQZ), (AYZ), (BXZ), (CXY)$$ có một điểm chung $$S$$ chính là đẳng giác của $$T$$ trong tam giác $$ABC$$.

![Hình 1. Minh họa Định lý 2, ý i)](/public/epsilon/so-18/figures/fig17-1.svg)

**Chứng minh.** i) Ta có $$\angle BAZ = \angle BPZ = \angle CPY = \angle CAY$$ và $$\angle AZB = \angle APY = \angle ACY$$ nên $$\triangle ABZ \sim \triangle AYC$$ (g.g). Lại có $$\angle QAC = \angle XAB$$ và $$\angle ACQ = \angle PCB = \angle PXB = \angle AXB$$ nên $$\triangle AQC \sim \triangle ABX$$ (g.g). Từ hai cặp tam giác đồng dạng trên dẫn đến $$AB \cdot AC = AY \cdot AZ = AQ \cdot AX$$. Suy ra $$\triangle AZQ \sim \triangle AXY$$ (cạnh-góc-cạnh) nên $$\angle AQZ = \angle AYW$$, dẫn tới $$(QYW)$$ đi qua $$A$$. Tương tự, $$(QZV)$$ đi qua $$A$$, theo định lý Miquel, $$(XZW)$$ và $$(XYV)$$ cũng đi qua $$A$$.

(Phần chứng minh trên dựa trên ý tưởng của em **Phạm Nguyễn Mạnh**)

Ta lại có

$$(AV, AW) = (AV, AQ) + (AQ, AW) = (ZV, ZQ) + (YQ, YW) = (XZ, XY) + (QY, QZ) \pmod{\pi}.$$

Tương tự ta có liên hệ

$$(BW, BU) = (YX, YZ) + (QZ, QX) \pmod{\pi}, \qquad (CU, CV) = (ZY, ZX) + (QX, QY) \pmod{\pi}.$$

Suy ra

$$0 = (AV, AW) + (BW, BU) + (CU, CV) = (UC, UB) + (VA, VC) + (WB, WA) \pmod{\pi}$$

nên $$(UBC), (VCA), (WAB)$$ đồng quy tại một điểm $$T$$.

Theo trên, ta đã chỉ ra $$(XZW), (XYV), (QYW), (QZV)$$ đi qua $$A$$ nên bằng cộng góc ta có được $$\triangle ABV \sim \triangle AWC$$ (g.g). Tương tự, $$\triangle BCW \sim \triangle BUA$$ và $$\triangle CAU \sim \triangle CVB$$. Do các cặp tam giác trên đồng dạng cùng hướng nên ta cũng có $$\triangle CAV \sim \triangle CUB$$.

$$\begin{aligned}
(TB, TC) &= (UB, UC) \pmod{\pi} \\
&= (AV, AC) \pmod{\pi} \\
&= (TV, TC) \pmod{\pi}.
\end{aligned}$$

Điều này cho thấy $$T, B, V$$ thẳng hàng. Tương tự, $$AU, CW$$ cũng đi qua $$T$$.

![Hình 2. Minh họa Định lý 2, ý ii)](/public/epsilon/so-18/figures/fig17-2.svg)

ii) $$(BXZ), (CXY)$$ cắt nhau tại $$S$$ khác $$X$$ thì ta có biến đổi góc

$$\begin{aligned}
(SY, SZ) &= (SY, SX) + (SX, SZ) \pmod{\pi} \\
&= (CY, CX) + (BX, BZ) \pmod{\pi} \\
&= (CY, CP) + (CP, CX) + (BX, BP) + (BP, BZ) \pmod{\pi} \\
&= (AY, AP) + (AP, AZ) = (AY, AZ) \pmod{\pi}.
\end{aligned}$$

Vậy $$S$$ nằm trên $$(AYZ)$$.

(Phần chứng minh trên dựa trên ý tưởng của em **Đào Vũ Quang**)

Chú ý các tứ giác $$AQVZ, CQUY, CQBX$$ nội tiếp, ta có biến đổi góc

$$\begin{aligned}
(SA, SX) &= (SA, SY) + (SY, SX) \pmod{\pi} \\
&= (ZA, ZY) + (CY, CX) \pmod{\pi} \\
&= (ZA, ZX) + (ZX, ZY) + (CY, CQ) + (CQ, CX) \pmod{\pi} \\
&= (QA, QV) + (ZX, ZY) + (UY, UQ) + (VQ, VX) \pmod{\pi} \\
&= (QA, QY) + (ZX, ZY) + (ZY, QX) + (QY, ZX) \pmod{\pi} \\
&= (QA, QX) \pmod{\pi}.
\end{aligned}$$

Từ đó $$S$$ thuộc $$(AQX)$$. Tương tự $$S$$ thuộc các đường tròn $$(BQY), (CQZ)$$.

(Phần chứng minh trên dựa trên ý tưởng của em **Vũ Đức Tài**)

Kí hiệu phép biến hình là hợp của phép nghịch đảo cực $$A$$ phương tích $$AB \cdot AC$$ với phép đối xứng qua phân giác $$\angle BAC$$ là $$\Phi$$ thì $$\Phi : B \mapsto C$$, $$X \mapsto Q$$, $$E \mapsto F$$, $$(AEF) \to EF$$, $$(AQX) \to QX$$ do đó $$T$$ biến thành $$X$$ nên tia $$AS$$ và $$AX$$ đẳng giác trong $$\angle BAC$$ hay $$AU, AS$$ đẳng giác, tương tự ở các đỉnh $$B, C$$. Vậy ta kết luận $$S, T$$ đẳng giác trong tam giác $$ABC$$.

(Phần chứng minh trên dựa trên ý tưởng của tác giả bài viết).

**Chú ý.** Thực ra việc lấy hợp thành của phép nghịch đảo và phép đối xứng qua đường thẳng chứa cực nghịch đảo đã được sử dụng từ rất lâu, việc làm này lần đầu tiên được đề xuất bởi nhà hình học John Wentworth Clawson trong [3]. Việc trích dẫn [3] cũng tránh cho chúng ta những sự nhầm tưởng rằng nó được gọi, đặt tên hoặc dịch sang tiếng Việt theo như một số tài liệu trôi nổi trên mạng.

Bài báo này được đăng vào những thập niên đầu của thế kỷ 20 (tức là trước thế chiến thứ 2 gần 20 năm) trên tờ báo rất nổi tiếng ngày nay là *Annals of Mathematics*. Cần lưu ý rằng thời điểm đó *Annals of Mathematics* đăng khá nhiều những bài nghiên cứu sâu về hình học sơ cấp mà các bạn có thể truy cập những bài viết này miễn phí tại cơ sở dữ liệu `www.jstor.org`. Ngày nay thì *Annals of Mathematics* vẫn là một trong những tờ báo được xếp vào hạng danh giá nhất của toán học mà bất kỳ người làm toán chuyên nghiệp nào cũng muốn có bài đăng trên đó.

Trong bài báo [3] có một kết quả quan trọng, dẫn ta đến phép biến hình trên. Nếu ta xét một tứ giác toàn phần tạo bởi 4 đường thẳng $$\ell_1, \ell_2, \ell_3, \ell_4$$ có điểm Miquel $$M$$, giao điểm của $$\ell_i$$ với $$\ell_j$$ là $$P_{ij}$$ thì $$MP_{12} \cdot MP_{34} = MP_{23} \cdot MP_{41} = MP_{31} \cdot MP_{24} = p$$ và các góc $$\angle P_{12}MP_{34}, \angle P_{23}MP_{41}, \angle P_{13}MP_{24}$$ có chung một phân giác $$\ell$$. Do đó nếu $$\tilde{\Phi}$$ là hợp của phép nghịch đảo cực $$M$$, phương tích $$p$$ với phép đối xứng qua $$\ell$$ thì

$$\tilde{\Phi} : P_{12}, P_{23}, P_{31} \mapsto P_{34}, P_{14}, P_{24}$$

cũng từ đó mà $$\tilde{\Phi}$$ biến $$\ell_4$$ thành đường tròn ngoại tiếp tam giác tạo bởi $$\ell_1, \ell_2, \ell_3$$. Bài báo cũng chỉ ra rằng $$\tilde{\Phi}$$ biến đường tròn Miquel thành đường thẳng Steiner.

Trong Định lý 2, $$A$$ chính là điểm Miquel của tứ giác toàn phần $$(BZ, CY, PB, PC)$$.

## Tài liệu

1. J. R. Musselman and R. Goormaghtigh, *Advanced Problem 3928*, Amer. Math. Monthly, 46 (1939) 601; solution, 48 (1941) 281–283.
2. K. L. Nguyen, *A Synthetic Proof of Goormaghtigh's Generalization of Musselman's Theorem*, Forum Geom., 5 (2005) 17–20.
3. J. W. Clawson, *The Complete Quadrilateral*, Ann. Math., Second Series, Vol. 20, No. 4 (Jul., 1919), pp. 232–261, <http://www.jstor.org/stable/1967118>.
4. T. Q. Hung, *Mỗi tuần một bài toán hình học*, NXB ĐHQG năm 2017, pp. 47.
