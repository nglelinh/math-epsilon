---
layout: epsilon_article
issue_slug: "so-21"
slug: "14-gioi-thieu-ve-ky-thi-olympic-to-hop-iran"
section: "TOÁN OLYMPIC"
title: "Giới thiệu về kỳ thi Olympic tổ hợp Iran"
author: "Lê Phúc Lữ (ĐH Khoa học tự nhiên TPHCM)"
pages: "167–184"
year: 2022
lang: vi
permalink: /epsilon/so-21/14-gioi-thieu-ve-ky-thi-olympic-to-hop-iran/
---

## 1. Giới thiệu

Tiếp theo thành công của Olympic hình học Iran, các nhà toán học Iran tiếp tục với cuộc thi Olympic tổ hợp (Iranian Combinatorics Olympiad – ICO). Năm 2020, Iran đã tổ chức thành công ICO lần 1 và năm 2021, họ đã mở rộng cuộc thi ra quy mô quốc tế dưới hình thức thi đồng đội, và BTC Iran đã mời Việt Nam tham dự. Bản dịch đề và đáp án của kỳ thi 2020 có tại: `https://bit.ly/34Oy2T0`.

Năm 2021, ICO mời các nước tham gia kỳ thi theo hình thức đồng đội và Việt Nam đã đồng ý tham gia, thành lập một hội đồng tổ chức: thầy Trần Nam Dũng (ĐH KHTN TPHCM) là trưởng ban, Lê Phúc Lữ (ĐH KHTN TPHCM) là thư ký. Ban giám khảo bao gồm:

- Nguyễn Tuấn Anh, THPT Chuyên Nguyễn Quang Diêu, Đồng Tháp.
- Vũ Hồng Sơn, THPT Chuyên Hùng Vương, Phú Thọ.
- Tống Hữu Nhân, BV Trưng Vương, TPHCM.
- Nguyễn Văn Thế, ĐH KHTN HN.
- Lê Thành Đạt, ĐHSP TPHCM.
- Nguyễn Thái Vũ, Titan HN.
- Đỗ Lê Hải Thụy, THPT Chuyên Bảo Lộc, Lâm Đồng.

ICO 2021 có 3 nhóm tuổi: **cơ bản** (lớp 9), **nâng cao** (lớp 10-11) và **tự do** (lớp 12 trở lên), tính theo năm học 2020–2021.

Trong đợt thi ICO 2021, chốt thời gian đăng ký vào 23h ngày 31/7/2021 với tổng cộng có 242 đội đăng ký, gồm: **94 cơ bản, 114 nâng cao, 34 free**.

Kỳ thi chính thức diễn ra ngày 01/8/2021 từ 7h30.

- **Team Cơ bản** được cung cấp 1 link điền đáp số cho 15 câu hỏi.
- **Team Nâng cao & Free** làm cùng đề theo dạng tự luận, làm trên giấy và chụp ảnh lại, hoặc gõ ra Word, LaTeX đều được. Nộp 1 file duy nhất định dạng: Word, PDF, RAR trên link BTC gửi.

Trưởng nhóm nhận được đề gửi cho đồng đội, thảo luận và cùng nhau làm bài, tất cả diễn ra nội bộ và không công khai lên mạng hay thảo luận với các đội khác.

Kết thúc đợt thi, đã có 82 bài thi của khối Elementary và 112 bài thi của hai khối Advanced và Free được nộp. Sáng 4/8, BTC công bố kết quả sơ bộ của các đội (điểm chi tiết theo các câu). Các đội đã đăng ký các phiên thắc mắc, khiếu nại diễn ra từ 19h tối 4/8 (hoạt động trên Zoom). Tại phiên này, giám khảo giải thích lý do chấm điểm cho từng câu hỏi. Ngày 5/8, BTC Việt Nam hoàn tất điểm để gửi cho BTC Iran. Ban tổ chức Iran sau đó công bố giải và các đội thi của Việt Nam đã đạt nhiều thứ hạng cao trên bảng xếp hạng các khối (trong đó đội "Con Ca Vang" từ Việt Nam giành Huy chương Vàng khối Free).

---

## 2. Đề thi và lời giải khối Cơ bản

**Bài toán 1.** *Hỏi có thể đặt được tối đa bao nhiêu điểm lên mặt phẳng tọa độ $$Oxy$$ sao cho với mọi cách chọn ra một tập con của các điểm đó, ta đều có thể vẽ được một hình chữ nhật có cạnh song song với các trục $$Ox, Oy$$ và chứa tất cả các điểm của tập con bên trong, các điểm còn lại (không thuộc tập con) thì nằm bên ngoài?*

*Lời giải.* Đáp số là $$4$$.

Xét hai điểm có hoành độ nhỏ nhất và lớn nhất và hai điểm có tung độ $$\min, \max$$. Xét hình chữ nhật $$\mathcal{H}$$ chứa các điểm này (có tối đa $$4$$ điểm như thế, vẫn có trường hợp chỉ có $$2$$ hoặc $$3$$ điểm) thì khi đó, nếu có điểm thứ $$5$$ thì $$\mathcal{H}$$ cũng chứa cả điểm đó, vô lý. Vì thế số điểm sẽ không vượt quá $$4$$.

Để xây dựng, ta lấy trung điểm các cạnh của một hình vuông như hình dưới đây là được:

![Xây dựng 4 điểm là trung điểm các cạnh hình vuông](/public/epsilon/so-21/figures/fig14-1.svg)

$$\blacksquare$$

**Bài toán 2.** *Một giải thi đấu cờ vua diễn ra trong $$70$$ ngày. Mỗi ngày, có đúng một trận giữa hai kỳ thủ (hai người có thể gặp nhau nhiều lần). Người thắng mỗi ván sẽ nghỉ ngơi trong không quá $$8$$ ngày, còn người thua sẽ nghỉ ngơi trong ít nhất $$9$$ ngày. Tìm số lượng nhỏ nhất các kỳ thủ của giải thi đấu.*

