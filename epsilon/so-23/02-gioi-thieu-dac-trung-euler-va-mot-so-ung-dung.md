---
layout: epsilon_article
issue_slug: "so-23"
slug: "02-gioi-thieu-dac-trung-euler-va-mot-so-ung-dung"
section: "Toán học thường thức"
title: "Giới thiệu đặc trưng Euler và một số ứng dụng"
author: "Trần Thị Ánh Dương"
pages: "5–26"
year: 2023
lang: vi
permalink: /epsilon/so-23/gioi-thieu-dac-trung-euler-va-mot-so-ung-dung/
---

*Trần Thị Ánh Dương (Trường Phổ thông Trung học Lê Chân, Hải Phòng)*

**Giới thiệu.** Bài viết giới thiệu một số chứng minh công thức $$F - V + E = 2$$ (đặc trưng Euler) và một số ứng dụng của đặc trưng Euler.

***

## 1. Mở đầu

Đặc trưng Euler, hay công thức $$F - V + E = 2$$ là một trong 17 phương trình làm thay đổi thế giới (xem [1]). Do tính bản chất và quan trọng của công thức này, đặc trưng Euler có đến vài chục cách chứng minh (xem [7]) và có nhiều ứng dụng (xem, thí dụ, [6]).

Đặc trưng Euler (còn được gọi là *bất biến Euler*, *công thức Euler*, hoặc *đặc trưng Euler–Poincaré*) là một bất biến tôpô, là số không đổi đặc trưng cho hình dạng hoặc cấu trúc của một không gian tôpô không phụ thuộc vào cách nó bị biến dạng. Đặc trưng Euler thường được ký hiệu là $$\mathcal{X}$$. Đặc trưng Euler $$\mathcal{X}(S)$$ của một đa giác phẳng $$S$$ được chia thành các tam giác bằng số đỉnh trừ đi số cạnh cộng với số mặt của tam giác trong đa giác đó:

$$\mathcal{X}(S) = V - E + F.$$

Đa diện lồi bất kì cũng có đặc trưng

$$\mathcal{X} = V - E + F = 2,$$

trong đó $$V$$, $$E$$ và $$F$$ tương ứng là số đỉnh (góc), các cạnh và mặt của khối đa diện.

Kết quả này cũng còn được gọi là *công thức đa diện Euler* hoặc *định lý đa diện Euler*. Đặc trưng Euler đã được xác định cho các khối đa diện và được sử dụng để chứng minh định lý về số các khối đa diện đều khác nhau (phân loại các khối Platon). Leonhard Euler, tên của ông được đặt cho khái niệm này, đã có các công trình nghiên cứu đầu tiên về đặc trưng này. Ta có:

| Tên | Đỉnh $$V$$ | Cạnh $$E$$ | Mặt $$F$$ | $$\mathcal{X} = V - E + F$$ |
| :--- | :---: | :---: | :---: | :---: |
| **Tứ diện** | $$4$$ | $$6$$ | $$4$$ | $$2$$ |
| **Hình lập phương** | $$8$$ | $$12$$ | $$6$$ | $$2$$ |
| **Bát diện** | $$6$$ | $$12$$ | $$8$$ | $$2$$ |
| **Thập nhị diện** | $$20$$ | $$30$$ | $$12$$ | $$2$$ |
| **Nhị thập diện** | $$12$$ | $$30$$ | $$20$$ | $$2$$ |

![Hình 1. Các khối đa diện Platon.](/public/epsilon/so-23/figures/fig02-1.svg)

*Hình 1. Các khối đa diện Platon.*

Ta cũng có thể mở rộng đặc trưng Euler (tức công thức $$\mathcal{X} = 2$$) cho hình cầu và áp dụng cho các khối đa diện cầu. Bài viết này giới hạn trong phạm vi giới thiệu một số cách chứng minh cơ bản và một số ứng dụng tiêu biểu của đặc trưng Euler.

---

## 2. Một số chứng minh công thức đặc trưng Euler

Mục này trình bày một số cách chứng minh công thức đặc trưng Euler.

### 2.1. Chứng minh dựa trên lý thuyết đồ thị

Biểu diễn phẳng của một đồ thị chia mặt phẳng thành các miền, kể cả miền vô hạn. Ví dụ biểu diễn phẳng của đồ thị trên Hình 2 chia mặt phẳng thành 4 miền. Euler đã tìm ra mối quan hệ giữa số miền, số đỉnh và số cạnh của một đồ thị phẳng. Ta có:

**Định lý 1.** Nếu $$G$$ là một đồ thị phẳng liên thông có $$V$$ đỉnh, $$E$$ cạnh và $$F$$ miền thì

$$V - E + F = 2.$$

#### 2.1.1. Chứng minh 1

*(Xem thêm chứng minh này ở [2], trang 584.)*

Trước tiên ta xác định biểu diễn phẳng của $$G$$. Ta sẽ chứng minh định lí bằng cách xây dựng một dãy các đồ thị con $$G_1, G_2, \dots, G_e = G$$, mỗi bước ghép thêm một cạnh vào đồ thị ở bước trước. Điều này làm được khi sử dụng phương pháp quy nạp toán học.

Lấy tùy ý một cạnh của $$G$$ để nhận được $$G_1$$. Để nhận được $$G_n$$ từ $$G_{n-1}$$ ta thêm tùy ý một cạnh liên thuộc với một đỉnh của $$G_{n-1}$$ và thêm một đỉnh khác liên thuộc với cạnh mới đó, nếu nó chưa có trong $$G_{n-1}$$. Điều này làm được vì $$G$$ liên thông. $$G$$ sẽ nhận được sau khi $$e$$ cạnh được ghép thêm vào các đồ thị tạo ra trước. Gọi $$R_n$$, $$E_n$$ và $$V_n$$ tương ứng là số miền, số cạnh và số đỉnh của biểu diễn phẳng của $$G_n$$ do biểu diễn phẳng của $$G$$ sinh ra. Hệ thức $$R_1 = E_1 - V_1 + 2$$ là đúng với $$G_1$$ vì $$E_1 = 1$$, $$V_1 = 2$$ và $$R_1 = 1$$.

Bây giờ giả sử theo quy nạp rằng $$R_n = E_n - V_n + 2$$. Gọi $$\{a_{n+1}, b_{n+1}\}$$ là cạnh gộp vào $$G_n$$ để được $$G_{n+1}$$. Có hai khả năng xảy ra:

![Hai trường hợp khi thêm cạnh vào đồ thị phẳng](/public/epsilon/so-23/figures/fig02-2.svg)

* **Trường hợp 1.** Cả hai đỉnh $$a_{n+1}, b_{n+1}$$ đã thuộc $$G_n$$. Khi đó chúng phải ở trên biên của miền chung $$R$$, nếu không thì không thể gộp cạnh $$\{a_{n+1}, b_{n+1}\}$$ vào $$G_n$$ mà không có các cạnh cắt nhau ($$G_{n+1}$$ là phẳng). Cạnh mới này sẽ chia miền $$R$$ thành hai miền con. Do đó $$R_{n+1} = R_n + 1$$, $$E_{n+1} = E_n + 1$$ và $$V_{n+1} = V_n$$. Do vậy ta có công thức $$R_{n+1} = E_{n+1} - V_{n+1} + 2$$.
* **Trường hợp 2.** Một trong hai đỉnh của cạnh mới chưa thuộc $$G_n$$. Giả sử $$a_{n+1}$$ thuộc $$G_n$$ còn $$b_{n+1}$$ không thuộc $$G_n$$. Thêm cạnh này không sinh ra một miền mới nào, vì $$b_{n+1}$$ phải ở trong miền có $$a_{n+1}$$ ở trên biên của nó. Do đó, $$R_{n+1} = R_n$$. Nhưng $$E_{n+1} = E_n + 1$$ và $$V_{n+1} = V_n + 1$$. Mỗi vế của công thức không đổi nên công thức vẫn đúng. Nói cách khác $$R_{n+1} = E_{n+1} - V_{n+1} + 2$$.

