---
layout: epsilon_article
issue_slug: "so-06"
slug: "08-bai-toan-can-tien"
section: "Toán học giải trí"
title: "Bài toán cân tiền"
author: "Đặng Nguyễn Đức Tiến (Đại học Trento, Italia)"
pages: "67–75"
year: 2015
lang: vi
permalink: /epsilon/so-06/bai-toan-can-tien/
---

## Lời giới thiệu

Tiếp nối những số báo trước, chuyên mục Toán học Giải trí kỳ này giới thiệu với độc giả một bài toán logic kinh điển: *Bài toán cân tiền* (counterfeit coin problem).

Dạng thức chung của các bài toán cân tiền là có một hoặc một số đồng tiền giả được đặt lẫn lộn với các đồng tiền thật. Các đồng tiền giả có bề ngoài giống hệt tiền thật nhưng khác khối lượng so với tiền thật. Cần sử dụng cân đĩa hoặc cân số với một số lần cân xác định để tìm ra (một hoặc một số) đồng tiền giả này. Ở đây chúng tôi cũng nhắc lại hai khái niệm về hai loại cân được sử dụng. Cân đĩa giúp chúng ta so sánh khối lượng của các vật được đặt ở 2 bên của đĩa cân và kết quả trả về hoặc nặng hơn, hoặc nhẹ hơn, hoặc cân thăng bằng. Cân số cho phép xác định chính xác khối lượng của vật được đặt trên cân. Trong các bài toán được trình bày ở số này, chúng tôi luôn giả sử rằng các cân được sử dụng luôn có độ chính xác tuyệt đối.

Tương tự như bài toán đội nón, bài toán cân tiền đầu tiên theo chúng tôi ra đời từ rất sớm, nhưng mãi đến giữa thế kỷ 20, những lời giải đầu tiên mới chính thức được ghi nhận và công bố. Và cũng tương tự như bài toán anh em của mình, bài toán cân tiền có rất nhiều biến thể khác nhau, mà hiện tại chúng tôi sưu tập được hơn 53 phiên bản của bài toán này.

Trong chuyên mục Toán học Giải trí kỳ này, chúng tôi chọn lọc giới thiệu với bạn đọc 5 bài toán cân tiền sử dụng cân đĩa. Trong số tiếp theo, chúng tôi sẽ giới thiệu những bài toán sử dụng cân số.

Và bây giờ, xin mời bạn đọc hãy sang trang tiếp theo để đến với bài toán cân tiền đầu tiên...

## 1. Bài toán cân tiền với 9 đồng xu

Bài toán cân tiền đầu tiên có phát biểu như sau:

> Có 9 đồng xu giống hệt nhau, trong đó có một đồng giả nặng hơn 8 đồng còn lại. Sử dụng cân đĩa và không sử dụng thêm quả cân, bằng 2 lần cân, hãy chỉ ra đồng giả.

Bài toán này khá đơn giản và xuất hiện trong rất nhiều tạp chí cũng như sách về toán học vui, giải trí... Bạn đọc hẳn sẽ nhanh chóng tìm ra phương án cho bài toán với cách cân như sau:

- **Lần 1:** Đặt mỗi đĩa cân 3 đồng. Ta có 2 trường hợp: cân thăng bằng hoặc cân lệch. Nếu cân thăng bằng, ta suy ra đồng giả thuộc về 3 đồng chưa cân. Nếu cân lệch, ta suy ra đồng giả thuộc về nhóm 3 đồng nặng hơn. Như vậy, ta luôn xác định được nhóm 3 đồng nào có chứa đồng giả.
- **Lần 2:** Chọn 2 đồng trong 3 đồng vừa xác định và đặt ở mỗi đĩa cân 1 đồng. Ta cũng có 2 trường hợp ở đây: Nếu cân thăng bằng, suy ra đồng chưa cân là đồng giả. Nếu cân lệch, thì đồng nặng hơn là đồng giả.

Như vậy, với 2 lần cân, ta xác định được đồng giả (biết trước nặng hơn) trong số 9 đồng.

Ta có thể nâng cấp bài toán lên 27 đồng với 3 lần cân, trong đó lần đầu cân mỗi bên 9 đồng và áp dụng phương pháp tương tự khi đã biết đồng giả ở 9 đồng nào. Tổng quát hóa bài toán với $$n$$ lần cân, ta có thể xác định được đồng giả (biết trước nặng hơn) trong số $$3^n$$ đồng!