*Lời giải.* Đáp số là $$11$$.

Nếu có không quá $$10$$ người, ta xét $$9$$ ngày đầu thì mỗi ngày có $$1$$ lượt thua. Chú ý $$2$$ lượt thua trong $$9$$ lượt này là của $$2$$ người khác nhau, vì $$1$$ người thua thì sau không ít hơn $$9$$ ngày họ mới chơi tiếp. Mặt khác, $$1$$ người thua ở $$1$$ trong $$9$$ ngày đầu thì ngày thứ $$10$$ vẫn đang nghỉ. Do đó, chỉ còn tối đa $$10 - 9 = 1$$ người có thể chơi trong ngày $$10$$, vô lý.

Xây dựng như sau: người $$1$$ thắng trong tất cả các ngày. Còn lại thì người có số thứ tự đồng dư $$i$$ theo $$\bmod 10$$ thì chơi các ngày đồng dư $$i \bmod 10$$. $$\blacksquare$$

**Bài toán 3.** *Có $$35$$ người trong một nhóm được đánh số từ $$1$$ đến $$35$$ và mỗi người trong đó thì hoặc luôn nói thật, hoặc luôn nói dối. Biết rằng với mỗi số nguyên dương $$i$$, người thứ $$i$$ của nhóm nói rằng: số người nói thật trong nhóm này là một ước của $$2i$$. Tính các giá trị khác nhau có thể có của số lượng người nói thật của nhóm.*

*Lời giải.* Đáp số là $$2$$.

Đầu tiên, nếu có $$0$$ người nói thật thì thỏa mãn. Tiếp theo, giả sử có $$a > 0$$ người nói thật.

- Nếu $$a$$ chẵn thì đặt $$a = 2k$$, khi đó có đúng $$2k$$ số là bội của $$2k$$ trong các số $$2, 4, \dots, 70$$. Thử thấy chỉ có $$k = 4$$ thỏa mãn.
- Nếu $$a$$ lẻ thì đặt $$a = 2k + 1$$, có đúng $$2k + 1$$ số là bội của $$2k + 1$$ trong $$1, 2, \dots, 35$$. Thử trực tiếp thấy không có số $$k$$ nào thỏa mãn.

Vì thế nên có hai giá trị thỏa mãn là $$0$$ và $$8$$. $$\blacksquare$$

**Bài toán 4.** *Ta điền vào $$k$$ ô của bảng $$8 \times 8$$ các số thực phân biệt sao cho: mỗi số trong các ô thì lớn hơn tối đa một số điền vào ô có chung đỉnh với nó. Tìm giá trị lớn nhất có thể của $$k$$.*

*Lời giải.* Đáp số là $$32$$.

Dễ thấy nếu trong $$1$$ bảng con $$2 \times 2$$ mà có $$3$$ ô chứa số thực thì xét số lớn nhất $$a$$ trong đó, rõ ràng sẽ có $$2$$ ô chung đỉnh với $$a$$ và nhỏ hơn $$a$$, vô lý. Do đó, mỗi bảng con $$2 \times 2$$ có không quá $$2$$ ô có điền số. Chia bảng thành $$16$$ bảng con $$2 \times 2$$ thì sẽ có không quá $$32$$ số được điền.

Xây dựng: ta điền $$32$$ số vào các hàng lẻ và từ trái sang phải thì các số có giá trị tăng dần; bỏ trống hàng chẵn. Dễ thấy mỗi số thì kề với không quá $$2$$ số nên dĩ nhiên là thỏa mãn. $$\blacksquare$$

**Bài toán 5.** *Hỏi có bao nhiêu cách phủ hình bên dưới bởi các quân domino (là hình chữ nhật kích thước $$1 \times 2$$ hoặc $$2 \times 1$$) sao cho ô nào cũng được lát và không có hai quân đè lên nhau?*

![Hình lưới các chữ I, C, O](/public/epsilon/so-21/figures/fig14-2.svg)

*Lời giải.* Đáp số là $$324$$.

Ta tính số cách phủ từng chữ $$I, C, O$$.

![Phân chia chữ C và chữ O thành các phần](/public/epsilon/so-21/figures/fig14-3.svg)

- Với chữ $$I$$, dễ thấy chỉ có đúng $$1$$ cách, bởi ô vuông cao nhất phải phủ bởi domino dọc; rồi cứ thế đi xuống, ta thấy $$2$$ ô cao nhất ở hai cột $$1, 3$$ cũng phủ bởi domino dọc.
- Với chữ $$C$$, ta chia thành $$3$$ phần như ảnh trên. Ta chỉ ra được bằng phản chứng rằng ở phần $$2$$ không có domino nằm ngang, tức là tất cả đều dọc và có $$1$$ cách phủ. Ở phần $$1, 3$$ thì dễ dàng đếm được có $$6$$ cách phủ cho mỗi phần nên có $$36$$ cách phủ.
- Với chữ $$O$$ cũng tương tự, ta chia ra thành $$4$$ phần như trên. Phần $$1, 3$$ sẽ có $$3$$ cách phủ cho mỗi phần. Phần $$2, 4$$ chỉ toàn domino dọc nên có $$9$$ cách phủ.

Vì thế nên tổng cộng có $$1 \times 36 \times 9 = 324$$ cách phủ. $$\blacksquare$$

**Bài toán 6.** *Ta điền vào bảng ô vuông $$10 \times 10$$ bởi các số $$1$$ và $$-1$$. Tìm giá trị lớn nhất của $$k$$ sao cho có đúng $$k$$ hàng có tổng dương và có đúng $$k$$ cột có tổng âm.*

*Lời giải.* Đáp số là $$8$$.

