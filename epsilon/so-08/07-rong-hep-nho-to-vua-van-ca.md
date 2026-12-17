---
layout: epsilon_article
issue_slug: "so-08"
slug: "07-rong-hep-nho-to-vua-van-ca"
section: "Toán học hiện đại"
title: "Rộng hẹp nhỏ to vừa vặn cả (Giới thiệu Tôpô học)"
author: "Nguyễn Hữu Việt Hưng"
pages: "47–54"
year: 2016
lang: vi
permalink: /epsilon/so-08/rong-hep-nho-to-vua-van-ca/
---

*Nguyễn Hữu Việt Hưng (Trường ĐH Khoa học Tự nhiên, ĐHQG - Hà Nội)*

Trong hình học, có những bài toán mà lời giải hoàn toàn không phụ thuộc vào kích thước to nhỏ, rộng hẹp hay dài ngắn của các đối tượng. Lĩnh vực nghiên cứu những tính chất bất biến như vậy gọi là **Tôpô học** (*Topology*). Khác với người làm bất động sản vốn quan tâm đến diện tích hay hình vuông méo, các nhà tôpô học chỉ chú ý đến hình dáng tổng thể và vị trí tương đối của các thành phần.

Leonhard Euler (1707–1783), nhà toán học vĩ đại người Thụy Sĩ, được xem là cha đẻ của ngành Tôpô học thông qua việc giải quyết hai bài toán kinh điển dưới đây.

## 1. Bài toán về bảy chiếc cầu ở Königsberg

Königsberg là một thành phố cổ thuộc Vương quốc Phổ (và nước Đức cho đến năm 1945), sau Đại chiến Thế giới thứ hai thuộc Liên Xô cũ rồi Nga và được đổi tên thành Kaliningrad. Ở thành phố này có 7 chiếc cầu nối hai bờ sông và hai cù lao trên sông Pregel như sơ đồ dưới đây.

![Bản đồ bảy chiếc cầu ở thành phố Königsberg](/public/epsilon/so-08/figures/fig07-1.svg)

Cư dân Königsberg xưa kia đặt câu hỏi: *Liệu có thể thực hiện một hành trình đi qua tất cả 7 chiếc cầu sao cho mỗi chiếc cầu chỉ đi qua đúng một lần, không lặp lại hay không?*

Nhận xét cốt lõi là bài toán không phụ thuộc vào độ rộng của dòng sông, chiều dài của các cây cầu hay diện tích các cù lao, mà chỉ phụ thuộc vào cách chúng kết nối với nhau. Năm 1735, Euler đã chứng minh rằng hành trình như vậy là không thể thực hiện được.

Để mô hình hóa, ta thay mỗi bờ sông và mỗi cù lao bằng một điểm gọi là **đỉnh**, và thay mỗi chiếc cầu bằng một đường nối hai đỉnh gọi là **cạnh**. Hình thu được là một **đồ thị**. Bài toán 7 chiếc cầu trở thành bài toán quen thuộc: "vẽ đồ thị bằng một nét" mà không nhấc bút và không tô lại cạnh nào.

![Đồ thị mô hình hóa bảy chiếc cầu Königsberg](/public/epsilon/so-08/figures/fig07-2.svg)

Một trò chơi tương tự rất phổ biến là vẽ hình chiếc phong bì chỉ bằng một nét bút.

![Hình chiếc phong bì với các đỉnh và cạnh](/public/epsilon/so-08/figures/fig07-3.svg)

### Phân tích qua đỉnh chẵn và đỉnh lẻ

Mỗi khi đường đi đi qua một đỉnh (không phải điểm đầu hay điểm cuối), nó dùng hết 2 cạnh gắn với đỉnh đó: một cạnh đi vào và một cạnh đi ra. Do đó, số cạnh chưa đi qua tại đỉnh đó giảm đi 2.

- Nếu một đỉnh có số cạnh nối tới là số chẵn (gọi là **đỉnh chẵn**), thì mỗi lần đi vào đỉnh đó ta luôn còn ít nhất một cạnh để đi ra.
- Nếu một đỉnh có số cạnh nối tới là số lẻ, chẳng hạn $$2k + 1$$ cạnh (gọi là **đỉnh lẻ**), thì sau $$k$$ lần đi qua, đến lần thứ $$k + 1$$ ta đi vào đỉnh đó sẽ không còn đường thoát ra.

Vì vậy, các đỉnh lẻ đóng vai trò là điểm chặn (điểm đầu hoặc điểm cuối của một nét vẽ). Nếu xuất phát từ một đỉnh chẵn khi đồ thị vẫn còn đỉnh lẻ, ta sẽ vô tình biến đỉnh chẵn đó thành đỉnh lẻ cho phần còn lại.

Ta chỉ cần xét các **đồ thị liên thông** (giữa hai đỉnh bất kỳ luôn có đường nối; đồ thị không liên thông có thể quy về vẽ từng thành phần liên thông). Từ lập luận về bậc của đỉnh, ta có các kết quả sau:

1. Trong mọi đồ thị, số đỉnh lẻ luôn là một số chẵn.
2. Một đồ thị liên thông không có đỉnh lẻ nào cần tối thiểu $$1$$ nét vẽ (nét vẽ bắt đầu và kết thúc tại cùng một đỉnh chẵn).
3. Một đồ thị liên thông có $$2n$$ đỉnh lẻ ($$n > 0$$) cần tối thiểu $$n$$ nét vẽ.

**Thuật toán vẽ:** Nếu đồ thị có đỉnh lẻ, xuất phát từ một đỉnh lẻ bất kỳ và đi tùy ý dọc theo các cạnh chưa đi cho tới khi dừng lại; khi đó điểm dừng chắc chắn là một đỉnh lẻ khác. Nét vẽ này khử được 2 đỉnh lẻ. Lặp lại quá trình cho tới khi hết đỉnh lẻ (nếu không còn đỉnh lẻ mà vẫn còn cạnh chưa vẽ trên một thành phần liên thông, xuất phát từ một đỉnh chẵn bất kỳ và vẽ đến khi quay lại chính đỉnh đó).

**Áp dụng:**
- Chiếc phong bì có 5 đỉnh, trong đó 4 góc là 4 đỉnh lẻ, nên không thể vẽ bằng 1 nét; cần tối thiểu $$\frac{4}{2} = 2$$ nét.
- Đồ thị 7 cây cầu ở Königsberg có 4 đỉnh và cả 4 đỉnh đều là đỉnh lẻ (bậc 3, 3, 3, 5). Do đó không thể vẽ bằng 1 nét mà cần tối thiểu $$\frac{4}{2} = 2$$ nét. Đây là lý do không ai có thể đi qua tất cả 7 chiếc cầu mỗi cầu đúng một lần.

## 2. Bài toán về số mặt, số cạnh và số đỉnh của đa diện

Euler còn chứng minh một định lý nổi tiếng về đa diện lồi:

**Định lý Euler.** *Trong bất kỳ đa diện lồi nào, gọi $$m$$ là số mặt, $$c$$ là số cạnh và $$d$$ là số đỉnh, ta luôn có:*

$$m - c + d = 2.$$

**Ví dụ:**
- Với tứ diện: $$m = 4$$, $$c = 6$$, $$d = 4$$, nên $$m - c + d = 4 - 6 + 4 = 2$$.
- Với hình hộp chữ nhật: $$m = 6$$, $$c = 12$$, $$d = 8$$, nên $$m - c + d = 6 - 12 + 8 = 2$$.

![Tứ diện và hình hộp chữ nhật thỏa mãn công thức Euler](/public/epsilon/so-08/figures/fig07-4.svg)

Lý do xuất hiện dấu cộng và dấu trừ xen kẽ: mặt là yếu tố 2 chiều (chẵn), đỉnh là yếu tố 0 chiều (chẵn) nên mang dấu cộng; còn cạnh là yếu tố 1 chiều (lẻ) nên mang dấu trừ.

Tương tự bài toán 7 chiếc cầu, công thức trên không phụ thuộc vào kích thước to hay nhỏ của đa diện. Nếu tưởng tượng đa diện lồi làm bằng cao su và thổi phồng lên thành một quả bóng hình cầu, các mặt, cạnh, đỉnh của đa diện biến thành các mặt cong, cạnh cong và đỉnh trên mặt cầu. Khi đó, định lý Euler thực chất là một định lý về **mặt cầu**: với mọi cách phân chia mặt cầu thành các đa giác cong, ta luôn có $$m - c + d = 2$$. Hơn nữa, mọi hình thu được từ mặt cầu qua một phép biến đổi liên tục (như co giãn màng cao su không làm rách hay dán dính) — gọi là **phép biến đổi tôpô** — đều giữ nguyên giá trị này.

### Đặc số Euler – Poincaré và phân loại mặt

Thay mặt cầu bằng **mặt xuyến** (hình cái săm ô tô): ta có thể cắt mặt xuyến bằng 2 đường ($$c = 2$$): một đường vòng quanh tiết diện và một đường chạy dọc theo chu vi vòng xuyến. Hai đường cắt nhau tại đúng 1 điểm ($$d = 1$$) và trải mặt xuyến thành 1 hình chữ nhật ($$m = 1$$). Do đó giá trị đặc trưng là:

$$m - c + d = 1 - 2 + 1 = 0.$$

Tiếp theo, xét **mặt xuyến kép** (dính 2 mặt xuyến lại với nhau). Với cách phân chia thích hợp gồm 2 hình chữ nhật cong ($$m = 2$$), 6 cạnh cong ($$c = 6$$) và 2 đỉnh giao nhau ($$d = 2$$), ta thu được:

$$m - c + d = 2 - 6 + 2 = -2.$$