Bài toán trên khá đơn giản, nhưng khi thay đổi một ít điều kiện, ta có được những bài toán hóc búa và vô cùng thú vị, mà tiêu biểu là bài toán tiếp theo đây.

## 2. Bài toán 12 đồng xu

Theo chúng tôi, đây là bài toán kinh điển và nổi tiếng nhất trong số các bài toán cân tiền. Phiên bản đầu tiên mà chúng tôi tìm được xuất phát từ Dyson và Lyness vào năm 1946 [1]. Phát biểu bài toán như sau:

> Có 12 đồng xu giống hệt nhau, trong đó có một đồng giả có khối lượng khác với 11 đồng còn lại, nhưng không biết nặng hơn hay nhẹ hơn. Sử dụng cân đĩa và không sử dụng thêm quả cân, bằng 3 lần cân, hãy chỉ ra đồng giả.

Thoạt nhìn, bài toán này khá giống với bài toán 9 đồng xu đầu tiên. Tuy nhiên, với yếu tố khác biệt là chúng ta không biết được đồng giả nhẹ hơn hay nặng hơn so với đồng thật. Và với yếu tố này, bài toán trở nên khó khăn hơn khá nhiều.

Trước khi bước sang phần lời giải, chúng tôi hi vọng độc giả hãy dành ra ít thời gian để thử sức với bài toán này để thấy được sự thú vị của nó. Một trong những khảo sát chi tiết đầu tiên của bài toán này độc giả có thể xem ở [2] bởi Richard Bellman, một trong những nhà toán học tiên phong về Quy hoạch động.

Và bây giờ, chúng tôi giới thiệu 3 cách giải khác nhau cho bài toán này cũng như mở rộng cho bài toán.

### 2.1. Cách giải logic

Chúng tôi đã sử dụng bài toán này ở các diễn đàn Toán học, các chuyên mục đố vui cũng như với bạn bè trong hơn 15 năm qua và đây là cách giải mà chúng tôi hay nhận được nhất. Vì bản chất cách giải này là chuỗi suy luận logic nên chúng tôi tạm gọi phương pháp này là *cách giải logic*.

Cách làm này như sau: Chia 12 đồng thành 3 nhóm và đặt tên cho các đồng tương ứng với các nhóm là $$aaaa$$, $$bbbb$$ và $$cccc$$.

**Lần 1:** Cân $$aaaa$$ và $$bbbb$$.

**Trường hợp 1.** Nếu cân thăng bằng, ta suy ra 8 đồng $$aaaa$$ và $$bbbb$$ đều thật.

- **Lần 2:** Đặt 3 đồng bất kỳ trong 8 đồng này và 3 đồng trong 4 đồng còn lại, ví dụ $$aaa$$ và $$ccc$$. Ở đây sẽ có 2 trường hợp:
  - **Trường hợp 1.1.** Nếu cân thăng bằng, suy ra đồng $$c$$ còn lại giả. Ta cân lần 3 sẽ biết nặng nhẹ.
  - **Trường hợp 1.2.** Nếu cân lệch, ta biết đồng giả trong 3 đồng $$ccc$$, và ta biết được nặng hay nhẹ. Lần cuối đơn giản cân 2 đồng trong số 3 đồng $$ccc$$ này với nhau. Nếu cân bằng, $$c$$ còn lại giả (đã biết nặng nhẹ), nếu không cân bằng, cũng xác định được.

**Trường hợp 2.** Nếu cân lệch, ta suy ra 4 đồng $$cccc$$ đều thật. Không mất tính tổng quát, giả sử $$aaaa < bbbb$$.

- **Lần 2:** Cân $$accc$$ và $$baaa$$ (mấu chốt ở đây là tách nhóm $$a$$ và $$b$$ ra sao cho thành 1 bộ 1 đồng và 1 bộ 3 đồng). Có 3 trường hợp như sau:
  - **Trường hợp 2.1.** Nếu cân bằng, suy ra 3 đồng $$bbb$$ còn lại là giả nặng, và với lần cuối ta sẽ xác định được.
  - **Trường hợp 2.2.** Nếu $$accc < baaa$$ thì hoặc đồng $$a$$ này giả nhẹ, hoặc đồng $$b$$ giả nặng. Lần cuối cân $$c$$ và $$a$$ hoặc $$b$$ ta sẽ xác định được.
  - **Trường hợp 2.3.** Nếu $$accc > baaa$$ thì đồng giả trong 3 đồng $$aaa$$, và là giả nhẹ. Với lần cuối ta cũng xác định được.