Vậy với mọi $$n$$ ta đều có $$R_n = E_n - V_n + 2$$. Vì đồ thị gốc là $$G_e$$ nhận được sau khi thêm $$e$$ cạnh, định lí được chứng minh.

Công thức Euler được minh họa trong ví dụ sau:

> **Ví dụ.** Giả sử đơn đồ thị phẳng liên thông có $$20$$ đỉnh, mỗi đỉnh đều có bậc bằng $$3$$. Biểu diễn phẳng của đồ thị này chia mặt phẳng thành bao nhiêu miền?
>
> **Lời giải.** Đồ thị phẳng này có $$20$$ đỉnh, mỗi đỉnh đều có bậc bằng $$3$$, do vậy $$V = 20$$. Vì tổng số bậc của các đỉnh, $$3V = 3 \cdot 20 = 60$$, bằng hai lần số cạnh, tức là $$2E$$, ta có $$E = 60 : 2 = 30$$. Do vậy theo công thức Euler, số các miền là:
>
> $$R = E - V + 2 = 30 - 20 + 2 = 12.$$

#### 2.1.2. Chứng minh 2

*(Xem thêm chứng minh này ở [4], trang 120.)*

Đồ thị trong Hình 2 có năm đỉnh, bảy cạnh, bốn miền và $$5 - 7 + 4 = 2$$.

![Hình 2. Ví dụ một đồ thị có năm đỉnh, bảy cạnh và bốn miền.](/public/epsilon/so-23/figures/fig02-3.svg)

*Hình 2. Ví dụ một đồ thị có năm đỉnh, bảy cạnh và bốn miền.*

Nếu không tính vùng không giới hạn là miền thì công thức Euler trở thành $$V - E + F = 1$$.

Xét một cây (một đồ thị phẳng liên thông và không có chu trình). Vì cây không có chu trình, miền duy nhất là miền không bị giới hạn, nên công thức Euler $$V - E + 1 = 2$$ hay $$V = E + 1$$. Do đó, số đỉnh của cây lớn hơn số cạnh $$1$$ đơn vị.

Ta dùng cách loại bỏ các cạnh ra khỏi đồ thị để chứng minh định lí. Xét một đồ thị phẳng liên thông. Chọn một cạnh bất kì. Cạnh có thể liên thuộc hai đỉnh hoặc là một khuyên.

![Hình 3. Loại bỏ cạnh a, c, d.](/public/epsilon/so-23/figures/fig02-4.svg)

*Hình 3. Loại bỏ cạnh $$a, c, d$$.*

Giả sử cạnh liên thuộc hai đỉnh. Ta thu nhỏ cạnh cho đến khi nó biến mất hoàn toàn và trở thành một đỉnh. Điều này có thể thực hiện trong đồ thị phẳng (xem loại bỏ cạnh $$a, c, d$$ trong Hình 3). Như vậy sẽ làm cho số cạnh và số đỉnh giảm đi $$1$$ đơn vị. Số miền không đổi. Do đó, giá trị của biểu thức $$V - E + F$$ không thay đổi.

Giả sử cạnh là một khuyên. Ta loại bỏ các cạnh $$b, e$$. Do đó, số cạnh và số miền giảm đi $$1$$ đơn vị. Số đỉnh không thay đổi. Vì vậy, giá trị của biểu thức $$V - E + F$$ không thay đổi.

Tiếp tục quá trình loại bỏ cạnh cho đến khi còn lại một đỉnh duy nhất, không có cạnh và có một miền (miền ngoài). Do đó, $$V - E + F = 2$$.

Bởi vì $$V - E + F$$ không đổi trong suốt quá trình nên $$V - E + F = 2$$ đúng với đồ thị ban đầu.

---

### 2.2. Phương pháp điện tích

#### 2.2.1. Điện tích (Electrical Charge)

*(Xem thêm chứng minh này ở [7].)*

Đặt khối đa diện trong không gian sao cho không có cạnh nằm ngang. Khi đó, chỉ có duy nhất một đỉnh cao nhất $$U$$ và một đỉnh thấp nhất $$L$$.

Đặt một điện tích dương tại mỗi đỉnh, một điện âm tại chính giữa mỗi cạnh và một điện tích dương ở giữa mỗi mặt.

![Phương pháp điện tích trên khối đa diện](/public/epsilon/so-23/figures/fig02-5.svg)

Ta cần chỉ ra rằng, mọi điện tích đều bị khử, trừ hai điện tích tại $$U$$ và $$L$$. Bỏ mọi điện tích ở đỉnh và cạnh vào mặt kế bên, sau đó nhóm hết điện tích trong mỗi mặt lại với nhau. Hướng di chuyển được xác định theo quy luật: mỗi điện tích di chuyển theo phương ngang, ngược chiều kim đồng hồ. Như vậy, mỗi mặt nhận một tổng điện tích từ khoảng không gian dọc theo giới hạn của nó. Không gian mở này luân phiên tách thành cạnh và đỉnh. Vì điện tích đầu tiên và cuối cùng là ở cạnh, sẽ có dư một điện tích âm. Cho nên tổng điện tích trong mỗi mặt đều bằng $$0$$. Và tất cả chỉ còn lại $$+2$$ cho đỉnh $$U$$ và $$L$$.

#### 2.2.2. Điện tích đối ngẫu (Dual Electrical Charge)

*(Xem thêm chứng minh này ở [7].)*

Xoay khối đa diện sao cho không có cạnh nào nằm dọc. Giống như phương pháp trước, đặt một điện tích dương ở mỗi đỉnh và giữa các mặt; điện tích âm ở chính giữa các cạnh.

Ta cần chỉ ra rằng, tất cả mọi điện tích đều bị khử, trừ hai điện tích dương. Di chuyển điện tích trên mỗi cạnh đến điểm tận cùng bên phải của nó; di chuyển điện tích trên mỗi mặt (ngoại trừ mặt ngoài cùng) đến đỉnh gần nhất bên phải của nó. Mọi đỉnh (ngoại trừ đỉnh ngoài cùng bên trái) lần lượt nhận điện tích của các cạnh và mặt; triệt tiêu với điện tích ban đầu của nó. Chỉ còn lại duy nhất $$2$$ điện tích dương ở mặt ngoài cùng và đỉnh ngoài cùng bên trái là chưa triệt tiêu.

---

### 2.3. Phương pháp sử dụng góc hình cầu (Spherical angles)

*(Xem thêm chứng minh này ở [4], trang 89.)*

Phương pháp này sử dụng tổng các góc trong tam giác cầu trên mặt cầu. Chìa khóa để chứng minh của Legendre là một công thức từ hình học hình cầu cho diện tích tam giác trên bề mặt của quả cầu theo góc bên trong. Trên hình cầu, hình tam giác và các hình đa giác không được tạo thành từ các đoạn thẳng mà từ vòng cung của đường tròn lớn. Một *đường tròn lớn* là bất kì đường tròn nào trên quả cầu có bán kính tương đương với bán kính quả cầu.

Chúng ta xác định một tam giác trên hình cầu được tạo thành bởi ba đường tròn lớn, được gọi là *tam giác trắc địa* (geodesic triangle). Nhiều định lí đối với tam giác phẳng cũng đúng đối với tam giác trắc địa, chẳng hạn: tổng hai cạnh của tam giác luôn lớn hơn cạnh còn lại. Nhưng có một tính chất không đúng. Đó là, trong hình học phẳng tổng các góc trong tam giác bằng $$180^\circ$$ nhưng trên mặt cầu, tổng các góc trong tam giác trắc địa luôn lớn hơn $$180^\circ$$.