Trước hết, ta chứng minh $$k = 9$$ không thỏa (tất nhiên $$k = 10$$ không thỏa rồi): giả sử rằng có $$9$$ hàng dương và $$9$$ cột âm. Dễ thấy tổng $$1$$ cột/hàng có giá trị là số chẵn.

- Có $$9$$ hàng dương nên tổng các số trên bảng sẽ $$\geqslant 2 \times 9 + (-10) = 6 > 0$$.
- Có $$9$$ cột âm nên tổng các số trên bảng sẽ $$\leqslant (-2) \times 9 + 10 = -6 < 0$$.

Đây là điều mâu thuẫn. Tiếp theo, ta xây dựng cho $$k = 8$$ như bên dưới (ý tưởng là xây dựng cho $$4$$ hàng âm, $$4$$ cột dương ở bảng $$5 \times 5$$ trước):

![Bảng 10x10 gồm các dấu + và - cho k = 8](/public/epsilon/so-21/figures/fig14-4.svg)

$$\blacksquare$$

**Bài toán 7.** *Một số nhà Toán học tham gia vào một cuộc thi tổ hợp. Mỗi người có thể nói một vài ngôn ngữ và có tổng cộng $$k$$ ngôn ngữ trong cuộc thi đó. Biết rằng hai nhà Toán học bất kỳ có thể nói chuyện trực tiếp với nhau (thông qua ngôn ngữ chung), hoặc cần một nhà Toán học khác làm phiên dịch. Ngoài ra, nếu bất kỳ nhà Toán học nào rời khỏi cuộc thi thì điều trên sẽ không còn đúng nữa. Tìm giá trị nhỏ nhất có thể của $$k$$.*

*Lời giải.* Đáp số là $$5$$.

Ta chứng minh rằng $$k \leqslant 4$$ không thỏa. Ta có các nhận xét sau:

i) Nếu có người chỉ biết $$1$$ ngôn ngữ thì vô lý vì bỏ người này đi vẫn thỏa mãn.
ii) Nếu cứ $$2$$ người bất kỳ thì đều biết chung $$1$$ ngôn ngữ thì cũng vô lý vì bỏ một người đi cũng không ảnh hưởng gì.
iii) Không có $$2$$ người $$A, B$$ mà các ngôn ngữ của $$A$$ là tập con của các ngôn ngữ của $$B$$.

Do đó có ít nhất $$4$$ ngôn ngữ, có $$2$$ người không biết chung ngôn ngữ nào và mỗi người biết ít nhất $$1$$ ngôn ngữ. Xét $$k = 4$$ thì theo i) và iii), mỗi người phải biết đúng $$2$$ thứ tiếng. Theo ii) thì có thể giả sử có người $$A$$ biết ngôn ngữ $$1, 2$$ và người $$B$$ biết ngôn ngữ $$3, 4$$. Khi đó, cần thêm người kết nối họ và giả sử $$C$$ biết $$1, 3$$. Nếu chỉ có ba người thế này thì bỏ đi $$(1, 2)$$ vẫn được; vì thế nên cần có người biết $$(2, 4)$$ hoặc $$(1, 4)$$ hoặc $$(2, 3)$$. Tuy nhiên, cho dù thêm người nào thì việc bỏ đi người $$A$$ cũng không ảnh hưởng. Vì thế $$k = 4$$ không thỏa.

Xây dựng cho $$k = 5$$: xét $$5$$ người $$A, B, C, D, E$$ và $$5$$ ngôn ngữ $$1, 2, 3, 4, 5$$, trong đó: người $$A$$ biết tiếng $$1, 2$$; người $$B$$ biết tiếng $$2, 3$$; người $$C$$ biết tiếng $$3, 4$$; người $$D$$ biết tiếng $$4, 5$$; người $$E$$ biết tiếng $$5, 1$$. Rõ ràng mô hình này thỏa mãn đề bài. $$\blacksquare$$

**Bài toán 8.** *Có $$1400$$ chàng trai đứng trên vòng tròn tạo thành một đa giác đều có $$1400$$ đỉnh. Biết rằng trong số đó, có $$k$$ người đáng tin cậy (luôn nói sự thật) và còn lại thì không đáng tin (có lúc nói thật, có lúc nói dối). Trong số họ, có một người tên là Nhân (chưa biết là đáng tin cậy hay không) đang nắm giữ một vật quan trọng và ta cần tìm ra người này. Mỗi người sẽ cho biết khoảng cách (là số cung tròn ít nhất theo chiều kim đồng hồ hoặc theo chiều ngược lại) từ anh ta cho đến Nhân. Tìm giá trị nhỏ nhất của $$k$$ để có thể xác định được ai là Nhân dựa trên câu trả lời của những người đó.*

*Lời giải.* Đáp số là $$702$$.

Đánh số vị trí trên vòng tròn là $$1, 2, 3, \dots, 1400$$. Ta chỉ ra số người nói thật bằng $$701$$ là vẫn không đủ (từ đó dễ thấy nếu nhỏ hơn thì cũng thế). Xét sơ đồ bên dưới:

![Sơ đồ vòng tròn đối xứng cho trường hợp k = 701](/public/epsilon/so-21/figures/fig14-5.svg)

Xét bạn Nhân là người không đáng tin cậy, đánh dấu màu đỏ; các vị trí không đáng tin cậy khác cũng màu đỏ; những người nói thật thì đánh dấu là điểm xanh. Khi đó, ta bố trí $$701$$ người nói thật như sau: *người đối diện Nhân, đặt là $$Y$$ trên đường kính $$(d)$$ và hai người thuộc đường kính vuông góc $$(d)$$, đặt là $$Z, T$$ thì đều nói thật. Với các cặp điểm đối xứng qua đường kính còn lại, ta tô đỏ một điểm và tô xanh điểm còn lại.*