Và như vậy, bài toán được giải quyết trọn vẹn với 3 lần cân.

### 2.2. Cách giải gán nhãn

Cách giải này theo ghi nhận của chúng tôi được đề xuất bởi Brian D. Bundy vào năm 1996 ở [4]. Trước khi đi vào phân tích cách giải này, chúng tôi nêu một đáp án ví dụ như sau: gán số từ 1 đến 12 cho 12 đồng và thực hiện 3 lần cân:

- **Lần 1:** Cân $$(1, 2, 7, 10)$$ và $$(3, 4, 6, 9)$$
- **Lần 2:** Cân $$(1, 3, 8, 11)$$ và $$(2, 5, 6, 7)$$
- **Lần 3:** Cân $$(2, 3, 9, 12)$$ và $$(1, 4, 5, 8)$$

Khi đó với kết quả 3 lần cân, cách làm này sẽ xác định được đồng nào là giả và giả nặng hay nhẹ! Ví dụ nếu như ta có 3 kết quả là lần 1: bằng nhau, lần 2: bên phải nặng hơn, lần 3: bên trái nặng hơn, ta sẽ biết đồng giả là đồng 8 và đồng này nhẹ hơn.

Làm sao có được điều này? Ta thấy rằng mỗi lần cân sẽ có 3 khả năng, cân bằng (ký hiệu $$0$$), bên trái nặng hơn (ký hiệu $$T$$) hoặc bên phải nặng hơn (ký hiệu $$P$$). Và ứng với 12 đồng thì ta có 24 khả năng là mỗi đồng là giả và giả nặng hay giả nhẹ. Do vậy, cách làm là tìm cách chia các quả cân sao cho mỗi bộ kết quả của 3 lần cân sẽ ứng với một đáp số duy nhất, ví dụ như kết quả $$TTP$$ ta sẽ có tương ứng đáp số "đồng 1 giả nặng", kết quả $$TPT$$ sẽ có đáp số "đồng 2 giả nặng"... Cách làm này không những chỉ ra đồng giả, và giả nặng hay nhẹ mà còn chỉ ra cách xếp các quả cân như thế nào cho phù hợp.

Bây giờ ta cùng phân tích cách làm. Xét 2 nhận xét sau:

- **Nhận xét 1:** Ta có 27 khả năng khác nhau của các lần cân ($$3^3 = 27$$) và 24 kết quả phân biệt. Ta loại bỏ trường hợp cùng đặt một đồng ở cùng 1 bên cân trong cả 3 lần cân (do đặt như vậy thì sẽ không cân đủ). Khi đó 3 trường hợp $$000$$, $$TTT$$ và $$PPP$$ bị loại bỏ và ta còn lại 24 khả năng ứng với 24 đáp số!
- **Nhận xét 2:** Ta thấy nếu kết quả $$0PT$$ ứng với đáp án "đồng 8 giả nhẹ" thì kết quả đối xứng là $$0TP$$, phải cho ra "đồng 8 giả nặng" do $$0TP$$ cho thấy đồng 8 (giả) xuất hiện ở 2 lần cân sau. Vì vậy ta có thể phân 24 khả năng thành 2 nhóm, mỗi nhóm ứng với 12 đồng xu.

Hai nhận xét trên chính là cơ sở để tìm ra cách gán: Ta ghi ra 12 phương án phân biệt và không chứa phương án đối xứng thành 12 cột, 3 dòng, mỗi dòng có đúng 4 $$0$$, 4 $$T$$ và 4 $$P$$ và không có cột nào có $$000$$, $$TTT$$, hoặc $$PPP$$. Sau đó gán thứ tự từ 1 đến 12 ứng với 12 đồng.

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|----|----|----|
| T | T | T | T | P | P | P | P | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | T | T | T | T | P | P | P | P | 0 |
| T | P | 0 | P | 0 | T | P | 0 | T | P | 0 | T |

Ví dụ như trên (để tìm ra cách gán thỏa yêu cầu không khó nhưng cũng cần phải có chiến thuật, ở đây chúng tôi xin phép lược bớt và cách gán sau đây cũng chính là gợi ý):

