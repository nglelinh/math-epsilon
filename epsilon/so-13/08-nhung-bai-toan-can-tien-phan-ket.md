---
layout: epsilon_article
issue_slug: "so-13"
slug: "08-nhung-bai-toan-can-tien-phan-ket"
section: "Toán học giải trí"
title: "Những bài toán cân tiền — Phần kết"
author: "Đặng Nguyễn Đức Tiến"
pages: "81–86"
year: 2017
lang: vi
permalink: /epsilon/so-13/nhung-bai-toan-can-tien-phan-ket/
---

*Đặng Nguyễn Đức Tiến (DCU, Ireland)*

## Giới thiệu

Cân tiền luôn luôn là một trong những dạng toán đố hấp dẫn nhất và trong số cuối cùng này của Epsilon, chúng tôi trân trọng gửi đến bạn đọc phần cuối cùng của chuyên mục "Những bài toán cân tiền" với những bài toán cực kỳ mới lạ. Tất cả các bài toán cũng như lời giải và bình luận trong phần này chủ yếu được chúng tôi tổng hợp và dịch từ các nghiên cứu của Khovanova và cộng sự.

## Mở đầu — Ba bài toán cân tiền

Như chúng ta vẫn quen thuộc với các bài toán cân tiền trước đây, mục tiêu luôn luôn là xác định được tiền giả có khối lượng *luôn* khác các đồng tiền thật dù bề ngoài giống nhau. Trong phần kết này, chúng tôi giới thiệu 3 bài toán khá mới và khác với thông lệ, mà mục tiêu đôi khi chỉ là xác nhận có tiền giả hay không (mà không được phép chỉ ra đâu là đồng giả), hoặc phải tìm ra những đồng tiền có khối lượng đôi khi ... không khác với đồng thật.

**Bài toán 1a (Bài toán bảo mật tiền giả [1]).** Một người sưu tập tiền mua một bộ sưu tập gồm 80 đồng tiền, và ông ta biết rằng trong số này có 2 hoặc 3 đồng giả. Biết rằng các đồng tiền thật nặng bằng nhau và các đồng tiền giả nặng bằng nhau, và hơn nữa, các đồng tiền thật nặng hơn các đồng tiền giả. Một chuyên gia giám định biết rằng chính xác có 3 đồng tiền giả trong số 80 đồng này và biết rõ đó là những đồng nào. Tuy nhiên vì lý do bảo mật thông tin, cửa hàng không cho phép vị chuyên gia chỉ rõ các đồng đó.

Chỉ với một chiếc cân đĩa, làm thế nào để vị chuyên gia có thể chỉ rõ cho người mua là có đúng 3 đồng giả trong số 80 đồng này mà không được chỉ ra đó là những đồng nào?

**Bài toán 1b (Bảo mật thông tin).** Bài toán này có phát biểu giống như bài toán trên, nhưng khác biệt ở chỗ là thông tin của *mọi* đồng tiền phải được bảo mật, nghĩa là không được phép để người mua tiền xác định được đâu là đồng thật đâu là đồng giả nhưng vẫn có thể biết được trong số 80 đồng tiền có đúng 3 đồng giả (với giả thiết là người này biết có hoặc 2, hoặc 3 đồng giả trong số 80 đồng này).

**Bài toán 2 (Bài toán đồng tiền tráo trở [3]).** Có $$N$$ đồng tiền bề ngoài giống hệt nhau. Trong đó có $$N - 1$$ đồng thật có khối lượng đều bằng nhau và 1 đồng "tráo trở", có khối lượng thay đổi, hoặc bằng đúng đồng thật hoặc bằng với đồng giả, nhẹ hơn đồng thật. Biết rằng sau mỗi lần cân, trạng thái của đồng "tráo trở" sẽ thay đổi luân phiên (nghĩa là từ khối lượng của đồng thật nó sẽ chuyển thành khối lượng của đồng giả và ngược lại). Hỏi phải dùng ít nhất mấy lần cân để tìm ra đồng tráo trở này?

**Bài toán 3 (Bài toán đồng tiền xảo quyệt [2]).** Có 6 đồng tiền bề ngoài giống hệt nhau. Trong đó có 4 đồng thật có khối lượng đều bằng nhau, 1 đồng giả có khối lượng nhẹ hơn 4 đồng thật và 1 đồng "xảo quyệt", có thể tự thay đổi khối lượng tuỳ ý ở mỗi lần cân, hoặc bằng đúng đồng thật hoặc bằng đúng đồng giả. Dễ thấy đồng xảo quyệt này không thể tìm ra nếu nó vẫn luôn giữ trọng lượng bằng đồng thật. Câu hỏi đặt ra là trong 3 lần cân, liệu có thể xác định được 2 đồng mà trong số chúng chắc chắn có chứa đồng giả?