Khi đó, trường hợp xấu nhất: Nhân trả lời là $$700$$, dĩ nhiên $$Y$$ cũng thế; hai người $$Z, T$$ thì đều trả lời là $$350$$. Những người đối xứng nhau qua đường kính thì cho câu trả lời giống nhau. Khi đó, vai trò của Nhân và $$Y$$ là hoàn toàn như nhau và ta không thể phân biệt được hai người này, đâu là Nhân.

Tiếp theo, giả sử có $$702$$ người nói thật thì sẽ có $$702$$ lượt chỉ vào vị trí của Nhân, còn lại $$698$$ người thì có tối đa $$698 + 2 = 700$$ lượt chỉ vào cùng một vị trí (do mỗi người nói dối có thể chỉ vào cùng một vị trí tối đa $$1$$ lần, hai người nói thật nào đó "tình cờ" chỉ vào vị trí đó do tính đối xứng) nên cũng không thể vượt được giá trị $$702$$. Vì thế dựa trên câu trả lời của họ, ta chỉ cần chọn ra xem điểm nào được chỉ vào nhiều nhất thì đó chính là Nhân. $$\blacksquare$$

**Bài toán 9.** *Cho $$5$$ điểm trên mặt phẳng tạo thành ngũ giác lồi mà hai điểm bất kỳ trong chúng thì được nối với nhau bởi một đoạn thẳng. Các điểm được đánh số từ $$1$$ đến $$5$$. Hỏi có bao nhiêu cách tô mỗi đoạn thẳng đó bởi một trong ba màu: xanh, đỏ, vàng sao cho từ mỗi đỉnh, có ba đoạn thẳng xuất phát với đủ cả ba màu?*

*Lời giải.* Đáp số là $$900$$.

Xét đỉnh $$1$$, ta đếm số cách tô các đoạn $$(1 - 2), (1 - 3), (1 - 4), (1 - 5)$$.

![Tô màu 4 đoạn xuất phát từ đỉnh 1](/public/epsilon/so-21/figures/fig14-6.svg)

Có đúng $$2$$ đoạn cùng màu nên có $$\frac{4 \times 3}{2} = 6$$ cách chọn $$2$$ đoạn này và $$3$$ cách chọn màu cho chúng. Với $$2$$ đoạn còn lại có $$2$$ cách chọn màu nên sẽ có $$6 \times 3 \times 2 = 36$$ cách tô $$4$$ đoạn nối từ đỉnh $$1$$. Với mỗi trường hợp như thế, ta đếm thủ công được chỉ có $$25$$ cách tô màu cho $$6$$ đoạn nối cho các điểm $$2, 3, 4, 5$$ nên tổng cộng có $$25 \times 36 = 900$$. $$\blacksquare$$

**Bài toán 10.** *Một bảng vuông có $$12$$ dòng, $$13$$ cột được lát bởi các viên gạch kích thước $$1 \times 3$$ (cho phép xoay ngang/dọc) sao cho trên mỗi cột, có đúng $$k$$ viên gạch đặt dọc. Hỏi số $$k$$ có thể nhận bao nhiêu giá trị khác nhau? (việc lát gạch phải đảm bảo ô nào cũng được lát và không có hai viên gạch chồng lên nhau).*

*Lời giải.* Đáp số là $$1$$.

Ta thấy rằng nếu có một viên gạch nằm dọc ở cột $$3$$ thì phải có một viên dọc ở vị trí tương ứng ở cột $$1$$ và $$2$$. Hơn nữa, nếu có một ô ở cột $$3$$ thuộc viên gạch nằm ngang thì $$2$$ ô tương ứng ở cột $$1, 2$$ cũng phải thuộc viên gạch đó, vì nếu không, chúng phải thuộc viên gạch dọc và kéo theo số gạch đặt dọc ở cột $$1, 2$$ sẽ lớn hơn ở cột $$3$$; không thỏa.

Điều này cho thấy tất cả các viên gạch ở cột $$1, 2, 3$$ không có phần chung với các cột sau. Ta bỏ ba cột đó đi và xét phần $$12 \times 10$$ còn lại. Thực hiện tương tự thế cho đến khi còn $$1$$ cột $$12 \times 1$$. Rõ ràng cột đó phải có cả $$4$$ viên gạch dọc. Từ đó, theo giả thiết thì tất cả các viên gạch đều phải đặt dọc và $$k = 4$$, tức là chỉ có đúng $$1$$ cách xếp thỏa mãn.

![Minh họa lát gạch 1x3 trên bảng 12x13](/public/epsilon/so-21/figures/fig14-7.svg)

$$\blacksquare$$

**Bài toán 11.** *Có $$100$$ điểm được đánh số trên vòng tròn như hình vẽ. Riêng ở vị trí $$49$$ đặc biệt, có một số dây cung/cung tròn được vẽ thêm kết nối điểm $$49$$ với các điểm $$44 - 48$$ và các điểm $$50 - 53$$. Tính số đường đi có thể có từ điểm $$1$$ đến điểm $$100$$ (đường đi cho phép đi qua các điểm thông qua các dây cung/cung tròn, mỗi điểm đi qua không quá một lần).*

*Lời giải.* Đáp số là $$21$$.

![Vòng tròn 100 điểm với các dây cung từ điểm 49](/public/epsilon/so-21/figures/fig14-8.svg)

Ta sẽ tính số đường đi theo chiều từ số nhỏ đến số lớn một cách "tích lũy":

- Từ $$1 \to 2 \to \dots \to 48$$: chỉ có $$1$$ cách.
- Số $$49$$: có $$5$$ cách.
- Số $$50$$: có $$5$$ cách (thông qua $$49$$).
- Số $$51$$: có $$5 + 5 = 10$$ cách (thông qua $$49, 50$$).
- Số $$52$$: có $$5 + 10 = 15$$ cách (thông qua $$49, 51$$).
- Số $$53$$: có $$5 + 15 = 20$$ cách (thông qua $$49, 52$$).

Ngoài ra, ta cần phải tính thêm một cách đi trực tiếp từ $$1 \to 100$$ nên tổng cộng có $$21$$ cách. $$\blacksquare$$