Để chọn các đồng xu trong các lần cân, ta đặt theo từng dòng, nếu là $$T$$, ta đặt đồng xu bên trái và $$P$$, ta đặt bên phải. Khi đó nếu phương án ra đúng với thứ tự, sẽ là giả nặng và ngược lại ta xét đối xứng và có giả nhẹ. Với phương án như ví dụ ở trên, ta có:

- **Lần 1:** $$(1, 2, 3, 4)$$ và $$(5, 6, 7, 8)$$
- **Lần 2:** $$(4, 5, 6, 7)$$ và $$(8, 9, 10, 11)$$
- **Lần 3:** $$(1, 6, 9, 12)$$ và $$(2, 4, 7, 10)$$

Ta thấy đây là một cách sắp xếp các đồng xu khác với cách nêu ra đầu tiên. Thử xét vài ví dụ như sau:

- Nếu như kết quả là $$TTP$$, tra vào bảng đã lập ta thấy sẽ ứng với "4", và vì vậy đây là "4 giả nặng".
- Nếu kết quả là $$P0T$$, tra vào bảng ta thấy không có, vậy đó là giả nhẹ, và lấy đối xứng ta có $$T0P$$, ứng với đồng 2, vậy đây là "2 giả nhẹ".

Và với cách làm này, ta có thể tổng quát lên với $$n$$ lớn hơn 3. Các mở rộng khác của bài toán cũng có thể làm dựa trên cơ sở này. Tuy nhiên, nhược điểm là với $$n$$ lớn, để tránh sai sót trong gán nhãn thường ta cần đến sự trợ giúp của máy tính.

### 2.3. Cách giải Jack Wert

Đây là cách giải yêu thích nhất của người viết bài này, theo ghi nhận của trang Cut The Knot thì lời giải được đưa ra bởi Jack Wert [5], do vậy chúng tôi dùng tên tác giả để gọi cho phương pháp này.

Về mặt ý tưởng, cách làm này khá giống như cách đầu tiên, nhưng được tác giả phát biểu ở hình thức dễ hiểu hơn và có thể tổng quát hóa lên với trường hợp $$n > 3$$ khá dễ dàng.

Cách làm của Jack Wert cho bài toán này như sau:

Chia 12 đồng thành 3 nhóm, mỗi nhóm 4 đồng và trong mỗi nhóm chia thành một "đống" 3 đồng và một "đống" 1 đồng lẻ (ví dụ như gói 3 đồng này vào một bao giấy và giả sử khối lượng bao bằng 0).

- **Lần 1:** Đặt ở mỗi đĩa cân 2 nhóm đầu tiên và ghi nhận tình trạng cân.
- **Lần 2:** Hoán đổi các "đống" lớn: "đống" ở cân bên trái qua cân bên phải, "đống" ở cân bên phải đặt ra ngoài và "đống" chưa cân đặt ở cân bên trái. Ghi nhận tình trạng cân.

Nếu tình trạng cân thay đổi: ta xác định được đống nào có chứa đồng giả, và giả nặng hay giả nhẹ. Với 1 lần cân còn lại, ta sẽ biết được đồng giả này. Nếu tình trạng cân không thay đổi: ta biết đồng giả sẽ ở vào một trong các đồng lẻ và với 1 lần cân, ta cũng xác định được đồng giả này và biết được giả nặng hay giả nhẹ. Một cách lý giải tuyệt đẹp mà không cần phải gán nhãn!

Bây giờ chúng ta hãy thử xem làm cách nào để mở rộng cách giải này cho $$n$$ lớn hơn, ví dụ 1092 đồng với 7 lần cân: ta cũng chia thành 3 nhóm, mỗi nhóm gồm 364 đồng. Sau đó, trong mỗi nhóm, ta "gói" các đồng thành từng đống 243, 81, 27, 9, 3, 1 đồng (6 "đống").

- **Lần 1:** Đặt toàn bộ 6 đống của mỗi 2 nhóm lên cân. Ghi nhận tình trạng cân.
- **Lần 2:** Hoán đổi đống lớn nhất (chứa 243 đồng) từ cân bên trái sang cân bên phải, từ cân bên phải ra ngoài và từ bên ngoài vào cân bên trái. Ghi nhận tình trạng cân.

Nếu tình trạng cân thay đổi, ta biết đống nào chứa đồng giả và nặng hay nhẹ tương ứng. Và ta tìm được đồng giả trong 243 đồng này sau 5 lần cân ($$3^5 = 243$$, do đã biết giả nặng hay giả nhẹ).