Vào thế kỉ 17, Thomas Harriot (1560–1621) và Albert Girard (1595–1632) đã chứng minh định lí sau.

**Định lý 2 (Định lí Harriot–Girard đối với tam giác).** *Tam giác trắc địa trên mặt cầu đơn vị với ba góc trong $$a, b, c$$ có diện tích*

$$S = a + b + c - \pi.$$

Bởi vì tổng các góc trong tam giác phẳng là $$\pi$$ nên có thể viết lại công thức trên như sau: $$S = (a + b + c) -$$ tổng các góc trong tam giác phẳng.

**Chứng minh.** Giả sử hình cầu đơn vị có bán kính $$R = 1$$. Khi đó diện tích của nó là $$S_{\text{mc}} = 4\pi$$. Ta sử dụng một vật được gọi là *lune* (lưỡi liềm). Lune là miền được giới hạn bởi hai đường tròn lớn. Hai đường tròn lớn luôn cắt nhau tại hai điểm đối xứng trên mặt cầu.

Nếu lưỡi liềm có một góc $$a$$ thì góc đối diện cũng bằng $$a$$. Ta có:

$$\frac{S_{\text{lune}}}{S_{\text{mc}}} = \frac{a}{2\pi}.$$

Khi đó diện tích lưỡi liềm là

$$S_{\text{lune}} = \frac{a}{2\pi} S_{\text{mc}} = \frac{a}{2\pi} \cdot 4\pi = 2a.$$

![Lưỡi liềm (lune) trên mặt cầu đơn vị](/public/epsilon/so-23/figures/fig02-6.svg)

Xét một tam giác trắc địa $$ABC$$ trên mặt cầu đơn vị, có các góc $$a, b, c$$. Tam giác nằm ở một nửa bán cầu. Mở rộng các cạnh của tam giác $$ABC$$ cắt biên của bán cầu. Gọi $$D, E, F, G, H, I$$ là các giao điểm (Hình 4).

![Hình 4. Tam giác trên bán cầu.](/public/epsilon/so-23/figures/fig02-7.svg)

*Hình 4. Tam giác trên bán cầu.*

Theo tính chất đối xứng,

$$S_{ADE} + S_{AGH} = S_{\text{lune}} = 2a.$$

Tương tự,

$$S_{BFG} + S_{BDI} = 2b; \qquad S_{CHI} + S_{CEF} = 2c.$$

Suy ra

$$(S_{ADE} + S_{AGH}) + (S_{BFG} + S_{BDI}) + (S_{CHI} + S_{CEF}) = 2a + 2b + 2c.$$

Do đó:

$$\frac{1}{2} S_{\text{mc}} + 2S_{ABC} = 2a + 2b + 2c \implies 2\pi + 2S_{ABC} = 2a + 2b + 2c \implies S_{ABC} = a + b + c - \pi.$$

**Định lý 3 (Định lí Harriot–Girard đối với đa giác).** *Diện tích của đa giác trắc địa (geodesic polygon) $$n$$-cạnh trên mặt cầu đơn vị có các góc trong $$a_1, a_2, \dots, a_n$$ là*

$$S = a_1 + a_2 + \dots + a_n - n\pi + 2\pi.$$

**Chứng minh.** Tổng các góc trong của đa giác phẳng $$n$$-cạnh là $$(n - 2)\pi$$. Do đó, tương tự đối với tam giác, diện tích của đa giác trắc địa là hiệu của tổng các góc trong của nó với tổng các góc trong của đa giác phẳng có cùng số cạnh.

Ta chia đa giác trắc địa thành các tam giác trắc địa bằng cách thêm các đường chéo, ta được $$(n - 2)$$ tam giác. Tổng diện tích các tam giác bằng diện tích đa giác và tổng các góc của các tam giác bằng tổng các góc của đa giác (Hình 5).

Áp dụng định lí Harriot–Girard đối với $$(n - 2)$$ tam giác và tổng hợp ta được

$$S = a_1 + a_2 + \dots + a_n - (n - 2)\pi = a_1 + a_2 + \dots + a_n - n\pi + 2\pi.$$

![Hình 5 và Hình 6. Đa giác cầu và cách phân chia thành tam giác.](/public/epsilon/so-23/figures/fig02-8.svg)

*Hình 5. Một đa giác trên mặt cầu được phân chia thành các tam giác. Hình 6. Đa giác cầu.*

Hình dung đa giác như Hình 6. Đặt thước đo góc tại mỗi góc, thêm $$-\pi$$ trên mỗi cạnh và thêm $$2\pi$$ giữa mỗi mặt. Diện tích đa giác bằng tổng các số trên hình. Biểu diễn hình ảnh này rất hữu ích trong việc hiểu chứng minh của Legendre về công thức Euler.

Với một đa diện lồi có $$V$$ đỉnh, $$E$$ cạnh và $$F$$ mặt. Gọi $$x$$ là điểm bất kì bên trong. Như Hình 7, xây dựng một hình cầu tâm $$x$$ bao quanh đa diện. Ta có thể chọn hình cầu có bán kính bằng $$1$$.

Sử dụng các tia phát ra từ $$x$$, ta chiếu đa diện trên mặt cầu. Tưởng tượng rằng đa diện là một mô hình khung dây và $$x$$ là một bóng đèn. Hình chiếu là bóng của khung dây trên bề mặt của mặt cầu. Khi đó các mặt của đa diện trở thành các đa giác trắc địa.

Ta tính diện tích mặt cầu bằng hai cách. Trước hết, ta sử dụng công thức tính diện tích nổi tiếng để tìm ra diện tích mặt cầu đơn vị là: $$S = 4\pi$$. Sau đó tính tổng diện tích các mặt đa giác trên mặt cầu.

Theo định lí Harriot–Girard, diện tích của mỗi mặt $$n$$-biên bằng tổng các góc trong trừ đi $$n\pi - 2\pi$$. Gán tất cả các góc, cạnh và mặt trên mặt cầu, đặt các thước đo ở mỗi góc, thêm $$-\pi$$ trên cả hai biên của mỗi cạnh và thêm $$2\pi$$ ở giữa mỗi mặt, tạo ra một mặt cầu như Hình 8.

![Hình 7 và Hình 8. Phép chiếu đa diện lên mặt cầu và đa diện cầu.](/public/epsilon/so-23/figures/fig02-9.svg)

*Hình 7. Phép chiếu một hình đa diện lên một mặt cầu. Hình 8. Đa diện cầu.*

Mặc dù tổng các góc tại mỗi đỉnh của đa diện nhỏ hơn $$2\pi$$ nhưng khi chiếu trên mặt cầu thì tổng các góc bằng $$2\pi$$. Vì có $$V$$ đỉnh nên ta có tổng các góc bằng $$2\pi V$$. Mỗi cạnh thêm $$-2\pi$$ mà có $$E$$ cạnh nên tổng ta có $$-2\pi E$$. Mỗi mặt thêm $$2\pi$$ mà có $$F$$ mặt nên tổng ta có $$2\pi F$$. Vậy ta có:

$$4\pi = 2\pi V - 2\pi E + 2\pi F \implies 2 = V - E + F.$$

---

### 2.4. Chứng minh của Euler

*(Xem thêm chứng minh này ở [4], trang 68.)*

Euler đã đề xuất chứng minh công thức $$\mathcal{X} = 2$$ bằng cách loại bỏ các đỉnh của khối đa diện lồi, mỗi lần loại bỏ một đỉnh cho đến khi chỉ còn lại một hình chóp tam giác gồm bốn đỉnh.