![Đặc số Euler của mặt cầu, mặt xuyến và mặt xuyến kép](/public/epsilon/so-08/figures/fig07-5.svg)

Tổng quát, một mặt xuyến có $$g$$ lỗ (gọi là có **giống** — *genus* — bằng $$g$$) có giá trị đặc trưng bằng:

$$m - c + d = -2(g - 1) = 2 - 2g.$$

Trong tôpô hiện đại, kết quả này được mở rộng thành **đặc số Euler – Poincaré** (do Henri Poincaré, 1854–1912, phát triển cho số chiều tùy ý): nếu phân chia một vật thể $$n$$ chiều thành các phần tử kiểu đa diện, tổng số phần tử chiều chẵn trừ tổng số phần tử chiều lẻ luôn là một bất biến tôpô. Nếu hai vật thể có đặc số Euler khác nhau (như mặt cầu với $$\chi = 2$$, mặt xuyến với $$\chi = 0$$, mặt xuyến kép với $$\chi = -2$$), chúng không thể biến đổi liên tục thuận nghịch thành nhau được — tức là chúng không cùng kiểu tôpô.

Sâu sắc hơn, định lý phân loại mặt của Riemann khẳng định rằng mọi mặt 2 chiều trơn, bị chặn và có hướng đều được xác định hoàn toàn về mặt tôpô chỉ bởi số lỗ (giống $$g$$) của nó.

### Một hệ quả đáng kinh ngạc: Định lý điểm bất động Brouwer

Từ tư duy co giãn liên tục, ta có một khẳng định thú vị: *Dù nhào nặn một cục bột hình chiếc bánh mì kỹ đến đâu, miễn là sau khi nặn xong cục bột vẫn giữ nguyên hình dáng ban đầu và đặt đúng vào chỗ cũ, thì luôn tồn tại ít nhất một hạt bột không hề thay đổi vị trí.*

**Chứng minh:** Qua một phép biến đổi tôpô, cục bột tương đương với một hình cầu đặc $$B$$ có biên là mặt cầu $$S$$. Giả sử hạt bột tại vị trí $$x \in B$$ chuyển đến vị trí $$f(x) \in B$$ sau khi nhào nặn, trong đó $$f : B \to B$$ là ánh xạ liên tục.

![Minh họa chứng minh định lý điểm bất động trên hình cầu](/public/epsilon/so-08/figures/fig07-6.svg)

1. **Bổ đề:** Không tồn tại phép biến hình liên tục nào biến toàn bộ hình cầu đặc $$B$$ lên biên $$S$$ mà giữ nguyên mọi điểm trên $$S$$ (vì khi đó biên $$S$$ của $$B$$ phải biến thành biên của chính $$S$$, điều này vô lý trong tôpô).
2. **Phản chứng:** Giả sử không có hạt bột nào đứng yên, tức là $$f(x) \neq x$$ với mọi $$x \in B$$. Khi đó, với mỗi $$x \in B$$, tia xuất phát từ $$f(x)$$ đi qua $$x$$ và kéo dài sẽ cắt mặt cầu $$S$$ tại một điểm duy nhất, ký hiệu là $$g(x)$$. Ánh xạ $$x \mapsto g(x)$$ là liên tục, biến $$B$$ vào $$S$$, và nếu $$x \in S$$ thì tia từ $$f(x)$$ qua $$x$$ cắt $$S$$ tại chính $$x$$ nên $$g(x) = x$$. Điều này mâu thuẫn với bước 1. Vậy tồn tại ít nhất một điểm $$x \in B$$ sao cho $$f(x) = x$$.

---

### Liên hệ văn hóa và lời kết

Khép lại phần giới thiệu, tác giả dùng những ví von hóm hỉnh về sự "bất biến kích thước": trong đời sống thường nhật hay mua bán đất đai, kích cỡ to nhỏ là tối quan trọng, nhưng trong tôpô học — cũng như một nguyên lý hài hòa nào đó của tự nhiên — kích cỡ không còn là rào cản.

Tác giả đặc biệt nhắc đến nữ sĩ **Hồ Xuân Hương** (1772–1822) như một người có trực giác tôpô đầy thi vị, sống gần như cùng thời với Leonhard Euler (1707–1783). Trong bài thơ *Dệt cửi*, bà từng viết những câu thơ nói về sự "vừa vặn cả" bất kể rộng hẹp, ngắn dài hay khuôn khổ khác nhau. Qua đó, tác giả bày tỏ niềm tự hào và cảm hứng của các thế hệ làm tôpô Việt Nam khi tìm thấy sự đồng điệu bất ngờ giữa tư tưởng toán học hiện đại và văn chương dân tộc, trước khi khép lại bài viết bằng câu chuyện vui về một nhà môi giới bất động sản vẫn còn băn khoăn trước cách nhìn "coi kích thước như nhau" của các nhà tôpô học.