Nếu cân không thay đổi, hoán chuyển đến đống thứ 2 (đống chứa 81 đồng) và ghi nhận tình trạng cân. Nếu cân thay đổi, ta biết đồng giả ở đống nào cùng với tính nặng/nhẹ tương ứng, và tìm ra được đồng này sau 4 lần cân. Nếu cân lại không thay đổi tình trạng, ta lại tiếp tục hoán chuyển đống tiếp theo (27 đồng) và cứ như vậy cho đến đống cuối cùng, và ta luôn sử dụng tối đa 7 lần cân!

Bằng cách làm này, dễ thấy lời giải tổng quát với $$n$$ lần cân, ta có thể xác định được đồng giả và là giả nặng hay giả nhẹ trong $$(3^n - 3)/2$$ đồng!

## 3. Nặng hơn hay nhẹ hơn?

Bài toán cân tiền thứ 3 này chúng tôi trích nguồn quen thuộc từ blog của Tanya Khovanova, là một biến thể khá thú vị (nhưng dễ hơn) của bài toán ở trên.

> Có $$N > 2$$ đồng xu giống hệt nhau, trong đó có một đồng giả có khối lượng khác với các đồng còn lại, nhưng không biết nặng hơn hay nhẹ hơn. Sử dụng cân đĩa và không sử dụng thêm quả cân, hãy xác định số lần cân ít nhất để xác định đồng giả là nặng hơn hay nhẹ hơn so với các đồng khác mà không yêu cầu phải xác định cụ thể đồng giả này.

Sau đây là lời giải của bài toán được đăng bởi tác giả (Tanya Khovanova): Chỉ cần 2 lần cân là ta có thể xác định được đồng giả là nặng hơn hay nhẹ hơn so với các đồng còn lại.

- Trường hợp $$N = 3$$, đơn giản ta chỉ so sánh từng cặp hai đồng xu với nhau.
- Xét trường hợp $$N = 4$$. Ta cân lần đầu mỗi bên 2 đồng. Cân không thể cân bằng. Không mất tính tổng quát, giả sử cân bên trái nhẹ hơn. Lần 2 so sánh 2 đồng bất kỳ ở cân bên trái, nếu cân bằng, ta biết đồng giả ở nhóm còn lại và biết được là giả nặng. Nếu cân lệch, ta biết được đồng nhẹ hơn là giả nhẹ.
- Như vậy, ta có thể tổng quát lên trường hợp $$N = 3k$$ và $$N = 4k$$ với cách làm tương tự.
- Với $$N$$ bất kỳ, ta có thể tách $$N$$ ra làm 3 nhóm với số lượng $$a, a$$, và $$b$$ sao cho $$a \le b \le 2a$$. Lần đầu ta cân 2 nhóm $$a$$, nếu cân thăng bằng, ta có $$2a$$ đồng đều thật, và cân lần 2 với $$b$$ đồng mỗi bên. Nếu cân lệch, ta biết $$b$$ đồng còn lại là thật và ta sẽ cân tiếp $$a$$ đồng từ $$b$$ với một trong 2 nhóm $$a$$ đã cân.
- Cách làm này còn thiếu cho trường hợp $$N = 5$$, vì với $$N = 5$$ ta không thể tách ra thành 3 nhóm như yêu cầu của cách giải trên. Với $$N = 5$$, lần đầu ta cân mỗi bên 2 đồng. Nếu cân thăng bằng, ta cân lần cuối với một đồng bất kỳ trong 4 đồng này và đồng còn lại. Nếu cân lệch, ta làm như lần cân thứ 2 cho trường hợp $$N = 4$$. Và như vậy bài toán đã được giải quyết.

## 4. Bài toán 10 đồng xu

Ở bài toán này, chúng tôi giới thiệu một bài toán khá khó, và được giải quyết từ cách đây gần 20 năm (1997) bởi một nhà toán học Việt Nam quen thuộc với Epsilon ở các số trước: Giáo sư Vũ Hà Văn (bạn đọc có thể xem chi tiết hơn ở [3]).

Chúng tôi phát biểu bài toán này ở dạng đơn giản với 10 đồng xu như sau:

> Cho 10 đồng xu, trong đó có một số đồng giả. Biết rằng các đồng thật nặng bằng nhau. Các đồng giả cũng đôi một nặng bằng nhau nhưng có khối lượng khác với đồng thật. Với một cân đĩa và không sử dụng thêm quả cân, bằng 3 lần cân hãy cho biết 10 đồng này liệu có phải cùng loại?

Phát biểu tổng quát hơn của bài toán này như sau:

> Cho một tập gồm $$m$$ đồng xu với tối đa 2 loại khối lượng khác nhau. Hãy xác định liệu tất cả các đồng này có cùng khối lượng bằng ít lần cân nhất.

Bạn đọc có thể tham khảo lời giải chi tiết hơn ở [3], trong mục này chúng tôi sử dụng lời giải sơ cấp và cụ thể trong trường hợp $$N = 10$$ này như sau:

Trước tiên, đánh số các đồng xu từ 1 đến 10. Dễ thấy, nếu như trong một lần cân bất kỳ, cân chênh lệch thì ta giải quyết được bài toán. Do vậy, giả sử rằng cân luôn cân bằng trong cả 3 lần cân.

Xét 2 nhóm: nhóm 1 chỉ gồm đồng 1, nhóm 2 gồm 2 đồng 2 và 3. Gọi $$a$$ và $$b$$ lần lượt là số đồng giả ở 2 nhóm này. Như vậy ta có $$a = 0$$ hoặc $$a = 1$$ và $$b = 0$$, hoặc $$b = 1$$, hoặc $$b = 2$$.

- **Lần 1:** Cân 3 đồng $$(1, 2, 3)$$ và 3 đồng $$(4, 5, 6)$$. Do cân cân bằng nên ta biết số đồng giả ở 3 đồng $$(4, 5, 6)$$ là $$a + b$$.
- **Lần 2:** Cân 4 đồng còn lại $$(7, 8, 9, 10)$$ và 4 đồng $$(1, 4, 5, 6)$$. Do cân cân bằng nên ta biết số đồng giả ở 4 đồng $$(7, 8, 9, 10)$$ này là $$2a + b$$.
- **Lần 3:** Cân $$(1, 7, 8, 9, 10)$$ và $$(2, 3, 4, 5, 6)$$. Do cân cân bằng nên ta có $$3a + b = a + 2b$$, suy ra $$2a = b$$. Điều này nghĩa là hoặc $$a = b = 0$$ (nghĩa là tất cả các đồng đều thật) hoặc $$a = 1$$ và $$b = 2$$ (nghĩa là tất cả các đồng đều giả). Trong cả 2 tình huống, ta đều chỉ ra được tất cả các đồng này có cùng khối lượng với nhau hay không!

## 5. Bài toán 9 đồng xu

Chúng tôi bắt đầu và kết thúc cho chuyên mục này đều với các bài toán 9 đồng xu, 2 lần cân, và bài toán cuối cùng này như sau:

> Có 9 đồng xu, trên mỗi đồng có ghi các con số từ 1 đến 9 cho biết khối lượng tương ứng của chúng là 1gr, 2gr, ..., 9gr. Biết rằng có một đồng trong số này bị lỗi và có khối lượng nhẹ hơn khối lượng được quy định. Với một chiếc cân đĩa và không sử dụng thêm quả cân, liệu rằng với 2 lần cân, có thể chỉ ra đồng bị lỗi này?

Lời giải bài toán này khá đơn giản và chúng tôi xin dành cho độc giả. Chúng tôi cũng kết thúc chuyên mục tại đây và hẹn gặp lại trong số tới, với chuyên đề bài toán cân tiền với cân số.

## Tài liệu tham khảo

1. F. J. Dyson and R. C. Lyness, *Math. Gazette*, vol. 30, 1946.
2. R. Bellman and B. Glass, "On various versions of the defective coin problem," *Information and Control*, vol. 4, pp. 118–131, 1961.
3. D. N. Kozlov, V. H. Vu, "Coins and Cones," *Journal of Combinatorial Theory, Series A*, vol. 78, no. 1, pp. 1–14, 1997.
4. B. D. Bundy, "The Oddball Problem," *Mathematical Spectrum*, vol. 29, no. 1, pp. 14–15, 1996/7.
5. A. Bogomolny, "Odd Coin Problems: the 120 marble problem - five weighings" from *Interactive Mathematics Miscellany and Puzzles*, `www.cut-the-knot.org/blue/OddCoinProblems.shtml`, Accessed 09 October 2015.