**Bài toán 12.** *Có $$30$$ số thực được viết lên bảng (các số không nhất thiết phân biệt). Biết rằng với mọi cách chia chúng thành $$10$$ nhóm ba số, sẽ đều có ít nhất $$2$$ nhóm có cùng tổng. Hỏi trên bảng có tối đa bao nhiêu số phân biệt?*

*Lời giải.* Đáp số là $$9$$. Giả sử ta có $$a_1 \leqslant a_2 \leqslant \dots \leqslant a_{30}$$ là các số viết trên bảng. Ta xét cách chia nhóm theo cách sau: $$(a_i, a_{i+10}, a_{i+20})$$ với $$1 \leqslant i \leqslant 10$$. Dễ thấy rằng

$$
a_1 + a_{11} + a_{21} \leqslant a_2 + a_{12} + a_{22} \leqslant \dots \leqslant a_{10} + a_{20} + a_{30}.
$$

Do có ít nhất hai tổng bằng nhau nên trong dãy $$10$$ tổng trên, phải có hai tổng liên tiếp bằng nhau, giả sử $$a_i + a_{i+10} + a_{i+20} = a_{i+1} + a_{i+11} + a_{i+21}$$ với $$1 \leqslant i \leqslant 9$$. Để ý rằng do việc sắp xếp tăng của các số nên hai tổng đó bằng nhau chỉ xảy ra được khi tất cả các số từ $$a_i \to a_{i+21}$$ trên là bằng nhau. Do đó, trong $$30$$ số đã cho, có $$22$$ số bằng nhau, còn $$8$$ số kia có thể nhận giá trị phân biệt, tức là tối đa $$9$$ giá trị phân biệt. Để xây dựng, ta chọn $$22$$ số $$0$$, còn lại là $$1, 2, \dots, 8$$. Rõ ràng trong mọi cách chia nhóm $$3$$ số, ta thu được tối đa $$8$$ nhóm có dạng $$(0, 0, x)$$ với $$x \neq 0$$, dùng tối đa $$16$$ số $$0$$, còn lại $$6$$ số $$0$$ chia thành hai nhóm thì chắc chắn có tổng là $$0$$. $$\blacksquare$$

**Bài toán 13.** *Hỏi có thể chọn được tối đa bao nhiêu số có $$3$$ chữ số tạo thành từ các chữ số $$1, 2, 3, 4$$ sao cho với bất kỳ hai số nào trong các số chọn được, ký hiệu là $$\overline{a_1 a_2 a_3}$$ và $$\overline{b_1 b_2 b_3}$$, thì tồn tại ít nhất một chỉ số $$i$$ mà $$a_i + b_i = 5$$?*

*Lời giải.* Đáp số là $$8$$.

Ta xây dựng như sau: $$111, 114, 141, 144, 411, 414, 441, 444$$. Rõ ràng hai số bất kỳ thì phải có một vị trí khác nhau, ta tại vị trí đó, sẽ có hai chữ số $$1, 4$$ xuất hiện với tổng là $$5$$.

Ta sẽ chỉ ra $$9$$ số là không thỏa mãn (tất nhiên $$10$$ số trở lên cũng thế). Ta sẽ chỉ ra nhận xét rằng nếu có $$2k + 1$$ số ở một cột nào đó thì có thể chọn ra $$k + 1$$ số mà tổng của chữ số bất kỳ trong đó không là $$5$$. Thật vậy, gọi số lượng chữ số $$1, 2, 3, 4$$ có trong đó lần lượt là $$a, b, c, d$$ thì để ý $$\max\{a, d\} + \max\{b, c\} > \frac{2k + 1}{2}$$ nên giữa $$(1, 4)$$, ta chọn tất cả chữ số có số lượng nhiều hơn; tương tự với $$(2; 3)$$. Khi đó, ta thu được ít nhất $$k + 1$$ số đôi một không có tổng là $$5$$.

Áp dụng nhận xét trên:

- Với $$2k + 1 = 9$$ chữ số ở hàng đơn vị, ta chọn được $$5$$ chữ số không thỏa; tương ứng với $$5$$ số mà ở hàng đơn vị, không thể có tổng bằng $$5$$.
- Với $$2k + 1 = 5$$ chữ số ở hàng chục của $$5$$ số này, ta chọn được $$3$$ chữ số không thỏa mãn, tương ứng với $$3$$ số mà ở hàng đơn vị, hàng chục, đều không có hai số cùng hàng tổng bằng $$5$$.
- Với $$2k + 1 = 3$$ chữ số ở hàng trăm, ta có $$2$$ số không có tổng là $$5$$, vô lý.

Bài toán được giải quyết. $$\blacksquare$$

**Bài toán 14.** *Ta gọi một điểm $$(x, y)$$ trên mặt phẳng tọa độ là "tốt" nếu $$x, y$$ là các số nguyên không âm và không vượt quá $$100$$. Tìm số nhỏ nhất các đường thẳng có cùng hệ số góc là $$\frac{3}{7}$$ cần phải vẽ sao cho với mỗi điểm tốt kể trên thì đều có ít nhất một đường thẳng đi qua.*

*Lời giải.* Đáp số là $$989$$.

Đường thẳng đi qua điểm $$(x_0, y_0)$$ và hệ số góc $$\frac{3}{7}$$ sẽ có dạng $$y - y_0 = \frac{3}{7}(x - x_0)$$ hay

$$
3x_0 - 7y_0 = 3x - 7y.
$$

Đặt $$m = 3x - 7y \in \mathbb{Z}$$ thì các đường thẳng sẽ có dạng $$3x - 7y = m$$ và hai đường thẳng khác nhau ở giá trị $$m$$ này. Từ đó, ta đưa bài toán về việc tìm số giá trị khác nhau có thể có của $$3x - 7y$$ với $$x, y \in \{0, 1, \dots, 100\}$$. Đặt $$z = 100 - y$$ thì $$3x - 7y = 3x + 7z - 700$$ nên ta đưa về tìm tập giá trị $$A$$ của $$3x + 7z$$ cũng với $$x, z \in \{0, 1, \dots, 100\}$$.