Như thường lệ, chúng tôi khuyến khích độc giả hãy dành thời gian thử giải những bài toán này trước khi đi vào các phần lời giải và bình luận tiếp theo.

## 1. Bài toán bảo mật tiền giả

Để giải quyết Bài toán 1a (chỉ cần đảm bảo thông tin không tiết lộ đâu là đồng giả), lời giải của bài toán không quá khó để tìm ra được. Một cách giải gợi ý có thể làm như sau:

- Chuyên gia chia tiền làm 2 phần: phần 1 gồm 40 đồng, trong đó có 1 đồng giả và phần 2 có 40 đồng (có chứa 2 đồng giả) còn lại và đặt lên cân. Khi đó cân chắc chắn sẽ lệch về phía có 2 đồng giả. Khi đó, người sưu tập tiền sẽ chắc chắn biết bên nhẹ hơn có chứa đồng giả và buộc phải nghĩ tới 2 khả năng: phía cân nặng hơn hoặc không chứa đồng giả nào, hoặc nếu có thì chỉ có đúng 1 đồng giả.
- Lần 2 vị chuyên gia chỉ đơn giản chia 40 đồng bên phía cân nặng thành 2 phần, mỗi phần 20 đồng và đặt lên cân. Cân chắc chắn không thăng bằng do có chứa đồng giả. Nhìn vào kết quả này, người mua biết chắc chắn trong tổng số 80 đồng có đúng 3 đồng giả.

Tuy nhiên, cách làm trên không thể áp dụng vào Bài toán 1b vì khi đó ở lần cân thứ 2 chúng ta đã tiết lộ ít nhất 1 phía cân chứa toàn tiền thật, điều này trái với yêu cầu Bài toán 1b là phải bảo mật thông tin của mọi đồng tiền. Và đây là một yêu cầu không đơn giản. Hãy thử giảm nhẹ yêu cầu của Bài toán 1b như sau:

> "Có 80 đồng tiền, trong đó người mua tiền biết có 1 hoặc 2 đồng giả, nhẹ hơn các đồng thật. Vị chuyên gia biết chính xác có 2 đồng giả và biết đó là các đồng nào. Làm thế nào chỉ ra có đúng 2 đồng giả nhưng không tiết lộ bất cứ thông tin của bất cứ đồng nào?"

Với yêu cầu này, ta thấy lời giải khá đơn giản là chia 80 đồng này thành 2 phần, mỗi phần 40 đồng và mỗi phần chứa đúng 1 đồng giả. Khi đó cân sẽ thăng bằng và người mua tiền sẽ biết chắc chắn có 2 đồng giả nhưng không thể xác định được tính thật giả của bất cứ đồng nào trong số 80 đồng này!

Quay lại bài toán ban đầu, chúng ta đi đến lời giải chính thức (của chính tác giả): Chia 80 đồng thành 5 phần như sau: $$A, B$$, mỗi phần chứa 10 đồng; và $$C, D, E$$, mỗi phần chứa 20 đồng. Trong các phần $$A, D$$, và $$E$$, mỗi phần chứa đúng 1 đồng giả. Sau đó tiến hành 3 lần cân như sau:

- **Lần 1:** Cân $$C + D$$ và $$A + B + E$$, cân nhẹ hơn ở phía $$A + B + E$$ (do 2 đồng giả ở $$A$$ và $$E$$).
- **Lần 2:** Cân $$A + B$$ và $$E$$, cân thăng bằng.
- **Lần 3:** Cân $$A + C$$ và $$B + D$$, cân thăng bằng.

Hãy cùng phân tích cách cân này. Ở lần cân đầu tiên, do cân lệch nên chắc chắn $$A + B + E$$ phải chứa tiền giả. Lần cân thứ 2, ta biết số tiền giả ở nhóm này phải bằng 2, do cân thăng bằng, và do vậy $$E$$ phải chứa 1 đồng giả và $$A + B$$ chứa đồng giả còn lại. Do lần cân thứ 3 cân bằng, suy ra $$C + D$$ phải chứa đồng giả cuối cùng. Do vậy xác định được 1 đồng giả ở $$E$$, 1 đồng giả ở $$A + B$$ và 1 đồng giả ở $$C + D$$; hơn nữa, nếu $$A$$ có đồng giả thì $$D$$ có đồng giả, và nếu $$B$$ có đồng giả thì $$C$$ cũng sẽ có đồng giả. Tuy vậy, ta không thể xác định được chính xác đồng nào là đồng giả và đồng nào là đồng thật với từng đồng cụ thể. Và như vậy bài toán đã được giải quyết.