Ta bắt đầu với một khối đa diện lồi có $$V$$ đỉnh, $$E$$ cạnh và $$F$$ mặt. Đầu tiên ta loại bỏ một đỉnh từ khối đa diện sao cho khối đa diện còn lại có ít hơn một đỉnh. Cần xác định số mặt và số cạnh. Gọi $$O$$ là đỉnh sẽ được loại bỏ và giả sử có $$n$$ mặt (do đó có $$n$$ cạnh) có chung đỉnh $$O$$. Ta thấy đỉnh $$O$$ có thể được loại bỏ bằng cách cắt đi $$n - 2$$ khối chóp có đỉnh $$O$$. Ví dụ, khối đa diện ở Hình 9 có đỉnh $$O$$ là giao của $$5$$ mặt. Do đó nó được loại bỏ bằng cách cắt đi $$3$$ khối chóp.

![Hình 9. Loại bỏ đỉnh O bằng cách cắt đi các khối chóp.](/public/epsilon/so-23/figures/fig02-10.svg)

*Hình 9. Loại bỏ đỉnh $$O$$ bằng cách cắt đi các khối chóp.*

Ta phải xét ba trường hợp đặc biệt:

* **Trường hợp 1.** Giả sử $$n$$ mặt có chung đỉnh $$O$$ đều là hình tam giác. Bằng cách cắt bỏ $$O$$, ta đồng thời loại bỏ $$n$$ mặt này, hệ quả là tạo ra $$n - 2$$ mặt tam giác mới. Giả sử các mặt này không đồng phẳng, ta có số mặt của khối đa diện mới là (với $$F$$ là số mặt ban đầu)

$$F - n + (n - 2) = F - 2.$$

Trong quá trình ta cũng loại bỏ $$n$$ cạnh giao nhau tại $$O$$, nhưng ta thêm $$n - 3$$ cạnh nằm giữa $$n - 2$$ mặt tam giác mới. Do đó số cạnh của khối đa diện mới là (với $$E$$ là số cạnh ban đầu)

$$E - n + (n - 3) = E - 3.$$

Ví dụ trong Hình 9, ban đầu khối đa diện có $$11$$ mặt và $$20$$ cạnh. Sau khi loại bỏ đỉnh $$O$$ ta được khối đa diện mới có $$9$$ mặt và $$17$$ cạnh.

![Hình 10. Trường hợp mặt có chung đỉnh O không phải là hình tam giác.](/public/epsilon/so-23/figures/fig02-11.svg)

*Hình 10. Trường hợp mặt có chung đỉnh $$O$$ không phải là hình tam giác.*

* **Trường hợp 2.** Giả sử một trong số các mặt giao nhau tại $$O$$ không phải là hình tam giác (ví dụ mặt tô đen trong Hình 10). Khi khối chóp tam giác chia mặt đó bị loại bỏ thì mặt đó không hoàn toàn bị biến mất. Hơn nữa một cạnh mới sẽ được thêm vào khi mặt đó bị cắt làm hai. Do đó số cạnh và số mặt của khối đa diện mới đều lớn hơn $$1$$ so với Trường hợp 1. Ví dụ trong Hình 10, khối đa diện ban đầu có $$12$$ mặt và $$23$$ cạnh. Sau khi loại bỏ đỉnh $$O$$ ta được khối đa diện mới có $$12 - 2 + 1 = 11$$ mặt và $$23 - 3 + 1 = 21$$ cạnh.

Tổng quát lại, nếu khối đa diện ban đầu có $$s$$ mặt không là hình tam giác có chung đỉnh $$O$$ thì sau khi loại bỏ đỉnh $$O$$, số mặt mới là

$$F - 2 + s$$

và số cạnh mới là

$$E - 3 + s.$$

* **Trường hợp 3.** Giả sử hai mặt tam giác mới nằm cạnh nhau và đồng phẳng (ví dụ mặt được tô đen trong Hình 11). Chúng sẽ không tạo ra hai mặt phân biệt trong khối đa diện mới, mà tạo ra một mặt hình tứ giác. Vì vậy sẽ có ít hơn $$1$$ mặt. Và do không có cạnh giao giữa hai mặt nên cũng sẽ có ít hơn $$1$$ cạnh. Ví dụ trong Hình 11, khối đa diện có $$11$$ mặt và $$20$$ cạnh. Sau khi loại bỏ đỉnh $$O$$, khối đa diện còn lại $$11 - 2 - 1 = 8$$ mặt và $$20 - 3 - 1 = 16$$ cạnh.

![Hình 11. Trường hợp hai mặt tam giác mới đồng phẳng tạo thành tứ giác.](/public/epsilon/so-23/figures/fig02-12.svg)

*Hình 11. Trường hợp hai mặt tam giác mới đồng phẳng.*

Vậy nếu xảy ra $$t$$ lần như vậy thì khối đa diện còn lại có số mặt là

$$F - 2 + s - t$$

và số cạnh là

$$E - 3 + s - t.$$

Các công thức này đại diện cho số mặt và số cạnh của khối đa diện sau khi một đỉnh được loại bỏ. Nếu ta lấy số cạnh mới trừ đi số mặt mới ta được

$$(E - 3 + s - t) - (F - 2 + s - t) = (E - F) - 1.$$

Có thể nói, hiệu của cạnh và mặt giảm đi $$1$$ đơn vị sau khi loại bỏ $$1$$ đỉnh. Do đó nếu loại bỏ $$n$$ đỉnh thì hiệu của cạnh và mặt là $$E - F - n$$.

Ta có thể kết luận được chứng minh của Euler. Ban đầu ta có một khối đa diện lồi với $$V$$ đỉnh, $$E$$ cạnh và $$F$$ mặt. Giả sử ta lần lượt loại bỏ từng đỉnh một, thì sau $$n$$ lần sẽ còn lại $$4$$ đỉnh. Khi đó $$V - n = 4$$ hay $$n = V - 4$$. Khối đa diện còn lại có $$4$$ đỉnh được gọi là khối chóp tam giác, có hiệu của cạnh và mặt là $$6 - 4 = 2$$ mà theo lập luận ở trên là $$E - F - n$$. Do đó ta có công thức

$$E - F - n = 2 \qquad (2.4.1)$$

và

$$n = V - 4. \qquad (2.4.2)$$

Thay (2.4.2) vào (2.4.1) và chuyển vế ta được

$$V - E + F = 2.$$

---

### 2.5. Phương pháp loại bỏ tam giác

*(Xem thêm chứng minh này ở [4], trang 114.)*

Cauchy đã đưa ra ý tưởng thêm vào hoặc loại bỏ một số đỉnh của hình đa diện sao cho giá trị biểu thức $$V - E + F$$ không đổi. Cuối cùng ta được một tam giác đơn có $$V - E + F = 2$$.

Cho một hình đa diện lồi có $$V$$ đỉnh, $$E$$ cạnh và $$F$$ mặt. Đầu tiên ta sẽ biến đổi hình đa diện thành một đồ thị phẳng (Hình 12). Ta loại bỏ một mặt của hình đa diện, rồi di chuyển vào mặt này tất cả các đỉnh khác mà không làm thay đổi số lượng của chúng, ta sẽ có một hình phẳng của đa giác chứa trong một đường viền.

![Hình 12. Chiếu hình đa diện lên mặt đáy.](/public/epsilon/so-23/figures/fig02-13.svg)

*Hình 12. Chiếu hình đa diện lên mặt đáy.*

Xét đồ thị phẳng lồi tạo ra từ các cạnh của đa diện. Chia đồ thị thành các hình tam giác bằng cách thêm đường chéo vào tất cả các miền không phải là hình tam giác (đồ thị thứ nhất Hình 13). Mỗi lần một đường chéo được thêm vào thì số cạnh và số miền đều tăng thêm $$1$$ đơn vị. Số đỉnh vẫn giữ nguyên. Như vậy, biểu thức $$V - E + F$$ không đổi so với đồ thị ban đầu.

![Hình 13. Thứ tự tam giác loại bỏ từ đồ thị tam giác.](/public/epsilon/so-23/figures/fig02-14.svg)

*Hình 13. Thứ tự tam giác loại bỏ từ đồ thị tam giác.*