Dễ thấy $$0 \leqslant 3x + 7z \leqslant 1000$$ và nếu có $$a \in A$$ ứng với cặp $$(x, z)$$ khi và chỉ khi $$1000 - a \in A$$ ứng với cặp $$(100 - x, 100 - z)$$. Xét từ $$0 \to 11$$ thì có $$1, 2, 4, 5, 8, 11$$ không thỏa.

Tiếp theo, ta quy nạp để chỉ ra các số từ $$12 \to 500$$ đều có thể viết dưới dạng $$3x + 7z$$. Từ đó

$$
|A| = 1001 - 2 \times 6 = 989.
$$

$$\blacksquare$$

**Bài toán 15.** *Hỏi có thể đặt được tối đa bao nhiêu con tượng lên bàn cờ vua $$8 \times 8$$ sao cho mỗi con tượng thì có thể tấn công tối đa $$3$$ con tượng khác? (hai con tượng có thể tấn công nhau theo đường chéo nếu giữa chúng không có quân khác cản).*

*Lời giải.* Đáp số là $$40$$.

Trước hết, ta xây dựng như hình vẽ. Chú ý rằng hai quân tượng đặt ở ô cùng màu thì mới tấn công được nhau nên ta chỉ cần vẽ cho $$20$$ quân ở ô đen (sau đó đối xứng qua tâm của bàn cờ để được các vị trí cho quân tượng ô trắng).

![Cách đặt các quân tượng trên ô đen bàn cờ 8x8](/public/epsilon/so-21/figures/fig14-9.svg)

Ta sẽ chỉ ra rằng số quân tượng sẽ không vượt quá $$40$$.

Ta vẽ lại vị trí các ô đen thành dạng ngang – dọc như hình bên dưới, mỗi điểm tương ứng với một ô đen và ta cần đặt được càng nhiều càng tốt các quân tượng vào $$32$$ vị trí đó.

![Biểu diễn trực giao 32 ô đen của bàn cờ](/public/epsilon/so-21/figures/fig14-10.svg)

Không mất tính tổng quát, ta có thể giả sử hai ô tận cùng bên phải và trái có quân, vì nếu không, ta đưa quân tượng từ hàng đó vào sẽ không làm ảnh hưởng đến các quân khác; nếu hàng đó chưa có quân thì đặt thêm vào hai vị trí đó. Tương tự cho cặp ô $$(C, C)$$ hoặc $$(D, D)$$ và cặp ô $$(A, A)$$ hoặc $$(B, B)$$, mỗi cặp trong chúng cũng phải có quân. Như thế ta có thể giả sử có sẵn $$6$$ quân ở các vị trí này.

Bây giờ, vì mỗi quân tượng không ăn được theo cả $$4$$ hướng nên ta vẽ tất cả các mũi tên biểu thị các hướng mà nó không ăn thì mỗi quân phải có ít nhất $$1$$ mũi tên. Mỗi hàng và mỗi cột sẽ có không quá $$2$$ mũi tên. Tuy nhiên, quân ở vị trí $$(A, A)$$ hoặc $$(B, B)$$ thì chiếm ít nhất $$2$$ mũi tên mỗi quân nên sẽ bị tính trùng $$2$$ lần.

Như vậy số quân tượng đặt thêm sẽ không vượt quá $$8 \times 2 - 2 = 14$$, cộng thêm $$6$$ quân ban đầu là không quá $$20$$. Bài toán được giải quyết. $$\blacksquare$$

---

## 3. Đề thi và lời giải khối Free + Advanced

**Bài toán 1 (Những con ếch quanh hồ).** *Có $$23$$ tảng đá được xếp xung quanh một bờ hồ hình tròn và $$22$$ con ếch được đánh số thứ tự $$1, 2, \dots, 22$$. Ban đầu, mỗi con ếch ngồi ngẫu nhiên trên các tảng đá (có thể nhiều con cùng ngồi vào một tảng đá). Cứ mỗi phút, tất cả con ếch sẽ đồng thời nhảy theo quy tắc sau: con ếch thứ $$i$$ nhảy về trước $$i$$ tảng đá theo chiều kim đồng hồ (khi đó, con ếch thứ $$22$$ sẽ nhảy về trước $$22$$ bước, đồng nghĩa với việc nó nhảy lùi $$1$$ bước). Chứng minh rằng tồn tại một thời điểm mà có ít nhất $$6$$ tảng đá không có con ếch nào.*

**Bài toán 2 (Bãi đậu xe tải).** *Cho $$k, t$$ là các số nguyên dương. Bãi đậu xe là một khuôn viên hình vuông (không có đường bao quanh) kích thước $$(2k + 1) \times (2k + 1)$$ được chia thành lưới ô vuông và trong đó, có $$t$$ chiếc xe tải đang đậu. Giả sử rằng mỗi xe tải có kích thước $$1 \times (k + 1)$$ và một số xe đậu theo chiều ngang, một số khác đậu theo chiều dọc. Xe nào đậu theo chiều dọc thì chỉ có thể di chuyển dọc (trên cột tương ứng), còn xe đậu theo chiều ngang thì di chuyển ngang (trên hàng tương ứng). Một chiếc xe tải mới có thể đi vào bãi đậu xe ở bất kỳ vị trí nào từ biên.*

1. *Với $$3k + 1 < t < 4k$$, chứng minh rằng ta có thể di chuyển các xe đang có trong bãi đậu xe một cách thích hợp để chiếc xe tải mới có thể đi vào và đậu được trong bãi.*
2. *Chứng minh rằng kết luận ở ý 1) sẽ không chắc đúng nếu $$t = 3k + 1$$.*