Bài toán được tổng quát hoá lên thành $$(n, f, d)$$ với số đồng là $$n$$, số đồng giả thật sự là $$f$$ và số lượng đồng giả ta phải loại bỏ nghi ngờ là $$d$$ (nghĩa là người mua tiền biết rằng có hoặc $$f$$, hoặc $$d$$ đồng giả trong số $$n$$ đồng và ta cần phải chứng minh có đúng $$f$$ đồng giả). Khi đó, bài toán chính ta cần giải quyết sẽ là $$(80, 3, 2)$$, với 80 đồng có 3 đồng giả và cần loại bỏ trường hợp có 2 đồng giả. Bài toán rút gọn là $$(80, 2, 1)$$.

Trong [1], các tác giả đã tìm cách giải quyết một số trường hợp cho bài toán tổng quát này, và một trong những kết quả quan trọng là nếu $$\lfloor \frac{n}{f} \rfloor \ge 4$$ và $$0 < d < f$$ thì bài toán luôn có lời giải, nghĩa là luôn có chiến thuật chỉ ra có đúng $$f$$ đồng giả trong số $$n$$ đồng mà thông tin của từng đồng luôn được bảo mật. Chi tiết hơn, bạn đọc có thể xem ở [1].

## 2. Bài toán đồng tiền tráo trở

Nhắc lại bài toán kinh điển: Có $$N$$ đồng tiền, trong đó có 1 đồng giả nhẹ hơn các đồng còn lại, cần ít nhất bao nhiêu lần cân để tìm ra đồng giả? Đáp án cho bài toán này là $$\lceil \log_3(N) \rceil$$. Dễ thấy, nếu mỗi lần cân ở bài toán kinh điển này, ta thực hiện 2 lần (thay vì chỉ cần 1 lần), thì ta luôn tìm được đồng tiền tráo trở. Hay nói cách khác, cận trên của số lần cân là $$2\lceil \log_3(N) \rceil$$.

Liệu ta có thể giảm số lượng cần phải cân? Hãy xét chi tiết hơn: gọi số lần cân với $$N$$ đồng là $$a(N)$$ (do tác giả dùng thuật ngữ *alternator* cho đồng tiền "tráo trở"). $$a(N)$$ sẽ phụ thuộc vào trạng thái bắt đầu của đồng tráo trở; ta sẽ gọi $$g(N)$$ là số lần cân ít nhất nếu đồng tráo trở bắt đầu là đồng giả và $$t(N)$$ là số lần cân ít nhất nếu đồng tráo trở bắt đầu là đồng thật. Hơn nữa, ta gọi đồng tráo trở ở trạng thái $$g$$ nếu lần cân tiếp theo nó có khối lượng của đồng giả, là trạng thái $$t$$ nếu tiếp theo nó có khối lượng của đồng thật, và ở trạng thái $$a$$ nếu ta không biết trạng thái của nó là gì. Dễ thấy $$a(N) \ge t(N)$$ và $$a(N) \ge g(N)$$.

Hãy cùng xét các giá trị $$N$$ nhỏ:

- Nếu $$N = 2, 3$$, ta chỉ có 1 cách làm duy nhất là so sánh 2 đồng với nhau. Với tối đa 2 lần cân, ta sẽ xác định được đồng tráo trở. Do vậy $$g(2) = g(3) = 1$$ và $$t(2) = t(3) = a(2) = a(3) = 2$$.
- Nếu $$N = 4, 5$$, ta cần ít nhất 3 lần cân với trạng thái bắt đầu $$a$$ và $$t$$ và ít nhất 2 lần với trạng thái bắt đầu là $$g$$. Ta có thể làm như sau: cân $$1 + 2$$ và $$3 + 4$$ với nhau. Nếu cân không bằng nhau, đồng tráo trở ở về bên nhẹ và cần đúng 2 lần nữa để tìm ra nó (do trạng thái tiếp theo của nó là $$t$$). Nếu cân thăng bằng, lần thứ 2 cân 1 và 2, và lần thứ 3 cân 3 và 4. Và vấn đề được giải quyết. Do vậy $$a(4) = t(4) = a(5) = t(5) = 3$$ và $$g(4) = g(5) = 2$$.
- Liệu bạn đọc có còn nhớ cách giải bài toán 12 đồng tiền ở phần 1 của loạt bài toán cân tiền? Ý tưởng này có thể áp dụng ở đây, trong trường hợp 4 đồng, như sau: lần 1 cân 1 và 2; lần 2 cân 2 và 3; lần 3 cân 1 và 3. Nếu có 1 lần cân không thăng bằng trong 3 lần cân, ta phát hiện được đồng tráo trở. Nếu tất cả đều cân bằng, ta thấy rằng mỗi đồng trong số 3 đồng đầu đều được cân đúng 2 lần, do đó cả 3 đều phải là đồng thật, và do vậy đồng thứ 4 còn lại là đồng giả.