Sau khi đồ thị đã được tam giác hóa, ta phân rã nó bằng cách loại bỏ các hình tam giác từ bên ngoài, cho đến khi chỉ còn lại một tam giác duy nhất. Một hình tam giác ở bên ngoài đồ thị có thể có một hoặc hai cạnh bên ngoài. Trong trường hợp một, tam giác được loại bỏ bằng cách bỏ đi một cạnh và một miền (đồ thị thứ hai Hình 13). Trong trường hợp hai, tam giác được loại bỏ bằng cách bỏ đi hai cạnh, một đỉnh và một miền (đồ thị thứ ba Hình 13). Trong cả hai trường hợp thì biểu thức $$V - E + F$$ không đổi.

Đến cuối cùng, ta được một đồ thị tạo bởi một tam giác đơn, có $$3$$ đỉnh, $$3$$ cạnh và $$2$$ miền. Khi đó $$V - E + F = 3 - 3 + 2 = 2$$.

Vậy $$V - E + F = 2$$ luôn đúng đối với đồ thị ban đầu.

---

## 3. Một số ứng dụng và bài toán liên quan

Công thức đặc trưng Euler được sử dụng làm chìa khóa để chứng minh một số định lí và bài toán liên quan. Ta xét một số ví dụ sau.

### 3.1. Khối đa diện Platon

Trong toán học, các khối đa diện Platon là các đa diện lồi đều. Chỉ có đúng 5 đa diện Platon đó là tứ diện đều (tetrahedron), hình lập phương (hexahedron), bát diện đều (octahedron), thập nhị diện đều (dodecahedron) và nhị thập diện đều (icosahedron).

Các đa diện đều Platon được biết đến từ rất sớm trong thời kì cổ đại. Những đa diện đều Platon đầu tiên được tạo ra từ cách đây hơn 4000 năm và chúng được chạm khắc trên những khối đá. Xuất hiện từ rất sớm nhưng cho tới thời điểm cách đây hơn 2500 năm thì các quy luật toán học xung quanh vấn đề các khối đa diện đều Platon mới lần đầu tiên được đề cập tới và được nghiên cứu sâu rộng. Và cho tới khi nhà triết học, nhà thiên văn học và cũng là nhà hình học nổi tiếng Hy Lạp – Platon (khoảng 427–347 TCN) chỉ ra rằng chỉ có 5 khối đa diện đều thì chúng được biết gọi là các khối Platon (Hình 1).

Dưới đây trình bày chứng minh tồn tại duy nhất 5 đa diện đều Platon nhờ đặc trưng Euler.

**Định nghĩa 1.** Khối đa diện $$(H)$$ được gọi là khối đa diện lồi nếu đoạn thẳng nối hai điểm bất kì của $$(H)$$ luôn thuộc $$(H)$$.

Khối đa diện lồi đều là khối đa diện lồi có tính chất sau:

a) Mỗi mặt của nó là một đa giác đều $$p$$ cạnh.

b) Mỗi đỉnh của nó là đỉnh chung của đúng $$q$$ mặt.

Khối đa diện đều như vậy được gọi là khối đa diện đều loại $$(p, q)$$.

**Chứng minh (Chỉ tồn tại duy nhất 5 đa diện đều Platon).** Ta có đặc trưng Euler:

$$V - E + F = 2. \qquad (3.1.1)$$

Đầu tiên ta có mối liên hệ: $$pF = 2E = qV$$. Thật vậy, ta có $$p$$ là số cạnh của mỗi mặt đa diện, $$F$$ số mặt của khối đa diện, suy ra $$pF$$ là tổng số cạnh của tất cả các mặt của khối đa diện. Mà một cạnh của đa diện kề với hai mặt của khối đa diện. Suy ra $$pF = 2E$$.

Mặt khác ta lại có $$q$$ là số mặt gặp nhau ở một đỉnh, $$V$$ là tổng số đỉnh của khối đa diện. Suy ra $$qV$$ là tổng số đỉnh của tất cả các mặt của khối đa diện. Mặt khác, $$q$$ là số cạnh gặp nhau ở một đỉnh. Mà mỗi cạnh liên kết với hai đỉnh của đa diện. Suy ra $$qV = 2E$$. Vậy:

$$pF = 2E = qV. \qquad (3.1.2)$$

Thế (3.1.2) vào (3.1.1) ta được:

$$\frac{2E}{q} - E + \frac{2E}{p} = 2 \implies \frac{1}{q} + \frac{1}{p} - \frac{1}{2} = \frac{1}{E} \implies \frac{1}{q} + \frac{1}{p} = \frac{1}{2} + \frac{1}{E}. \qquad (3.1.3)$$

Bởi vì mỗi mặt đa giác có ít nhất ba cạnh, khối đa diện có ít nhất ba mặt gặp nhau ở một đỉnh nên ta có $$p \ge 3$$, $$q \ge 3$$. Mặt khác nếu $$p, q$$ cùng lớn hơn $$3$$ thì sẽ dẫn đến $$p \ge 4$$, $$q \ge 4$$. Do đó

$$\frac{1}{p} + \frac{1}{q} \le \frac{1}{4} + \frac{1}{4} = \frac{1}{2} \implies \frac{1}{2} + \frac{1}{E} \le \frac{1}{2} \implies \frac{1}{E} \le 0. \qquad (3.1.4)$$

Từ (3.1.4) suy ra điều vô lý. Do đó $$p, q$$ không thể đồng thời lớn hơn $$3$$ được. Suy ra $$p = 3$$ và $$q \ge 3$$ hoặc $$p \ge 3$$ và $$q = 3$$.

Không mất tính tổng quát, giả sử $$p = 3$$. Thế vào (3.1.3) ta được:

$$\frac{1}{q} + \frac{1}{3} = \frac{1}{2} + \frac{1}{E} \implies \frac{1}{q} = \frac{1}{6} + \frac{1}{E} > \frac{1}{6} \implies 3 \le q < 6.$$

Do $$q$$ là số nguyên nên $$q$$ chỉ có thể là $$3, 4, 5$$. Từ đó suy ra $$E = 6, 12, 30$$. Một cách tương tự cho trường hợp $$q = 3$$, ta cũng có $$p = 3, 4, 5$$.

Vậy ta nhận được năm cặp số $$(3, 3), (3, 4), (3, 5), (4, 3), (5, 3)$$. Từ năm cặp số giá trị của $$(p, q)$$ này cho ta năm đa diện đều cần chứng minh.

---

### 3.2. Trái bóng đá và bài toán phủ mặt cầu

Trái bóng thường được phủ bởi các miếng da đen trắng, không biết có bao nhiêu người đã tò mò mà cầm lên đếm xem có bao nhiêu miếng da đen, bao nhiêu miếng da trắng. Cụ thể, mỗi mảnh ngũ giác đen gắn với $$5$$ mảnh lục giác trắng khác. Mỗi mảnh lục giác gắn với $$3$$ mảnh lục giác và $$3$$ mảnh ngũ giác khác. Và thực tế, ta có thể chứng minh rằng chỉ có đúng một cách phủ kín bề mặt quả bóng theo kiểu như vậy, đó là phủ bởi $$12$$ miếng da đen hình ngũ giác đều và $$20$$ miếng da trắng hình lục giác đều.

Để đơn giản, ta có thể coi quả bóng là một khối đa diện. Một đa diện lồi rất giống với trái bóng và nó sẽ biến thành trái bóng khi ta thực hiện một phép chiếu đa diện lồi trên lên một mặt cầu có tâm là tâm của đa diện đang xét. Một cách tưởng tượng, ta làm cong các mặt của đa diện từ các đa giác phẳng thành các đa giác cầu.