**Bài toán 3 (Những con kiến trên hộp).** *Trên mỗi đỉnh của cái hộp hình lập phương đơn vị, có một con kiến. Ở phút thứ $$0$$, những con kiến bắt đầu bò theo cạnh của hộp với vận tốc $$1$$ đơn vị trên phút. Khi nó đến một đỉnh khác, nó sẽ rẽ trái hoặc phải: ban đầu nó chọn hướng tùy ý, còn các lần sau là luân phiên trái – phải. Nếu có các con kiến gặp nhau, chúng sẽ rơi ra khỏi hộp. Biết rằng tồn tại một con kiến vẫn còn ở trên hộp sau $$3$$ phút. Chứng minh rằng tồn tại một con kiến sẽ không bao giờ rơi ra khỏi hộp.*

**Bài toán 4 (Số lượng đường đi ít nhất).** *Trong một graph đơn vô hướng $$G$$, đường đi đơn là một dãy các đỉnh phân biệt mà hai đỉnh liên tiếp trên đó thì được nối nhau bởi một cạnh. Ta có nhiều cách phân hoạch tập đỉnh của graph thành tập các đường đi đơn rời nhau, và ký hiệu $$\theta(G)$$ là giá trị nhỏ nhất của số lượng đường đi xét trong tất cả các cách phân hoạch trên. Ngoài ra, trong một graph liên thông, ta gọi một tập con của các đỉnh là "tập độc lập" nếu như các đỉnh đó đôi một không nối nhau. Bây giờ cho một graph liên thông $$G$$ có $$k > 1$$ là kích thước lớn nhất của một tập độc lập của nó, hãy tính giá trị lớn nhất có thể của $$\theta(G)$$ theo $$k$$.*

**Bài toán 5 (Mảnh ghép đặc biệt).** *Ta gọi "mảnh ghép" là một tập hợp hữu hạn các ô vuông đơn vị mà hai ô bất kỳ luôn có đường đi đến nhau thông qua dãy các ô liên tiếp có chung cạnh. Có nhiều cách để đặt một mảnh ghép như thế lên bảng vuông vô hạn ô, cho phép quay nhưng không cho phép lật mảnh ghép lại. Ta gọi $$T$$ là một mảnh ghép đặc biệt nếu như có thể viết các số nguyên dương (mỗi số xuất hiện đúng một lần) lên bảng vuông vô hạn sao cho với mọi số nguyên dương $$n$$ thì tồn tại không quá một cách đặt mảnh ghép $$T$$ lên bảng để số $$n$$ là lớn nhất trong các số được phủ bởi $$T$$.*

- *Chứng minh rằng mỗi hình vuông kích thước tùy ý là một mảnh ghép đặc biệt.*
- *Chứng minh rằng mỗi hình chữ nhật không là hình vuông thì không là mảnh ghép đặc biệt.*
- *Chứng minh rằng $$T$$ đặc biệt khi và chỉ khi nó giữ nguyên hình dạng qua phép quay $$90^\circ$$.*

**Bài toán 6 (Phân chia thành các tam giác và tứ giác).** *Cho đa giác lồi $$\mathcal{P}$$ và gọi $$T$$ là một tam giác có các đỉnh lấy từ $$\mathcal{P}$$. Sau khi xóa $$T$$ khỏi $$\mathcal{P}$$, ta có thể nhận được $$0, 1, 2$$ hoặc $$3$$ đa giác nhỏ hơn (có thể có đỉnh chung), và đó gọi là "nhóm phân chia" được từ $$T$$. Ta xét các cách chia $$\mathcal{P}$$ thành các tam giác con bởi những đường chéo sao cho không có hai đường chéo nào cắt nhau bên trong $$\mathcal{P}$$. Trong các cách chia như vậy, ta gọi một cách là "đẹp" nếu như với mỗi tam giác $$\Delta$$ sinh ra thì trong "nhóm phân chia" của $$\Delta$$, có đúng một đa giác có số lẻ đỉnh. Chứng minh rằng một cách chia là đẹp khi và chỉ khi ta có thể xóa dần dần các đường chéo dùng trong cách chia đó để cuối cùng thu được toàn các miền tứ giác.*

**Bài toán 7 (Giúp Sherlock Holmes).** *Trong một nhóm $$2021$$ người, có $$1400$$ người là có kẻ phá hoại. Thám tử lừng danh Sherlock Holmes muốn tìm ra một kẻ phá hoại. Có một số nhiệm vụ được giao cho nhóm mà mỗi nhiệm vụ cần có đúng $$3$$ người thực hiện. Nếu trong $$3$$ người đó, có ít nhất một kẻ phá hoại thì nhiệm vụ sẽ thất bại. Mỗi lượt, Sherlock Holmes chọn ra $$3$$ người, cho họ thực hiện nhiệm vụ và xem kết quả có bị thất bại hay không. Hỏi số lần ít nhất mà thám tử cần giao nhiệm vụ để có thể tìm ra được một kẻ phá hoại nào đó là bao nhiêu?*

Đáp án cho khối này BTC không dịch từ đáp án gốc của Iran mà đã quay một số video hướng dẫn giải như bên dưới:

- Bài 1: `https://www.youtube.com/watch?v=_Z9YQipwB5U`
- Bài 3: `https://www.youtube.com/watch?v=z5Tz9rmzn-g`
- Bài 4: `https://bit.ly/3GPutZY`

Đáp án chi tiết của các bài có thể xem thêm tại: `https://ico-official.com/en/archive`

---

## 4. Kết quả và giải thưởng

### 4.1. Top 6 của khối Free

1. **Con cá vàng (60)**
   - Trần Nguyễn Nam Hưng (12 Toán, PTNK TPHCM)
   - Nguyễn Đình Thiên Quang (10 Toán, PTNK TPHCM)
   - Lê Vũ Tường (12 Toán, PTNK TPHCM)