Trong các trường hợp nhỏ này, ta luôn thấy $$a(N) = t(N) = g(N) + 1$$, liệu điều này luôn đúng? Và thật vậy, trong [3], các tác giả đã chứng minh được:

$$a(N) = t(N) = g(N) + 1$$

và hơn nữa, xác định được với $$w$$ lần cân, có thể tìm ra đồng tráo trở trong tối đa $$N = J_{w+1}$$ đồng, với $$J$$ là số Jacobsthal, được định nghĩa: $$J_n = (2^n - (-1)^n)/3$$. Chi tiết kết quả này, bạn đọc có thể xem ở [3].

## 3. Bài toán đồng tiền xảo quyệt

Trước khi đi vào bài toán chính, một lần nữa chúng ta hãy cùng khảo sát phiên bản đơn giản hơn của bài toán: nếu chỉ có 3 đồng: 1 thật, 1 giả, và 1 xảo quyệt, hãy tìm ra 2 đồng chắc chắn có chứa đồng giả.

Ta có thể cân 2 lần cân với thuật toán ở dạng bảng như sau:

| Lần cân - TH | Cân | Bằng nhau | Bên trái nhẹ hơn | Bên phải nhẹ hơn |
|---|---|---|---|---|
| `1.1` | 1 và 2 | `=> 2.1` | `=> 2.2` | (- tt -) |
| `2.1` | 1 và 3 | (2, 3) | (1, 2) | (3) |
| `2.2` | 1 và 3 | (1, 3) | (1) | (3) |

trong đó lần cân có dạng `X.Y` ứng với lần cân thứ `X`, trường hợp `Y`, ví dụ `2.1` cho biết đây là lần cân thứ 2, trường hợp 1. Ký hiệu `=> A.B` cho biết nếu kết quả cân rơi vào trường hợp này thì sẽ đi đến lần cân `A`, trường hợp `B`. Ký hiệu `(M, N)` cho biết đồng giả phải là các đồng ở trong ngoặc, `(- tt -)` cho biết trường hợp này đã có, chỉ cần làm tương tự, `(\emptyset)` cho biết khả năng này không thể xảy ra.

Giải thích cho bảng này như sau: Lần 1, cân 2 đồng 1 và 2, nếu bằng nhau, lần 2 cân theo cách `2.1` (tức là cân 1 và 3); nếu 1 nhẹ hơn 2, lần 2 cân theo cách `2.2` (vẫn là cân 1 và 3); nếu 1 nặng hơn 2, làm tương tự như khi 1 nhẹ hơn 2 vì không mất tính tổng quát ta có thể đánh số lại 1 và 2.

Xét ở lần cân `2.1`, nếu 1 bằng 3 suy ra đồng 1 là đồng xảo quyệt, do vậy đồng giả phải ở trong 2 đồng `(2, 3)`. Tổng hợp lại, ta có 6 trường hợp như kết quả ở bảng:

- $$1 = 2$$ và $$1 = 3$$: suy ra đồng 1 là đồng xảo quyệt, nên đồng giả ở trong 2 hoặc 3.
- $$1 = 2$$ và $$1 < 3$$: đồng 3 không thể là đồng giả, do vậy đồng giả phải ở trong 1 hoặc 2.
- $$1 = 2$$ và $$1 > 3$$: đồng 1 không thể là đồng giả. Nếu đồng 2 là giả thì đồng 1 lúc này phải là đồng xảo quyệt và đồng 3 là thật (mâu thuẫn vì $$1 > 3$$), do vậy trường hợp này đồng 3 là giả.
- $$1 < 2$$ và $$1 = 3$$: tương tự như trường hợp $$(1 = 2$$ và $$1 < 3)$$, suy ra 2 không thể là đồng giả, nên đồng giả ở trong 1 hoặc 3.
- $$1 < 2$$ và $$1 < 3$$: suy ra đồng 1 là đồng giả.
- $$1 < 2$$ và $$1 > 3$$: đồng 1 phải là đồng xảo quyệt và suy ra đồng giả là 3.