Đa diện lồi được giới hạn bởi các mặt là các đa giác phẳng, các đa giác này được giới hạn bởi các đoạn thẳng, còn các đoạn thẳng được giới hạn bởi $$2$$ đầu mút, chúng là các đỉnh của đa diện lồi.

Gọi $$n$$ là số mặt ngũ giác. Vì mỗi hình ngũ giác kề với $$5$$ hình lục giác khác nên có $$5n$$ lượt kề mặt lục giác. Con số này thực tế phải chia cho $$3$$, vì mỗi mặt lục giác lại cùng lúc kề với $$3$$ mặt ngũ giác. Khi đó số hình lục giác là $$\frac{5n}{3}$$.

Mỗi đỉnh được tính ba lần (ứng với ba mặt), mỗi cạnh được tính hai lần (ứng với hai mặt) nên ta có:

* Số đỉnh: $$V = \frac{5n + 6 \cdot \frac{5n}{3}}{3} = 5n$$;
* Số cạnh: $$E = \frac{5n + 6 \cdot \frac{5n}{3}}{2} = \frac{15n}{2}$$;
* Số mặt: $$F = n + \frac{5n}{3} = \frac{8n}{3}$$.

Thay vào $$V - E + F = 2$$ ta được:

$$\frac{n}{6} = 2 \implies n = 12.$$

Như vậy cần phủ kín bề mặt quả bóng bằng đúng $$12$$ mảnh ngũ giác và $$20$$ mảnh lục giác.

---

## 4. Đặc trưng Euler và một số bài toán trong lý thuyết đồ thị

Đặc trưng Euler có thể dùng để lập một số bất đẳng thức đối với các đồ thị phẳng và phát triển các định lí về lý thuyết đồ thị.

### 4.1. Bất đẳng thức đối với đồ thị phẳng

*(Xem thêm ở [2], trang 586.)*

**Hệ quả 1.** Nếu $$G$$ là một đơn đồ thị phẳng liên thông có $$E$$ cạnh, $$V$$ đỉnh, với $$V \ge 3$$. Khi đó

$$E \le 3V - 6.$$

**Định nghĩa 2.** *Bậc của miền.* Đó là số cạnh trên biên của miền đó. Khi một cạnh xuất hiện hai lần trên biên (tức là nó được vẽ hai lần khi vẽ biên) nó sẽ góp $$2$$ đơn vị vào bậc của miền.

**Bổ đề 1.** Tổng số bậc của các miền bằng đúng hai lần số cạnh của đồ thị.

**Chứng minh Bổ đề 1.** Trong đồ thị, mỗi cạnh là cạnh chung của hai miền (hoặc xuất hiện hai lần trên biên của một miền). Do đó, tổng số bậc của miền bằng hai lần số cạnh của đồ thị.

**Chứng minh Hệ quả 1.** Một đơn đồ thị phẳng liên thông khi vẽ trên một mặt phẳng sẽ chia mặt phẳng thành $$r$$ miền. Bậc của mỗi miền ít nhất bằng $$3$$ (vì ta chỉ xét đồ thị đơn nên không có cạnh bội để tạo ra miền bậc $$2$$ và không có khuyên để tạo ra miền bậc $$1$$). Đặc biệt, bậc của miền vô hạn ít nhất bằng $$3$$ vì có ít nhất ba đỉnh trong đồ thị.

Theo Bổ đề 1 ta có $$2E = \sum_{R} \deg(R)$$. Vì mỗi miền có bậc lớn hơn hoặc bằng $$3$$ nên $$\sum_{R} \deg(R) \ge 3r$$. Suy ra $$\frac{2E}{3} \ge r$$.

Theo đặc trưng Euler ta có $$r = E - V + 2$$. Do đó

$$E - V + 2 \le \frac{2E}{3} \implies E \le 3V - 6.$$

> **Ví dụ.** Chứng minh rằng đồ thị đầy đủ gồm $$5$$ đỉnh $$K_5$$ không là đồ thị phẳng.
>
> **Lời giải.** Đồ thị $$K_5$$ có năm đỉnh và mười cạnh. Vì bất đẳng thức $$E \le 3V - 6$$ không thỏa mãn đối với đồ thị này, do $$E = 10$$, $$3V - 6 = 9$$. Vậy đồ thị $$K_5$$ là không phẳng.

**Hệ quả 2.** Nếu một đơn đồ thị phẳng liên thông có $$E$$ cạnh, $$V$$ đỉnh, với $$V \ge 3$$ và không có chu trình độ dài $$3$$ thì

$$E \le 2V - 4.$$

**Chứng minh Hệ quả 2.** Một đơn đồ thị phẳng liên thông khi vẽ trên một mặt phẳng sẽ chia mặt phẳng thành $$r$$ miền. Theo Bổ đề 1 ta có $$2E = \sum_{R} \deg(R)$$.

Vì đồ thị không có khuyên hoặc cạnh bội và không có chu trình đơn độ dài $$3$$ (và bậc của miền vô hạn ít nhất là $$4$$), nên mỗi miền có bậc ít nhất là $$4$$. Do đó $$\sum_{R} \deg(R) \ge 4r$$. Suy ra $$\frac{E}{2} \ge r$$.

Theo công thức Euler ta có $$r = E - V + 2$$. Do đó

$$E - V + 2 \le \frac{E}{2} \implies E \le 2V - 4.$$

> **Ví dụ.** Chứng minh đồ thị $$K_{3,3}$$ là không phẳng.
>
> **Lời giải.** Do đồ thị $$K_{3,3}$$ không có chu trình độ dài $$3$$ (vì nó là đồ thị đầy đủ hai phía) nên ta có thể áp dụng Hệ quả 2. Đồ thị $$K_{3,3}$$ có sáu đỉnh và chín cạnh. Vì $$E = 9$$ và $$2V - 4 = 8$$, không thỏa mãn Hệ quả 2. Vậy đồ thị $$K_{3,3}$$ là không phẳng.

---

### 4.2. Định lý 4

**Định lý 4.** Nếu $$G$$ là một đồ thị đơn phẳng có $$V \ge 3$$ đỉnh thì $$G$$ có nhiều nhất $$3V - 6$$ cạnh.

**Chứng minh.** Giả sử $$G$$ có $$E$$ cạnh và $$F$$ miền. Có thể đếm số miền bởi số cạnh bao quanh miền, trong đó $$f_k$$ là số miền có $$k$$ cạnh. Ta có

$$F = f_1 + f_2 + f_3 + f_4 + \dots$$

Vì $$G$$ là đồ thị đơn nên mỗi miền sẽ có ít nhất $$3$$ cạnh. Do đó

$$F = f_3 + f_4 + f_5 + \dots \qquad (4.2.1)$$

Mà mỗi cạnh là cạnh chung của $$2$$ miền nên

$$2E = 3f_3 + 4f_4 + 5f_5 + \dots \qquad (4.2.2)$$

Từ (4.2.1) và (4.2.2) ta có:

$$2E - 3F = f_4 + 2f_5 + 3f_6 + \dots \ge 0. \qquad (4.2.3)$$

Sử dụng đặc trưng Euler $$V - E + F = 2$$ và (4.2.3) ta được:

$$3V - 6 = 3(2 + E - F) - 6 = 3E - 3F \ge E.$$

Vậy $$G$$ có nhiều nhất $$3V - 6$$ cạnh.

---

### 4.3. Định lí 5

*(Xem thêm ở [6], trang 77.)*

**Định lý 5.** Mọi đơn đồ thị phẳng có ít nhất một đỉnh có bậc nhỏ hơn hoặc bằng $$5$$.

**Chứng minh.** Theo chứng minh Định lí 4 ta có

$$2E - 3F = f_4 + 2f_5 + 3f_6 + \dots \ge 0. \qquad (4.3.1)$$

Giả sử ngược lại, mỗi đỉnh có bậc nhỏ nhất là $$6$$. Có thể đếm số đỉnh bởi số bậc của đỉnh, trong đó $$v_i$$ là số đỉnh có bậc $$i$$:

$$V = v_6 + v_7 + v_8 + v_9 + \dots$$

$$2E = 6v_6 + 7v_7 + 8v_8 + 9v_9 + \dots$$

Do đó:

$$2E - 6V = v_7 + 2v_8 + 3v_9 + \dots \ge 0. \qquad (4.3.2)$$

Từ (4.3.1) và (4.3.2) suy ra

$$2E - 6V + 2(2E - 3F) = 6E - 6V - 6F \ge 0.$$

Vì vậy $$V - E + F \le 0$$ (mâu thuẫn với công thức Euler $$V - E + F = 2$$). Do đó đồ thị phải có ít nhất một đỉnh có bậc nhỏ hơn hoặc bằng $$5$$.

---

## 5. Định lí Pick

*(Xem thêm ở [3].)*

**Định lý 6 (Định lý Pick (1899)).** Diện tích của đa giác đơn $$P$$ (không nhất thiết lồi) trên mặt phẳng với các đỉnh nguyên được cho bởi công thức

$$S_P = I + \frac{1}{2} B - 1,$$

trong đó $$I$$ là số điểm nguyên nằm trong $$P$$ và $$B$$ là số điểm nguyên nằm trên biên của $$P$$.

Trước hết ta cần sử dụng kết quả bổ đề sau.

**Bổ đề 2.** Mọi tam giác cơ bản đều có diện tích bằng $$\frac{1}{2}$$.

**Định nghĩa 3.** *Tam giác cơ bản* là tam giác có các đỉnh là các điểm nguyên, đồng thời trên biên và phần trong của nó không còn điểm nguyên nào khác.

**Chứng minh Bổ đề 2.** Xét một tam giác cơ bản bất kì. Lấy một hình chữ nhật có các cạnh cùng phương với các trục tọa độ sao cho nó chứa tam giác và mỗi cạnh chứa ít nhất một đỉnh của tam giác. Vì hình chữ nhật có $$4$$ cạnh và tam giác có $$3$$ đỉnh nên có ít nhất một đỉnh của tam giác là đỉnh của hình chữ nhật, mà tam giác là cơ bản nên chỉ xảy ra tình huống ở Hình 14 ($$H3$$) (bỏ qua các trường hợp tầm thường), tình huống mà một cạnh của tam giác là đường chéo của hình chữ nhật (trường hợp Hình 14 $$H1$$ có điểm nguyên $$L$$, Hình 14 $$H2$$ có điểm nguyên $$K$$).

![Hình 14. Ba tình huống tam giác cơ bản trong hình chữ nhật bao ngoài.](/public/epsilon/so-23/figures/fig02-15.svg)

*Hình 14.*

Trong Hình 14 ($$H3$$), tam giác cơ bản đang xét là $$OAB$$. Khi đó số điểm nguyên nằm trong tam giác $$OAB$$ là $$n_{OAB} = 0$$.

Không mất tính tổng quát, ta giả sử $$O = (0; 0)$$, $$M = (0; m)$$, $$P = (p; 0)$$, $$A = (p; m)$$, $$B = (b_1; b_2)$$, ở đây $$m, p, b_1, b_2$$ là các số nguyên dương thỏa mãn $$p > b_1$$ và $$m > b_2$$.

Số điểm nguyên nằm trong hình chữ nhật $$OMAP$$ là $$n_{OMAP} = (m - 1)(p - 1)$$. Mà không có điểm nguyên nào trong số các điểm này nằm trên $$OA$$. Suy ra số điểm nguyên nằm trong tam giác $$OAP$$ là

$$n_{OAP} = \frac{(m - 1)(p - 1)}{2}.$$

Tính toán tương tự, ta có:

* Số điểm nguyên nằm trong tam giác $$OBR$$ là $$n_{OBR} = \frac{(b_1 - 1)(b_2 - 1)}{2}$$.
* Số điểm nguyên nằm trong tam giác $$BAS$$ là $$n_{BAS} = \frac{(p - b_1 - 1)(m - b_2 - 1)}{2}$$.
* Số điểm nguyên nằm trong hình chữ nhật $$BSPR$$ là $$n_{BSPR} = (b_2 - 1)(p - b_1 - 1)$$.
* Số điểm nguyên nằm trên đoạn thẳng $$BS$$ (khác $$B$$ và $$S$$) là $$n_{BS} = p - b_1 - 1$$.
* Số điểm nguyên nằm trên đoạn thẳng $$BR$$ (khác $$B$$ và $$R$$) là $$n_{BR} = b_2 - 1$$.

Mặt khác,

$$n_{OAP} = 1 + n_{OAB} + n_{OBR} + n_{BAS} + n_{BSPR} + n_{BS} + n_{BR}.$$

Suy ra

$$\frac{(m - 1)(p - 1)}{2} = 1 + \frac{(b_1 - 1)(b_2 - 1)}{2} + \frac{(p - b_1 - 1)(m - b_2 - 1)}{2} + (b_2 - 1)(p - b_1 - 1) + (p - b_1 - 1) + (b_2 - 1).$$

Do đó $$mb_1 - b_2 p = 1$$, bằng cách cộng trừ diện tích ta có $$S_{OAB} = \frac{1}{2}$$.

**Chứng minh Định lí Pick.** Đầu tiên, ta chia đa giác $$P$$ thành các tam giác cơ bản. Xét đồ thị $$G$$ có đỉnh là các điểm nguyên nằm bên trong hay trên biên của $$P$$, các cạnh là cạnh của các tam giác cơ bản trong phép chia đang xét. Dễ thấy $$G$$ là đồ thị phẳng, hữu hạn và liên thông và gồm $$f - 1$$ miền tam giác cơ bản. Gọi $$f$$ là số mặt, $$e_i$$ là số cạnh trong (cạnh chung của hai tam giác cơ bản), $$e_b$$ là số cạnh biên (cạnh nằm trên cạnh của $$P$$) của $$G$$.

Vì diện tích của tam giác cơ bản bằng $$\frac{1}{2}$$ nên

$$S_P = \frac{1}{2}(f - 1). \qquad (5.0.1)$$

Do mỗi cạnh trong là cạnh chung của đúng hai tam giác cơ bản và mỗi cạnh biên là cạnh của đúng một tam giác cơ bản nên

$$3(f - 1) = 2e_i + e_b. \qquad (5.0.2)$$

Số đỉnh của $$G$$ bằng $$I + B$$, số cạnh bằng $$e_i + e_b$$ và số mặt bằng $$f$$ nên theo công thức Euler ta có

$$I + B - (e_i + e_b) + f = 2. \qquad (5.0.3)$$

Ngoài ra, số cạnh ngoài và điểm ngoài là như nhau: $$B = e_b$$. Nên từ (5.0.1), (5.0.2) và (5.0.3) ta có:

$$S_P = I + \frac{1}{2} B - 1.$$

Vậy Định lí Pick được chứng minh.

---

## 6. Định lí Sylvester–Gallai

*(Xem thêm ở [6], trang 78.)*

**Định lý 7 (Định lí Sylvester–Gallai).** Trong mọi tập $$n > 2$$ điểm trên mặt phẳng, mà tất cả các điểm không nằm trên một đường thẳng, luôn tồn tại một đường thẳng chứa đúng hai điểm.

**Chứng minh.** Nếu ta nhúng mặt phẳng $$\mathbb{R}^2$$ vào $$\mathbb{R}^3$$ gần mặt cầu $$S^2$$. Khi đó với mỗi điểm trên mặt phẳng $$\mathbb{R}^2$$ sẽ có một đường thẳng đi qua điểm đó và tâm hình cầu nên có sự tương ứng $$1 - 1$$ giữa một điểm trên mặt phẳng với cặp điểm đối xuyên tâm trên mặt cầu. Một đường thẳng trên mặt phẳng tương ứng với một đường tròn lớn trên mặt cầu.