2. **Andy (54)**
   - Phan Hữu An (Đại học Công nghệ, ĐHQGHN)
   - Nguyễn Đình Phúc (Đại học Công nghệ, ĐHQGHN)
   - Nguyễn Lê Tùng Dương (Đại học Công nghệ, ĐHQGHN)
3. **Lim club (43)**
   - Nguyễn Hoàng Việt (chuyên KHTN HN)
   - Nguyễn Đắc Quán (ĐH Công Nghệ ĐHQG Hà Nội)
   - Nguyễn Quang Đức (chuyên Lam Sơn, Thanh Hóa)
4. **the last (43)**
   - Nguyễn Phạm Ngọc Dũng (12 Toán, chuyên Thăng Long Đà Lạt)
   - Nguyễn Quang Tri (12 Toán, chuyên Nguyễn Du, Đak Lak)
   - Phạm Phú Tuấn Khoa (12 Toán, chuyên Hùng Vương, Bình Dương)
5. **Combinated :3 (40)**
   - Châu Đăng Minh (Đại học Bách Khoa, ĐHQG HCM)
   - Thái Đức Duy (Đại học Cần Thơ)
6. **anhem36 (38)**
   - Lê Chí Cường (12 Toán, chuyên Lam Sơn, Thanh Hóa)
   - Nguyễn Minh Quý (12 Toán, chuyên Lam Sơn, Thanh Hóa)
   - Đỗ Cao Bách Tùng (12 Toán, chuyên Lam Sơn, Thanh Hóa)

### 4.2. Top 6 của khối Advanced

1. **Liên quân KHTN - CSP (60)**
   - Nguyễn Minh Vương (10 Toán 1, chuyên Sư phạm HN)
   - Đặng Quang Thắng (10A1, chuyên KHTN HN)
   - Hoàng Tuấn Dũng (10 Toán 1, chuyên Sư phạm HN)
2. **a\_random\_team (58)**
   - Đoàn Quốc Thịnh (11A1, chuyên KHTN HN)
   - Ngô Quý Đăng (11A1, chuyên KHTN HN)
   - Trần Đắc Nhật Anh (11A2, chuyên KHTN HN)
3. **Học tổ đánh mất thanh xuân (50)**
   - Đinh Nhật Thành (10A2, chuyên KHTN HN)
   - Phạm Việt Hưng (10A1, chuyên KHTN HN)
   - Dương Hồng Sơn (10A1, chuyên KHTN HN)
4. **Hihihaha@ (46)**
   - Trần Quốc Thái (10 Tin, chuyên Trần Phú, Hải Phòng)
   - Nguyễn An Thịnh (10 Tin, chuyên Trần Phú, Hải Phòng)
   - Nguyễn Viết Quang (10 Toán, chuyên Trần Phú, Hải Phòng)
5. **Woosh (43)**
   - Nguyễn Nhật Minh (11 Tin 1, chuyên KHTN HN)
   - Phạm Hoàng Hiệp (11 Tin 3, chuyên KHTN HN)
   - Vũ Hoàng Giáp (11 Tin 1, chuyên KHTN HN)
6. **namminhkhoi (40)**
   - Phạm Tuấn Minh (10 Toán 1, chuyên HN Amsterdam)
   - Trần Hoàng Nam (10 Toán 1, chuyên HN Amsterdam)
   - Văn Trọng Khôi (10 Toán 1, chuyên HN Amsterdam)

### 4.3. Top 6 của khối Elementary

1. **Lớp 10 CSP**
   - Trần Duy (Lớp 9, THCS Đoàn Thị Điểm, HN)
   - Nguyễn Duy Hưng (Lớp 9A1, THCS và THPT Lomonosov)
   - Lê Mạnh Dũng (Lớp 9A1, THCS Cầu Giấy)
2. **CLB Toán A1 – 8**
   - Nguyễn Ngọc Huy Anh (7A1, Amsterdam HN)
   - Nguyễn Nhật Minh (7A1, Amsterdam HN)
   - Lê Tùng Lâm (7A1, Amsterdam HN)
3. **Bún Đậu Mắm Tôm**
   - Nguyễn Khắc Duy (10A1, chuyên Lý Tự Trọng, Cần Thơ)
   - Nguyễn Ngọc Trúc Phương (10A1, chuyên Lý Tự Trọng, Cần Thơ)
   - Trần Ngọc Minh Thư (10A1, chuyên Lý Tự Trọng, Cần Thơ)
4. **Came team**
   - Nguyễn Đình Kiên (9A1, THCS Hồng Bàng, Hải Phòng)
   - Đỗ Phạm Gia Huy (8B7, THCS Nguyễn Bá Ngọc, Hải Phòng)
   - Phạm Trần Minh Đức (9A5, THCS Trần Phú, Hải Phòng)
5. **LTV cũ**
   - Nguyễn Hữu Đức (9A1, THCS Lương Thế Vinh, Cầu Giấy, HN)
   - Nguyễn Nam Khánh (9A1, THCS Lương Thế Vinh, Cầu Giấy, HN)
6. **CLB Toán A1 – 7**
   - Nguyễn Tiến Minh (7A1, Archimedes Academy, HN)
   - Hà Mạnh Hùng (7A1, Amsterdam HN)
   - Nguyễn Hoàng Minh Quân (7A1, Amsterdam HN)

### 4.4. Giải thưởng

Tất cả đăng ký đều miễn phí và BTC đã trao chứng nhận, quà cho các đội làm bài tốt nhờ tài trợ của BM2E, bao gồm hơn 100 thí sinh của các đội được giấy chứng nhận và bản in của tài liệu *Các bài toán tổ hợp trong BMO Shortlist 2014–2020* (tiếng Anh) và *JBMO 1997–2020* (dịch tiếng Việt), cùng áo ICO cho các đội đạt thứ hạng cao.