Cách làm này ta có thể tổng quát hoá lên cho trường hợp $$3n$$ đồng, lúc này ta sẽ cần $$2n$$ lần cân với chiến thuật tương tự bằng cách chia thành 3 nhóm $$X_1, X_2, X_3$$ bằng nhau và cứ thế tiếp tục.

Như vậy với 2 lần cân, cách làm trên ta có thể xác định 2 đồng có chứa chắc chắn đồng giả từ $$N = 3$$ đồng, nhưng với 2 lần cân, ta có thể làm được với $$N = 4$$. Thật vậy, ta có thể cân như sau:

| Lần cân - TH | Cân | Bằng nhau | Bên trái nhẹ hơn | Bên phải nhẹ hơn |
|---|---|---|---|---|
| `1.1` | 1 và 2 | `=> 2.1` | `=> 2.2` | (- tt -) |
| `2.1` | 1 + 2 và 3 + 4 | (3, 4) | (1, 2) | (3, 4) |
| `2.2` | 3 và 4 | (1) | (1, 3) | (1, 4) |

Giải thích chi tiết hơn một chút, ta có thể thấy giả sử lần 1 có $$1 = 2$$, nghĩa là nếu 1 trong 2 đồng là giả, thì đồng còn lại phải là đồng xảo quyệt. Do vậy, lần thứ 2 (trường hợp `2.1` trong bảng) ta cân $$1 + 2$$ và $$3 + 4$$. Nếu cân không thăng bằng thì bên nhẹ hơn phải chứa đồng giả! Nếu cân thăng bằng thì đồng giả phải ở phía đối nghịch với đồng xảo quyệt. Điều này nghĩa là 1 và 2 không thể đồng thời đều không phải là đồng thật, hay nói cách khác, 3 và 4 phải chứa đồng giả.

Nếu lần 1 cân không bằng nhau và $$1 < 2$$, nghĩa là đồng 2 không thể là đồng giả và đồng 1 phải hoặc là đồng giả hoặc là đồng xảo quyệt. Lần 2 ta cân 3 và 4. Nếu $$3 = 4$$, rõ ràng không thể có đồng giả ở đây, do vậy chỉ có thể là 1 giả. Nếu không thăng bằng, đồng giả phải ở trong 1 và đồng nhẹ hơn (giữa 3 và 4).

Và đây, chúng ta đi đến lời giải của bài toán chính thức với 3 lần cân và 6 đồng:

| Lần cân - TH | Cân | Bằng nhau | Bên trái nhẹ hơn | Bên phải nhẹ hơn |
|---|---|---|---|---|
| `1.1` | 1 + 2 và 3 + 4 | `=> 2.1` | `=> 2.2` | (- tt -) |
| `2.1` | 1 + 3 và 5 + 6 | `=> 3.1` | `=> 3.2` | (5, 6) |
| `2.2` | 1 và 2 | `=> 3.3` | `=> 3.4` | (- tt -) |
| `3.1` | 2 + 4 và 5 + 6 | $$(\emptyset)$$ | (2, 4) | (5, 6) |
| `3.2` | 1 + 4 và 2 + 3 | (1, 3) | (1, 4) | (2, 3) |
| `3.3` | 1 + 2 và 5 + 6 | (5, 6) | (1, 2) | (5, 6) |
| `3.4` | 5 và 6 | (1) | (1, 5) | (1, 6) |

Và như vậy chúng tôi kết thúc loạt bài toán cân tiền ở đây. Các kết quả tổng quát hơn của bài toán này, độc giả quan tâm có thể tham khảo ở [2].

## Tài liệu tham khảo

1. N. Diaco, T. Khovanova, *Weighing Coins and Keeping Secrets*, pp. 1–14, arXiv:1508.05052 (2015).
2. T. Khovanova, K. Knop and O. Polubasov, *Chameleon Coins*, arXiv:1512.07338 [math.HO] (2015).
3. B. Chen, E. Erives, L. Fan, M. Gerovitch, J. Hsu, T. Khovanova, N. Malur, A. Padaki, N. Polina, W. Sun, J. Tan, and A. The, *Alternator Coins*, arXiv:1605.05601 [math.CO] (2016).