Do đó ta có thể phát biểu lại Định lí như sau: Cho tập hợp $$n > 2$$ các cặp điểm đối xuyên tâm trên mặt cầu $$S^2$$ sao cho chúng không cùng nằm trên một đường tròn lớn. Khi đó có một đường tròn lớn chứa đúng một cặp điểm đối xuyên tâm.

Giờ ta hoán đổi, thay thế mỗi cặp điểm đối xuyên tâm bởi một đường tròn lớn tương ứng trên mặt cầu. Nghĩa là, thay vì cặp điểm $$\pm v \in S^2$$ ta xét đường tròn trực giao cho bởi $$C_v := \{x \in S^2 : \langle x, v \rangle = 0\}$$ (nếu ta coi $$v$$ là cực Bắc của hình cầu thì $$C_v$$ là đường xích đạo).

Vì vậy Định lí Sylvester–Gallai yêu cầu ta chứng minh: Cho tập hợp $$n > 2$$ các đường tròn lớn trên mặt cầu $$S^2$$ sao cho chúng không cùng đi qua một điểm. Khi đó luôn có một điểm là giao của đúng hai đường tròn lớn.

Sự sắp xếp các đường tròn lớn tạo ra một đơn đồ thị phẳng trên $$S^2$$ có đỉnh là giao của các đường tròn lớn và chia chúng thành các cạnh. Tất cả các đỉnh đều có bậc chẵn và nhỏ nhất là bằng $$4$$ (theo cách dựng). Do Định lí 5, đồ thị phẳng luôn tồn tại một đỉnh có bậc nhỏ hơn hoặc bằng $$5$$, suy ra luôn tồn tại một đỉnh có bậc bằng $$4$$.

Do vậy, luôn có một điểm là giao của đúng hai đường tròn lớn.

---

## 7. Định lí về các đường thẳng đơn sắc

*(Xem thêm ở [8].)*

**Định lý 8.** Cho một tập các điểm "trắng" và "đen" trên mặt phẳng, mà tất cả các điểm không nằm trên một đường thẳng. Khi ấy luôn tồn tại một đường thẳng "đơn sắc" (*monochromatic line*) chứa tối thiểu hai điểm cùng màu và không chứa điểm khác màu.

**Mệnh đề 1.** Nếu $$S$$ là một sự sắp xếp các đường thẳng trong mặt phẳng xạ ảnh với $$V$$ đỉnh, $$E$$ cạnh và $$F$$ miền thì

$$V - E + F = 1.$$

**Chứng minh Mệnh đề 1.** Trường hợp $$\lvert S\rvert = 2$$ ta có $$V = 1, E = 2, F = 2$$. Do đó $$V - E + F = 1$$.

Giả sử công thức đúng với trường hợp $$\lvert S\rvert = n$$. Gọi $$l$$ là đường thẳng không thuộc $$S$$ và $$S' = S \cup \{l\}$$. Vì vậy $$\lvert S'\rvert = n + 1$$.

Gọi $$V', E', F'$$ lần lượt là các đỉnh, cạnh và miền của $$S'$$. Bằng cách thêm $$l$$ vào $$S$$, đối với mỗi cạnh tạo ra bởi $$l$$ trong $$E'$$, một miền của $$F$$ được chia thành hai. Đối với mỗi đỉnh tạo ra bởi $$l$$ trong $$V'$$, một cạnh của $$E$$ cũng được chia thành hai. Do đó giá trị của biểu thức $$V - E + F$$ không đổi. Vậy $$V' - E' + F' = 1$$.

**Chứng minh Định lý 8.** Ta sử dụng đặc trưng Euler cho đa giác (hay tổng quát hơn là cho đồ thị) trên bán cầu xạ ảnh đối ngẫu. Trong trường hợp này công thức đặc trưng Euler là $$V - E + F = 1$$ (theo Mệnh đề 1) với $$V$$ là số đỉnh, $$E$$ là số cạnh và $$F$$ là số miền.

Giả sử không tồn tại đỉnh đơn sắc. Gọi $$r_i$$ là số các đa giác $$i$$-cạnh, $$c$$ là số các góc tạo bởi hai đường tròn lớn khác màu.

Do không có đa giác $$2$$-cạnh nên

$$F = \sum_{i \ge 3} r_i. \qquad (7.0.1)$$

Do mỗi cạnh là cạnh chung của đúng hai miền nên

$$2E = \sum_{i \ge 3} i r_i. \qquad (7.0.2)$$

Do đa giác $$3$$-cạnh có thể có nhiều nhất $$2$$ góc khác màu nên

$$c \le 2r_3 + \sum_{i \ge 4} i r_i. \qquad (7.0.3)$$

Theo giả thiết mỗi đỉnh đều không phải đỉnh đơn sắc và mọi vòng cung khác màu giao nhau đều tạo ra ít nhất $$4$$ góc. Do đó

$$c \ge 4V. \qquad (7.0.4)$$

Từ (7.0.1), (7.0.2), (7.0.3) và đặc trưng Euler ta có

$$V = 1 - F + E = 1 - \sum_{i \ge 3} r_i + \frac{1}{2}\sum_{i \ge 3} i r_i = 1 + \sum_{i \ge 3} \left(\frac{i}{2} - 1\right) r_i$$

$$\implies 4V = 4 + \sum_{i \ge 3} 4\left(\frac{i}{2} - 1\right) r_i = 4 + \sum_{i \ge 3} (2i - 4) r_i = 4 + 2r_3 + 4r_4 + 6r_5 + 8r_6 + \dots$$

$$> 0 + 2r_3 + 4r_4 + 6r_5 + 8r_6 + \dots \ge c.$$

Do đó $$c < 4V$$, mâu thuẫn với (7.0.4). Suy ra điều cần chứng minh.

---

## Kết luận

Chương trình và nội dung mới của môn toán trong trường phổ thông theo định hướng phát triển năng lực của học sinh. Một số kiến thức mới của toán học như hình học tổ hợp, hình học rời rạc, lí thuyết đồ thị, v.v. sẽ được cập nhật, cho phù hợp với cuộc sống (toán học trong công nghệ thông tin,...). Hy vọng Đẳng thức Euler, một công thức mang tính bản chất, sẽ được các giáo viên và học sinh quan tâm.

---

## Tài liệu

[1] Stewart Ian (2015), *17 phương trình thay đổi thế giới*, NXB Trẻ (Dịch từ: Stewart Ian, *17 equations that changed the world*).

[2] Kenneth H. Rosen (1998), *Toán học rời rạc ứng dụng trong tin học*, NXB Khoa học và Kỹ thuật Hà Nội (Dịch từ: Kenneth H. Rosen, *Discrete Mathematics and Its Applications*, McGraw-Hill, 1994).

[3] Nguyễn Trung Tuân (Tháng 3-2018), *Định lí Pick*, [https://nttuan.org/2017/03/18/topic-872/](https://nttuan.org/2017/03/18/topic-872/).

[4] David S. Richeson (2012), *Euler's Gem: The Polyhedral Formula and the Birth of Topology*, Oxford.

[5] N. L. Biggs, E. K. Lloyd, R. J. Wilson (2009), *Graph Theory 1736–1936*, Oxford.

[6] A. Martin, Z. Guter (2014), *Proofs from the book*, Springer-Verlag, Berlin, New York.

[7] David Eppstein, *"Twenty Proofs of Euler's Formula: $$V - E + F = 2$$"*, [https://www.ics.uci.edu/~eppstein/junkyard/euler/](https://www.ics.uci.edu/~eppstein/junkyard/euler/).

[8] Jonathan Lorand (2012), *The Sylvester–Gallai Theorem, the Monochrome Line Theorem and Generalizations*, Report for a Seminar on the Sylvester–Gallai Theorem.
