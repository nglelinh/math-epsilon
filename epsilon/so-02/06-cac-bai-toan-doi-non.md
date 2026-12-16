---
layout: epsilon_article
issue_slug: "so-02"
slug: "06-cac-bai-toan-doi-non"
section: "Toán học giải trí"
title: "Các bài toán đội nón"
author: "Đặng Nguyễn Đức Tiến"
pages: "53–72"
year: 2015
lang: vi
permalink: /epsilon/so-02/cac-bai-toan-doi-non/
---

*Đặng Nguyễn Đức Tiến (Đại học Trento, Italy)*

Trong số 1 của Epsilon, chúng tôi đã giới thiệu với độc giả 15 bài toán đội nón được sưu tập trong hơn 50 năm (từ 1961 đến 2013), phân bố ở những mức độ khó và thể loại khác nhau. Để tiếp tục cuộc hành trình, trong chuyên mục phần này chúng tôi chọn lọc và trình bày những lời giải đẹp cho các bài toán đã được trình bày. Chúng tôi cũng giới thiệu với độc giả những lời giải tổng quát cũng như những ứng dụng thực tế cho các vấn đề từ những bài toán giải trí này.

## 1. Bài toán 3 chiếc nón

Để bắt đầu cuộc hành trình, chúng tôi mời quý độc giả cùng quay lại nhóm 3 bài toán đội nón số 4, số 5, và số 6.

> **Nhắc lại đề:** Có 3 người chơi, mỗi người được đội ngẫu nhiên một nón có màu đỏ hoặc xanh dương. Họ nhìn thấy màu nón của 2 bạn mình nhưng không biết màu của mình. Mỗi người cần phải đoán ra màu nón của mình, hoặc chọn bỏ qua nếu không đoán được. Nếu ít nhất một người đoán đúng màu nón và những người còn lại không đoán sai, họ thắng trò chơi. Họ sẽ thua nếu có người đoán sai hoặc cả 3 cùng chọn bỏ qua.
>
> Họ được trao đổi chiến thuật với nhau trước khi chơi nhưng trong khi tham gia thì không được trao đổi bất cứ thông tin gì. Tìm chiến thuật có xác suất thắng cao nhất.

Chúng ta bắt đầu bởi bài toán đội nón số 4 trước. Theo luật chơi, ta có thể thấy rằng nếu như cả 3 đều chọn “bỏ qua” thì họ sẽ thua trong mọi tình huống, vì vậy, trong các cách trả lời dễ thấy phải có ít nhất một người gọi lên màu nón. Xét trường hợp nếu cả 3 người chơi đều cùng chọn một màu, hoặc cùng chọn ngẫu nhiên mà không “bỏ qua” thì xác suất để cả 3 cùng thắng là $$1/8$$, tức $$12.5\%$$ vì có tất cả 8 khả năng khác nhau cho 3 người. Một chiến thuật tốt hơn có thể dễ dàng được tìm thấy là 1 người chọn ngẫu nhiên, và 2 người chọn bỏ qua. Lúc này ta có xác suất thắng là $$1/2 = 50\%$$. Liệu đây có phải là chiến thuật tốt nhất?

Như gợi ý của bài toán đội nón số 6, chiến thuật này chưa phải là chiến thuật tốt nhất. Lời giải sau cho ra xác suất thắng lợi cao hơn: nếu một người thấy 2 người đội nón khác màu nhau, họ sẽ chọn “bỏ qua” và nếu thấy 2 người đội nón trùng màu nhau, sẽ chọn màu ngược lại.

Với cách này, họ sẽ luôn đoán đúng $$6/8$$ trường hợp và chỉ sai trong $$2/8$$ trường hợp khi cả 3 nón cùng màu nhau (xem ví dụ ở Hình 6.1).

![Hình 6.1: Chiến thuật 3 chiếc nón](/public/epsilon/so-02/figures/fig6-1-ba-non.svg)

Lời giải này cho khả năng thắng lợi là $$6/8 = 75\%$$ nếu như nón được đội thật sự là ngẫu nhiên. Tuy nhiên, trong thực tế (như mô tả trong bài toán đội nón số 6), người dẫn trò sẽ nhanh chóng nhận ra chiến thuật của họ và sẽ đội nón cho họ cùng màu nhau với tần suất nhiều hơn, hoặc thậm chí luôn luôn đội cùng màu. Khi đó khả năng chiến thắng từ $$75\%$$ sẽ giảm xuống thành $$0\%$$! Vậy người chơi phải đối phó thế nào với **người dẫn trò “xảo quyệt”**?

Một đối sách có thể nghĩ ra cho chiến thuật chơi dài hạn là khi người quản trò đổi qua đội nón cùng màu, khi thấy 2 nón giống màu nhau, họ sẽ chọn màu đó. Như vậy với trường hợp này họ sẽ thắng $$100\%$$. Và tất nhiên, người quản trò lại học được cách này và quay lại phân bố với 6 trường hợp kia hoặc quay lại với phân bố ngẫu nhiên nón. Xác suất chiến thắng khi đó sẽ thay đổi $$75\% \to 0\% \to 100\% \to 75\% \to \dots$$ lặp đi lặp lại như một cuộc chiến giữa những người chơi và người dẫn trò. Trung bình chiến thắng do vậy là $$58\%$$. Liệu có cách làm tốt hơn $$58\%$$ để đối phó với người dẫn trò xảo quyệt?

Rất thú vị là chúng ta có thể nâng cấp chiến thuật cũ để bảo toàn khả năng chiến thắng $$75\%$$. Chiến thuật này như sau: Chúng ta có 8 cách đội nón khác nhau và các cách này có thể ghép thành từng cặp “đối xứng” nhau, đỏ đối với xanh. Ví dụ 3 nón đỏ-đỏ-đỏ ĐĐĐ, sẽ đối với 3 nón xanh-xanh-xanh XXX, hoặc ĐXĐ sẽ đối với XĐX. Tưởng tượng trên một hình lập phương với tọa độ các đỉnh tương ứng lần lượt với các cách đội nón, và 2 đỉnh nối với nhau khi chỉ có 1 nón khác màu nhau. Các cấu hình đội nón “đối xứng” chính là các đỉnh đối xứng nhau trên hình lập phương này.

![Hình 6.2: Chiến thuật đối phó với người dẫn trò “xảo quyệt”](/public/epsilon/so-02/figures/fig6-2-lap-phuong.svg)

Với cách thể hiện này, nhiệm vụ của người chơi là xác định nhóm mình ở đỉnh nào trên hình lập phương! Với mỗi người chơi, khi thấy được 2 màu nón của người chơi đối diện, người này sẽ xác định được mình đang ở cạnh nào và nhiệm vụ là hoặc bỏ qua, hoặc đoán xem mình ở đỉnh nào. Với cấu hình này, nếu chấp nhận “hi sinh” một cặp đỉnh đối xứng bất kỳ, ta sẽ luôn xác định được đỉnh cần tìm bằng cách luôn trả lời hướng về các đỉnh màu xanh khi tình trạng đang ở một cạnh nối giữa đỉnh “xanh” và đỉnh “xám”, ngược lại sẽ chọn bỏ qua. Chiến thuật này chỉ sai khi nhóm người chơi có đỉnh rơi vào cặp đỉnh đã được chọn “hi sinh”, lúc đó cả 3 người đều là 3 cạnh nối ra từ các đỉnh “xám” này. Như vậy, cách chơi theo chiến thuật ở câu hỏi 1 là chọn cặp đỉnh XXX và ĐĐĐ và có thể dễ dàng bị “bắt bài” bởi người dẫn trò chơi (Hình 6.2). Nhưng ta có thể chọn các cặp đỉnh như (XĐX và ĐXĐ), hay (XXĐ và ĐĐX)... và đều có xác suất thắng lợi là $$75\%$$ cho trường hợp đội nón ngẫu nhiên. Lúc này, người dẫn chương trình không thể “bắt bài” vì nhóm người chơi luôn linh động thay đổi được cặp đỉnh “hi sinh” ngầm định, và buộc người dẫn trò phải đội nón một cách ngẫu nhiên cho họ, và chiến thắng đến với xác suất $$75\%$$!

Một chiến thuật ví dụ cho trường hợp nếu chọn cặp XĐX và ĐXĐ (xem Hình 6.2 bên phải) như sau:

- Người 1: nếu gặp xanh - đỏ sẽ chọn xanh, điều này tương ứng với cạnh ĐXĐ - XXĐ (màu đỏ trên hình), và vì cặp đỉnh “hi sinh” có chứa ĐXĐ nên ta chọn xanh. Nếu gặp đỏ - xanh sẽ chọn đỏ, điều này tương ứng với cạnh màu xanh lá cây trên hình. Người 1 chọn bỏ qua nếu thấy 2 nón cùng màu (vì các cạnh này nối các đỉnh không thuộc tập “hi sinh”).
- Người 2: nếu gặp nón cùng màu, sẽ chọn màu đó, ngược lại sẽ chọn bỏ qua.
- Người 3: nếu gặp xanh - đỏ sẽ chọn đỏ; nếu gặp đỏ - xanh sẽ chọn xanh, và bỏ qua nếu cùng màu.

Xét cụ thể 8 cách đội nón có thể có, ta có kết quả như sau:

| Nón 1 | Nón 2 | Nón 3 | Đoán 1 | Đoán 2 | Đoán 3 | Kết quả |
| --- | --- | --- | --- | --- | --- | --- |
| Xanh | Xanh | Xanh | Bỏ qua | Xanh | Bỏ qua | Đúng |
| Xanh | Xanh | Đỏ | Xanh | Bỏ qua | Bỏ qua | Đúng |
| Xanh | Đỏ | Xanh | Đỏ | Xanh | Đỏ | **Sai** |
| Xanh | Đỏ | Đỏ | Bỏ qua | Bỏ qua | Đỏ | Đúng |
| Đỏ | Xanh | Xanh | Bỏ qua | Bỏ qua | Xanh | Đúng |
| Đỏ | Xanh | Đỏ | Xanh | Đỏ | Xanh | **Sai** |
| Đỏ | Đỏ | Xanh | Đỏ | Bỏ qua | Bỏ qua | Đúng |
| Đỏ | Đỏ | Đỏ | Bỏ qua | Đỏ | Bỏ qua | Đúng |

Với 2 trường hợp còn lại (XXĐ - ĐĐX và XĐĐ - ĐXX) cũng không khó để tìm ra chiến thuật tương tự với khả năng thắng $$6/8$$. Như vậy, với cách làm ngẫu nhiên chọn cặp đỉnh “hi sinh” người chơi đã buộc người dẫn trò phải đội nón ngẫu nhiên, và do vậy, xác suất thắng lợi bảo toàn với tỉ lệ $$75\%$$.

### Tổng quát hóa cho $$2^n - 1$$ người chơi

Tiếp theo, chúng tôi xin mời độc giả cùng xem lời giải mở rộng cho bài toán với trường hợp $$N = 2^n - 1$$ người chơi, và đây cũng chính là câu trả lời cho bài toán đội nón số 5 khi thay $$n = 4$$. Lưu ý rằng hiện nay lời giải đẹp chỉ mới được tìm thấy ở trường hợp tổng quát nhưng đặc biệt này, tức $$N = 2^n - 1$$. Với các trường hợp khác, lời giải vẫn còn đang bỏ ngõ. Chúng tôi sẽ trình bày cách làm cụ thể cho trường hợp này và sau đó sẽ liên kết cách làm này với mã Hamming, một mã sửa lỗi tuyến tính nổi tiếng và được sử dụng rộng rãi trong viễn thông.

Cách làm như sau: gán thứ tự cho người chơi từ $$1$$ đến $$N$$, và đổi các số này sang nhị phân. Chúng ta sẽ sử dụng phép sánh khác (XOR)[^1] trên các chuỗi nhị phân này. Đặc tính quan trọng của phép XOR là với số $$k$$ bất kỳ, $$k \oplus k = 0$$, bởi vì $$k$$ khớp với chính nó trên mọi bit. Gọi $$T$$ là tổng (XOR) của tất cả người chơi có nón màu đỏ. Chiến thuật của người chơi là đoán sao cho $$T$$ khác $$0$$ và khi đó, họ sẽ thắng nếu $$T$$ thật sự khác $$0$$ (tất nhiên, họ sẽ sai khi $$T = 0$$).

Cụ thể chiến thuật như sau: Gọi $$t_k$$ là tổng XOR các người đội nón đỏ mà người thứ $$k$$ thấy được.

- Nếu $$t_k = 0$$, anh ta sẽ đoán “đỏ” (vì nếu anh ta đoán xanh, $$T$$ sẽ không cập nhật và sẽ bằng $$0$$).
- Nếu $$t_k = k$$, anh ta sẽ đoán “xanh” (vì nếu anh ta đoán đỏ thì $$T = t_k \oplus k = k \oplus k = 0$$).
- Ngược lại, nếu $$t_k \neq 0$$ và $$t_k \neq k$$, anh ta chọn bỏ qua.

Lúc này như ta thấy, nếu $$T$$ thật sự bằng $$0$$, tất cả đều sẽ đoán sai. Nếu $$T = k \neq 0$$, người thứ $$k$$ sẽ đoán đúng và tất cả những người khác đều chọn bỏ qua, nên họ sẽ chiến thắng. Vì $$T$$ có giá trị từ $$0$$ đến $$N$$ nên xác suất thắng lợi là $$N/(N + 1)$$.

Liệu chiến thuật này có thể nâng cấp lên để đối phó với người dẫn trò “xảo quyệt”? Câu trả lời là có với cách làm tương tự như phần trình bày ở trên.

> ### Mã Hamming và bài toán đội nón số 5
>
> Giả sử tôi muốn gửi một thông điệp cho bạn và thông điệp này được mã hóa thành các bit nhị phân (ký số 0 hoặc 1). Tuy nhiên ở giữa đường truyền có kẻ can thiệp, và thay đổi một bit nào đó trước khi bạn nhận được thông điệp. Vì vậy, tôi phải tìm ra cách thêm vào một số thông tin bổ sung cho thông điệp sao cho khi nhận được, bạn có thể phát hiện thông điệp đã bị thay đổi và hơn nữa, bạn có thể khôi phục lại thông điệp gốc. Một trong những phương pháp cơ bản để phòng chống việc sửa đổi này là sử dụng “mã tái diễn”: tôi sẽ gửi một lần 3 bit giống nhau cho cùng 1 bit mà tôi muốn gửi cho bạn: `000` hoặc `111`. Lúc này, dù kẻ can thiệp có thay đổi bất kỳ bit nào, tôi cũng sẽ khôi phục lại được. Cách làm này tuy đạt mục đích, nhưng hiệu quả không cao, vì nội dung thừa chiếm đến 2 lần nội dung thông tin cần gửi.
>
> Mã Hamming[^2] đưa ra cách tốt hơn cho việc sửa lỗi này, trong đó cứ $$2^k - 1$$ bit thông tin gửi đi chỉ có $$k$$ bit bổ sung, còn lại $$2^k - k - 1$$ bit là dữ liệu. Ví dụ với $$k = 4$$, khi gửi một thông điệp có chiều dài 15 bit thì trong đó 11 bit là dữ liệu (so với chỉ 5 bit là dữ liệu ở phương pháp sử dụng mã tái diễn). Chi tiết cách hoạt động của mã Hamming độc giả có thể dễ dàng tìm thấy tại Wikipedia. Ở đây, chúng tôi chỉ chỉ ra mối quan hệ giữa Hamming và bài toán đội nón số 5.
>
> Một đặc tính đáng chú ý của mã Hamming là bất kỳ chuỗi (có chiều dài $$2^k - 1$$) nào cũng hoặc là một thông điệp đúng, hoặc chỉ bị sai ở một bit. Điều này khác biệt với mã tái diễn vì ở mã tái diễn có một số thông điệp sẽ không bao giờ xuất hiện. Ví dụ, bạn sẽ không bao giờ nhận được mã `001011` vì ở đây có đến 2 bit bị thay đổi. Ở mã Hamming, mọi chuỗi đều có khả năng xuất hiện.
>
> Bây giờ, giả sử ta mã hóa những người đội nón xanh là 0 và nón đỏ là 1, khi đó một cách đội nón cho $$N$$ người trở thành một “thông điệp” $$N$$ bit. Lúc này, mỗi người sẽ có thể thấy toàn bộ những bit khác, trừ bit của anh ta, và tất nhiên chỉ có 2 khả năng hoặc anh ta là bit 0 (xanh), hoặc là bit 1 (đỏ). Người chơi sẽ dùng chiến thuật là luôn giả định chuỗi $$N$$ bit hiện tại KHÔNG PHẢI là một “thông điệp” đúng. Cụ thể: nếu một người chơi thấy rằng nếu bit tương ứng với anh ta có giá trị 0 sẽ biến chuỗi thành một thông điệp đúng, anh ta sẽ chọn “đỏ” (ứng với bit 1), và ngược lại. Nếu anh ta thấy rằng cả 0 và 1 đều có thể làm thành một “thông điệp” đúng, anh ta chọn bỏ qua. Chiến thuật này chỉ gặp thất bại khi “thông điệp” ban đầu đúng và thành công nếu “thông điệp” sai. Vì cứ mỗi thông điệp đúng sẽ có tương ứng $$N$$ thông điệp sai, nên xác suất thắng lợi là $$N/(N + 1)$$, tương tự như chiến thuật đã nêu ở bài toán đội nón số 5.

## 2. Các bài toán của Konstantin Knop

Chúng tôi mời độc giả tiếp tục đi đến phần lời giải của 2 bài toán tuyệt đẹp do Konstantin Knop đề xuất: bài toán đội nón số 7 và bài toán đội nón số 9.

Như đã đề cập đến ở Epsilon số 1, đây là nhóm các bài toán mà người chơi xếp thành hàng nên số lượng nón mà người chơi quan sát được gặp giới hạn. Điều này không xảy ra ở nhóm bài toán đội nón ở trên là mỗi người chơi đều thấy được nón của mọi người chơi khác (trừ nón của mình). Tuy nhiên, ở nhóm bài toán trước, người chơi không biết được những người khác sẽ đoán màu gì, còn ở nhóm bài toán này, thứ tự nêu lên màu nón cũng thuộc về chiến thuật chơi. Để tiện theo dõi, chúng tôi nhắc lại đề của bài toán đội nón số 7 cho trường hợp 3 màu:

> Có 100 người được xếp thành một hàng, mỗi người được đội một nón chọn ngẫu nhiên trong 3 màu cho trước. Mỗi người chỉ nhìn thấy màu nón của những người đứng trước mình mà không thấy nón của mình và những người đứng sau. Lần lượt mỗi người sẽ phải đoán màu nón của mình và hô to cho những người khác nghe. Người đứng cuối cùng (là người thấy màu nón của toàn bộ 99 người trước) là người bắt đầu phải đoán. Người chơi không được trao đổi bất kỳ thông tin gì với nhau ngoại trừ lắng nghe màu nón từ người đoán trước. Đúng sai cũng chỉ được biết khi người cuối cùng đã đoán xong. Hãy tìm chiến thuật sao cho số người đoán sai là ít nhất.

Ở đây, sau khi đã quen thuộc với nhóm bài toán ở phần 1, ta thấy đây cũng là một dạng mã sửa sai. Cụ thể trong bài toán này, chiến thuật sử dụng modulo được áp dụng. Chúng tôi trình bày ở đây chiến thuật tổng quát cho bài toán với $$M$$ người chơi và $$N$$ màu nón, chiến thuật như sau:

- Gán mỗi màu tương ứng với một con số từ $$0$$ đến $$N - 1$$.
- Người đầu tiên tính tổng tất cả những màu nón mà anh ta quan sát được, lấy modulo theo $$N$$ và hô màu nón tương ứng.
- Những người tiếp theo, căn cứ vào lời hô của những người trước đó, và tổng của những người đứng trước mình sẽ đoán đúng màu nón của mình.

Như vậy, cách làm này chỉ có người đầu tiên là có khả năng đoán sai, và vì có $$N$$ màu khác nhau, nên khả năng tất cả mọi người đều đoán đúng chỉ phụ thuộc vào khả năng người đầu đoán đúng, và khả năng này là $$1/N$$.

Hãy thử xét một ví dụ đơn giản với 5 người chơi, 3 màu nón và mỗi người lần lượt đội các nón là $$(1, 2, 0, 2, 1)$$:

- Người đầu tiên, quan sát được trước mình có các nón $$(2, 0, 2, 1)$$, có tổng bằng $$2 + 0 + 2 + 1 \equiv 2 \pmod{3}$$, người này sẽ hô mình có màu $$2$$ (và sai).
- Người tiếp theo, quan sát thấy trước mình có $$(0, 2, 1)$$ và căn cứ vào lời đoán của người trước đó $$2$$, nên sẽ đoán là $$2 - 0 - 2 - 1 \equiv 2 \pmod{3}$$ (đúng).
- Người thứ 3, quan sát thấy $$(2, 1)$$ và căn cứ vào lời đoán của 2 người trước $$(2, 2)$$, nên đoán là $$2 - 2 - 2 - 1 \equiv 0 \pmod{3}$$ (đúng).
- Người thứ 4, quan sát thấy $$(1)$$ và căn cứ vào lời đoán của 3 người trước $$(2, 2, 0)$$, nên đoán là $$2 - 2 - 0 - 1 \equiv 2 \pmod{3}$$ (đúng).
- Người cuối cùng, căn cứ vào lời đoán của 4 người trước $$(2, 2, 0, 2)$$, nên đoán là $$2 - 2 - 0 - 2 \equiv 1 \pmod{3}$$ (đúng).

Kết quả là 4 người sau đều luôn luôn đoán đúng và người đầu tiên xác suất đúng là $$1/3$$.

Tiếp theo, chúng tôi trình bày lời giải cho bài toán đội nón số 9. Để tiện theo dõi, chúng tôi nêu lại đề ở đây.

> Có 100 người xếp thành hàng, mỗi người được đội một nón trong số 101 nón khác màu nhau. Mỗi người chỉ thấy nón của những người đứng trước mình và không thấy nón của mình cũng như những người đứng sau. Lần lượt mỗi người từ sau ra trước phải đoán màu nón của mình và hô to cho mọi người cùng nghe. Màu nào đã hô rồi sẽ không được hô lại nữa. Người chơi không được trao đổi thông tin với nhau. Tìm chiến thuật sao cho khả năng tất cả đều đoán đúng là cao nhất.

Thoạt nhìn, 2 bài toán này khá giống nhau, nhưng khi thật sự giải chúng ta sẽ thấy đây là một bài khác, và mỗi bài có vẻ đẹp riêng biệt. Trước khi đi vào phân tích lời giải cho bài này, chúng tôi xin nhắc lại hai khác biệt cơ bản giữa bài toán đội nón số 9 so với bài toán số 7:

- $$N$$ người chơi, mỗi người đội một nón trong số $$N + 1$$ nón khác màu nhau. Điều này có nghĩa là màu nón mỗi người đều khác nhau. Ở bài số 7, ta không có ràng buộc giữa số người chơi và số màu nón, hơn nữa họ có thể đội nón giống màu nhau.
- Màu hô rồi không được hô lại. Ở bài số 7, điều kiện này không có.

Như đã phân tích ở trên, ta thấy rằng có thể áp dụng chiến thuật cũ với modulo $$101$$, nhưng vì điều kiện không cho phép màu hô rồi được dùng lại nên chiến thuật gặp trở ngại! Vì người chơi đầu tiên (đứng cuối hàng) sau khi đã chọn 1 màu nón (theo modulo), thì khả năng trùng với màu của một trong những người đứng trước là rất cao, lên đến $$99/101$$, nên có thể nói rằng gần như sẽ có một người tuy biết rõ màu nón của mình, nhưng không thể hô! Và chúng ta gặp bế tắc ở đây!

Konstantin Knop, tác giả của bài toán, đưa ra gợi ý như sau: Hãy để người chơi không may mắn hô lên màu nón của người xếp đầu hàng (người không thấy nón của ai). Lúc này, tất cả những người chơi chưa đoán màu nón của mình nếu thấy có người nào đó (trừ người đầu tiên) đoán màu của người đầu hàng, sẽ biết rằng đó là kẻ “không may mắn”. Những người tiếp theo, căn cứ vào đó sẽ tính được màu nón của mình (và không trùng lại nữa), và chỉ có người đứng đầu hàng (người đoán cuối cùng) là đoán sai, do màu nón của anh ta đã bị sử dụng.

Như vậy với chiến thuật này, không quá 3 người phải hi sinh để cứu mọi người khác. Trong số này, không phải ai cũng là “anh hùng”, vì người cuối hàng (người đoán đầu tiên) biết màu nón của mình với xác suất $$1/2$$. Bằng cách thông báo những gì mình thấy, anh ta hi sinh cơ hội của mình. Hai người còn lại “ra đi” trước cả khi họ phải đoán.

Liệu phương án trình bày ở trên là tối ưu? Câu trả lời là chưa. Bạn đọc hẳn sẽ đặt câu hỏi vì sao chúng tôi (và cả tác giả của bài toán) bàn về phương án này, mặc dù nó chưa phải lời giải cần tìm? Đơn giản là vì nó đẹp và nó có thể giải quyết tổng quát với $$M > N$$ nón.

Để đi đến lời giải tối ưu cho bài toán này, chúng tôi xin mời độc giả rời xa modulo mà chuyển sang một phương thức khác: **sử dụng hoán vị**!

Hãy tưởng tượng, ta có thêm một người chơi “ảo”, đội chiếc nón còn lại và đứng sau người cuối hàng. Như vậy, toàn bộ cách đội nón trở thành hoán vị của 101 số!

Làm thế nào để người chơi (không ảo) đầu tiên có thể truyền tải thông tin cho các người khác đoán ra hoán vị của tất cả bọn họ? Trước mặt anh ta là 99 người, nên chỉ có 2 hoán vị có thể có khi quan sát từ vị trí này. Với chỉ một bit thông tin (ứng với 2 hoán vị) như vậy, làm sao họ có thể chiến thắng? Câu trả lời là anh ta sẽ chọn màu sao cho hoán vị tương ứng là một *hoán vị chẵn* (even permutation)[^3]. Căn cứ vào đó những người chơi tiếp theo sẽ đoán ra màu nón của mình, nằm trong số 2 màu mà họ chưa nghe thấy hoặc chưa quan sát thấy. Nhờ vào hoán vị chẵn, họ sẽ chọn đúng màu nón của mình! Một lời giải đơn giản và tuyệt đẹp!

Chúng ta hãy cùng xét ví dụ cụ thể như sau: Giả sử có 3 người chơi và 4 nón:

- Giả sử người đứng cuối hàng thấy nón người đứng đầu tiên là 2 và người tiếp theo là 4, nghĩa là các hoán vị có thể có sẽ có dạng `[* * 4 2]`. Cụ thể, có 2 hoán vị có thể có là `[1 3 4 2]` và `[3 1 4 2]`. Vì `[1 3 4 2]` là hoán vị chẵn (`[3 1 4 2]` là hoán vị lẻ), nên người đầu tiên sẽ hô mình có màu 3 (và gán 1 cho người “ảo”).
- Lúc này, người tiếp theo có thông tin cho anh ta là `[* 3 * 2]`, nên có 2 hoán vị tương ứng là `[1 3 4 2]` và `[4 3 1 2]`, nên anh ta sẽ chọn `[1 3 4 2]` do `[1 3 4 2]` là hoán vị chẵn và `[4 3 1 2]` là hoán vị lẻ (có 5 nghịch thế). Vì vậy, anh ta hô màu 4 cho mình. Và đây là kết quả đúng.
- Người cuối cùng, lắng nghe thông tin từ 2 người trước, nên có `[* 3 4 *]` và có 2 hoán vị để anh ta có thể chọn là `[1 3 4 2]` và `[2 3 4 1]`. Ở đây một lần nữa anh ta sẽ chọn `[1 3 4 2]` vì đó là hoán vị chẵn (`[2 3 4 1]` có 3 nghịch thế, nên là hoán vị lẻ) nên sẽ hô màu 2 cho mình.

Vậy theo chiến thuật này, chắc chắn $$N - 1$$ người sau sẽ đoán đúng màu nón của mình và người đầu tiên có 2 khả năng để chọn nên khả năng chiến thắng cho tất cả mọi người là $$1/2$$.

Tiếp theo, để kết thúc cho chuyên mục “Các bài toán đội nón”, chúng tôi trình bày phần lời giải cho một trường hợp rất khó với bài toán vô hạn nón, trong đó phần lớn phải sử dụng đến sự hỗ trợ của máy tính.

## 3. Bài toán vô hạn nón

Trong phần này, chúng tôi tham khảo và gần như dịch lại phần lớn những ghi chú từ bài toán #1179 trong chuyên mục “Câu đố hàng tuần” của nhà toán học Stan Wagon (Đại học Macalester). Như 2 phần trước, chúng tôi đăng lại đề bài ở đây để độc giả tiện theo dõi.

> Bài toán này được đề ra bởi Lionel Levine (Đại học Cornell) vào năm 2011 như sau: Bốn người cùng tham gia một trò chơi đoán nón như sau: Người dẫn trò sẽ đội vô hạn các nón có màu trắng hoặc đen lên đầu mỗi người với xác suất nón trắng và đen là như nhau và bằng $$\frac{1}{2}$$. Các nón của mỗi người được đánh số lần lượt $$1, 2, \dots$$ Mỗi người chơi chỉ thấy được toàn bộ nón của 3 người khác nhưng nón của mình thì họ không thấy.
>
> Mỗi người sẽ được phát một tờ giấy và họ được phép ghi vào đó một con số, ứng với chỉ số của nón của họ mà họ đoán là màu đen. Sau khi nhận đủ trả lời, người dẫn trò sẽ kiểm tra số được ghi trên giấy của mỗi người.
>
> Nếu cả 4 người cùng đoán đúng (tức là 4 người đều ghi được con số ứng với nón màu đen của mình), họ thắng trò chơi, ngược lại, chỉ cần một người đoán không đúng, họ thua. Bốn người được thảo luận trước chiến thuật trước khi chơi và không có bất kỳ trao đổi nào sau đó. Họ cũng không biết được thời điểm mà những người khác đưa giấy cho người dẫn trò. Hãy tìm chiến thuật để xác suất thắng là cao nhất.

Ví dụ: họ đều ghi số 2015 vào các mảnh giấy. Khi đó, cơ hội chiến thắng sẽ là $$1/16$$ vì xác suất nón thứ 2015 của mỗi người là $$1/2$$.

### 3.1. Chiến thuật New Zealand

Lời giải đầu tiên trình bày ở đây được Stan Wagon gọi là *chiến thuật New Zealand* (vì đội bóng bầu dục của New Zealand có tên và biểu tượng là ALL-BLACKS). Chiến thuật như sau:

> Người thứ $$j$$ sẽ tìm ra chỉ số $$\#j$$ nhỏ nhất sao cho toàn bộ nón thứ $$\#j$$ của tất cả những người quan sát được đều có màu đen. Người này sẽ đoán màu nón thứ $$\#j$$ của mình cũng là màu đen.

Chiến thuật này sẽ thành công nếu tại vị trí nào đó tất cả đều đội nón đen và thất bại nếu như có 1 người đội nón trắng. Vì có $$n$$ khả năng có 1 người đội nón trắng và 1 khả năng tất cả đều đội nón đen, nên xác suất thành công của chiến thuật sẽ là $$1/(n + 1)$$.

Hãy thử phân tích cho trường hợp đơn giản với 2 người chơi: ta thấy nếu các nón đầu tiên có màu là Đen-Đen, họ sẽ thành công. Nếu có màu Trắng-Trắng họ sẽ đi lên cặp tiếp theo, nếu là Đen-Trắng hoặc Trắng-Đen, họ sẽ thất bại. Như vậy xác suất để chiến thắng là $$1/3$$.

Stan Wagon, sau đó nhận ra rằng nếu như chiến thuật là tìm ra chỉ số $$\#j$$ nhỏ nhất trong đó có đúng $$k$$ nón trắng cũng sẽ thành công với xác suất $$1/(n + 1)$$ với $$k < n$$ bất kỳ. Chiến thuật New Zealand với mở rộng này đồng nghĩa với $$k = 0$$. Tư tưởng này khá gần với phần 1 của bài trong chiến thuật đối phó với người dẫn trò “xảo quyệt”.

Đây có phải là chiến thuật tốt nhất? Câu trả lời là chưa phải, nhưng đây là một chiến thuật đơn giản có hiệu quả rất tốt. Theo Stan Wagon, với $$n = 2$$ và $$n = 3$$, hiệu quả của chiến thuật có thể so sánh với các chiến thuật phức tạp hơn. Tuy nhiên với $$n$$ tổng quát, chiến thuật được đưa ra bởi Peter Winkler sẽ thành công với xác suất xấp xỉ $$1/\log(n)$$, khi $$n$$ lớn sẽ vượt trội chiến thuật New Zealand.

### 3.2. Chiến thuật Winkler (2011)

Chiến thuật này như sau: tất cả người chơi sẽ thống nhất với nhau một số $$t$$ và mỗi người sẽ đoán dựa trên 2 tiêu chí sau đây:

- **Tiêu chí (A):** Trong số $$t$$ nón đầu tiên của mỗi người đều có ít nhất một nón đen.
- **Tiêu chí (B):** Tổng các chỉ số của nón đen đầu tiên trên đầu mọi người chia hết cho $$t$$.

Người chơi thứ $$j$$ quan sát thấy toàn bộ $$n - 1$$ nón đen đầu tiên của những người chơi khác nên khi có $$t$$ và áp dụng 2 tiêu chí trên, anh ta sẽ nhanh chóng tính ra được chỉ số nón đen đầu tiên của mình. Và đó là con số duy nhất trong khoảng từ $$1$$ đến $$t$$.

Xét tiêu chí (A) với $$n = 1000$$ người chơi và giá trị $$t = 13$$, khi đó xác suất trong 13 nón đầu có nón đen xuất hiện của một người là $$1 - (1/2)^{13}$$ và do vậy xác suất cả $$n$$ người đều có nón đen trong số $$t$$ nón đầu sẽ là $$(1 - (1/2)^{13})^{1000} = 0.885$$, nghĩa là xấp xỉ $$88.5\%$$. Xác suất này sẽ tiến dần đến xấp xỉ $$100\%$$ khi $$t$$ tăng.

Xét tiêu chí (B), xác suất để tổng tất cả các chỉ số của nón đen đầu tiên chia hết cho $$t$$ là $$1/t$$.

Như vậy, chiến thuật Winkler đề ra sẽ thành công khi cả (A) và (B) đều đúng, nghĩa là xác suất thành công sẽ là:

$$\left(1 - \frac{1}{2^t}\right)^n \frac{1}{t}$$

nếu ta xét (A) và (B) như 2 biến cố độc lập (mặc dù thực tế (A) và (B) không hoàn toàn độc lập).

Câu hỏi đặt ra là với chiến thuật như vậy, xác suất chiến thắng là bao nhiêu? Và giá trị $$t$$ cần chọn là bao nhiêu? Để chiến thuật Winkler thành công với xác suất cao nhất, cần tìm ra giá trị $$t$$ sao cho xác suất của cả (A) và (B) đồng xảy ra đạt giá trị cực đại.

Để tìm cực trị cho $$\left(1 - \frac{1}{2^t}\right)^n \frac{1}{t}$$, ta xét đạo hàm:

$$\frac{\partial}{\partial t} \left\{ \frac{(1 - \frac{1}{2^t})^n}{t} \right\} = \frac{(1 - 2^{-t})^n (n t \log(2) - 2^t + 1)}{(2^t - 1)t^2}.$$

Vì $$t > 0$$ và $$n > 0$$ nên đạo hàm bằng $$0$$ khi:

$$n t \log(2) - 2^t + 1 = 0 \iff 2^t = n t \log(2) + 1.$$

Ta có khai triển MacLaurin của $$2^t$$ là:

$$2^t = \sum_{n=0}^{\infty} \frac{t^n \log^n(2)}{n!}.$$

Giá trị $$t$$ thỏa mãn sẽ xấp xỉ $$t \approx \log_2(2n - 2)$$.

Ở đây, tiêu chí (B) cần quan tâm cao hơn vì có khả năng giá trị tối ưu sẽ đạt được khi tổng các chỉ số đầu tiên có giá trị khác $$0 \pmod{t}$$, nghĩa là xác suất tối ưu có thể xảy ra khi tổng này đồng dư với $$s \pmod{t} \neq 0$$ nào đó. Chiến thuật Winkler vì vậy trở thành tìm cặp giá trị $$(t, s)$$ sao cho giá trị xác suất đạt cực đại với đầu vào $$n$$ cho trước. Ta có thể tìm ra giá trị này thông qua thuật toán như sau:

Gọi $$F(n, t, s)$$ là số cách đội nón cho $$n$$ người với $$t$$ nón đầu tiên sao cho cả 2 tiêu chí (A) và (B) đều thỏa. Khi đó, xác suất thành công chính là $$F(n, t, s)/2^{tn}$$.

$$F$$ có thể xây dựng đệ quy như sau:

- $$F[1, t, 0] = 1$$, lưu ý, ở đây cần hiểu là $$s = t$$, và với $$n = 1$$ thì chỉ có 1 khả năng là nón vị trí $$t$$ là nón đầu tiên có màu đen.
- $$F[1, t, s] = 2^{t-s}$$, vì chỉ cần nón ở vị trí $$s$$ là nón đầu tiên màu đen, các nón sau đó có thể có màu tùy ý.
- $$F[n, t, s] = \sum_{k=1}^t 2^{t-k} F[n - 1, t, \mathrm{modulo}(s - k, t)]$$, đây chỉ là đệ quy dựa trên kết quả ở bước trước.

Một số kết quả tính toán với chiến thuật Winkler:

- $$n = 2$$ và $$n = 3$$: chiến thuật Winkler không tốt hơn chiến thuật New Zealand. Cụ thể xác suất tối ưu cho $$n = 2$$ là $$F(2, 2, 0)/16 = 5/16 < 1/3$$ và $$n = 3$$ là $$F(3, 3, 0)/512 = 121/512 < 1/4$$.
- $$n = 4$$, chiến thuật Winkler nhắm tới $$s = 0$$ không nhỉnh hơn New Zealand, nhưng với kết quả tối ưu $$t = 4$$ và $$s = 1$$, xác suất là $$421/2048$$, hay $$0.2056$$, khoảng $$3\%$$ nhiều hơn $$1/5$$.
- Với $$n$$ lớn, chiến thuật Winkler vượt trội chiến thuật New Zealand. Với $$n = 1000$$, $$(t, s)$$ tối ưu là $$(13, 10)$$ xác suất tính được xấp xỉ $$0.068$$, tức là 68 lần tốt hơn xác suất $$1/1001$$ của chiến thuật New Zealand.

### 3.3. Những ý tưởng mới

Chiến thuật Winkler mặc dù cho ra kết quả rất tốt với $$n$$ lớn, tuy nhiên, đây vẫn chưa phải là chiến thuật tốt nhất. Năm 2014, Larry Carter, J-C Reyes, và Joel Rosenberg (San Diego) đã đề xuất ra hai chiến thuật mới như sau:

**Chiến thuật “sửa sai”[^4].** Ý tưởng của chiến thuật này như sau: nếu như một người nhận ra rằng có đồng đội nào đó của mình sẽ thất bại nếu tuân theo chiến thuật cơ bản của Winkler, lúc đó người này sẽ nhận ra rằng họ sẽ thất bại nếu cứng nhắc tuân theo chiến thuật gốc, vì vậy thay vì áp dụng trong đoạn từ $$1$$ đến $$t$$ chiến thuật Winkler, người này sẽ sửa sai bằng cách áp dụng chiến thuật trong đoạn từ $$t+1$$ đến $$2t$$. Và như vậy, nếu mọi người đều nhận ra không thể áp dụng chiến thuật trong đoạn $$1$$ đến $$t$$, họ sẽ sửa sai bằng cách nhảy lên một đoạn. Chiến thuật này vẫn sẽ thất bại trong trường hợp có người chơi không thể tìm thấy lỗi. Ví dụ như người A có toàn bộ $$t$$ nón đầu đều màu trắng, lúc đó A sẽ không thể nhận ra là cần phải sửa lỗi. Kiểm tra bằng máy tính, chiến thuật này thật sự tốt hơn chiến thuật Winkler, với $$(n = 4, t = 4, s = 1)$$, chiến thuật nâng xác suất thành công từ $$0.205566$$ lên $$0.210090$$.

**Chiến thuật hoán vị.** Ý tưởng cơ bản là thay vì tuân theo chiến thuật (B) tính tổng toàn bộ những nón đen đầu tiên của đồng đội thì họ sẽ tính các tổng từ các hoán vị khác nhau. Điều này buộc phải sử dụng thêm giả định là người chơi ngầm định mỗi người có thứ tự khác biệt. Sử dụng trợ giúp của máy tính, Stan Wagon cho ra kết quả với $$n = 3, t = 4$$ và hoán vị $$(342)$$, kết quả đạt được là $$263/1024 = 0.256$$, cao hơn $$1/4$$ của chiến thuật New Zealand và $$121/512 = 0.236$$ của chiến thuật Winkler. Với chiến thuật “sửa sai”, kết quả là $$0.259$$.

J-C Reyes và Joel Rosenberg tiếp tục đề xuất một chiến thuật mới đạt kết quả tốt hơn cho trường hợp $$n = 3$$. Stan Wagon cũng không giải thích được vì sao phương pháp này có thể đạt hiệu quả cao như vậy! Tuy nhiên, kiểm chứng bằng máy tính cho thấy kết quả thật sự tốt hơn. Cụ thể là xác suất với $$n = 3$$ là $$0.2617$$, cao hơn toàn bộ các chiến thuật đã được giới thiệu tính đến đây.

Phương pháp này dựa trên 3 ma trận kích thước $$8 \times 8$$ được xây dựng trước:

$$\text{Ma trận } A = \begin{pmatrix}
2 & 1 & 4 & 3 & 5 & 6 & 8 & 7 \\
1 & 3 & 2 & 5 & 4 & 7 & 6 & 8 \\
3 & 2 & 1 & 4 & 6 & 5 & 7 & 4 \\
5 & 4 & 6 & 2 & 1 & 3 & 1 & 2 \\
4 & 5 & 7 & 1 & 3 & 2 & 8 & 6 \\
7 & 6 & 5 & 8 & 2 & 1 & 4 & 3 \\
6 & 8 & 3 & 7 & 1 & 4 & 1 & 2 \\
8 & 7 & 2 & 6 & 5 & 6 & 2 & 1
\end{pmatrix}, \quad
\text{Ma trận } B = \begin{pmatrix}
2 & 1 & 3 & 5 & 4 & 6 & 7 & 8 \\
1 & 3 & 2 & 4 & 6 & 5 & 8 & 7 \\
3 & 2 & 1 & 1 & 5 & 4 & 6 & 6 \\
5 & 4 & 1 & 3 & 2 & 7 & 6 & 5 \\
4 & 5 & 6 & 2 & 1 & 3 & 7 & 7 \\
7 & 6 & 4 & 8 & 3 & 1 & 2 & 5 \\
6 & 8 & 5 & 7 & 2 & 2 & 3 & 1 \\
8 & 7 & 8 & 6 & 1 & 3 & 1 & 2
\end{pmatrix}, \quad
\text{Ma trận } C = \begin{pmatrix}
2 & 1 & 3 & 5 & 4 & 6 & 7 & 8 \\
1 & 3 & 2 & 4 & 6 & 5 & 8 & 7 \\
4 & 2 & 1 & 6 & 5 & 8 & 8 & 6 \\
4 & 5 & 4 & 2 & 1 & 7 & 6 & 7 \\
5 & 4 & 6 & 1 & 2 & 3 & 6 & 1 \\
6 & 7 & 5 & 3 & 8 & 2 & 1 & 4 \\
8 & 6 & 7 & 6 & 3 & 1 & 4 & 2 \\
7 & 8 & 4 & 5 & 2 & 4 & 2 & 1
\end{pmatrix}.$$

Chiến thuật áp dụng như sau: người A sẽ tìm nón đen nhỏ nhất của B và C, sau đó sẽ chọn giá trị ở vị trí tương ứng ở ma trận $$A$$. Ví dụ như A thấy người B có nón đầu tiên là màu đen và người C có nón đầu tiên màu đen là nón thứ 5. Khi đó, A sẽ chọn số ở vị trí $$(1, 5)$$ ở ma trận $$A$$, ứng với giá trị 5. B và C cũng làm tương tự với ma trận của mình. Chiến thuật sẽ chắc chắn sai khi có một người có nón đen đầu tiên nằm ngoài 8 vị trí đầu tiên. Lưu ý rằng các số trên dòng và cột ở các ma trận này không phải là hoán vị, nên tổng khả năng của các ma trận là $$8^{3 \cdot 64} = 10^{173}$$.

Chiến thuật Winkler với $$(n = 3, t = 3, s = 0)$$ tương ứng với chiến thuật này với ma trận $$A = B = C$$ và bằng

$$\begin{bmatrix} 1 & 3 & 2 \\ 3 & 2 & 1 \\ 2 & 1 & 3 \end{bmatrix}.$$

Để tổng kết các phương pháp, chúng tôi sử dụng lại hình ảnh tóm tắt của Stan Wagon và trình bày lại ở Hình 6.3.

![Hình 6.3: Hiệu quả của các chiến thuật dùng để giải bài toán vô hạn nón](/public/epsilon/so-02/figures/fig6-3-hieu-qua.svg)

### 3.4. Trường hợp $$n = 2$$

Toàn bộ các chiến thuật ở trước đều cố gắng tìm ra phương án tốt hơn cho $$n > 2$$, vì với $$n = 2$$, đa số đều nghĩ rằng chiến thuật đơn giản New Zealand đã cho kết quả tối ưu. Tuy nhiên, Jim Roche đã khám phá ra rằng, ngay cả trong trường hợp $$n = 2$$, các phương án tốt hơn vẫn còn có thể được phát hiện! Cụ thể, chiến thuật sau đây sẽ thành công với xác suất $$22/63 = 0.349 > 1/3$$.

A và B sẽ tuân theo 7 “mẫu” như sau: nếu A thấy 3 nón đầu tiên của B là Đen-Đen-Đen hoặc Đen-Đen-Trắng hoặc Trắng-Đen-Đen (chú ý mẫu 3-nón), A sẽ chọn 1. Nếu A thấy 3 nón đầu là Đen-Trắng-Đen hoặc Trắng-Trắng-Đen sẽ chọn 2 và nếu A thấy Trắng-Đen-Đen hoặc Trắng-Đen-Trắng sẽ chọn 3. Và B cũng làm tương tự. Chiến thuật này, Stan Wagon gọi đây là chiến thuật 3-nón[^5].

Nếu A thấy 3 nón đầu của B đều màu trắng, A biết rằng chiến thuật không sử dụng được, A sẽ sửa sai bằng cách di chuyển quan sát lên các nón từ 4 đến 6 và lại áp dụng 7 luật như trên.

Kiểm tra bằng vét cạn (Brute-force), nếu không áp dụng sửa sai, chiến thuật cho kết quả $$22/64 = 0.34375$$ và với sửa sai, kết quả là $$22/63 = 0.3492064$$. Stan Wagon đã thử nghiệm với các ma trận khác nhau cho A và B, nhưng kết quả không cao hơn.

Các mở rộng với các giá trị của $$t$$ với $$n = 2$$ và $$n = 3$$ được khảo sát bởi máy tính và kỷ lục hiện tại cho $$n = 2, t = 8$$ là $$22937/65535 = 0.3499961$$ và $$0.35$$ vẫn đang là một chặn trên cho trường hợp vô hạn nón có 2 người chơi.

Tiefenbruck, Reyes, Carter, và Rosenberg đưa ra một cách lý luận đơn giản cho kết quả $$0.35$$ như sau: bắt đầu với chiến thuật 3-nón `11213321` với xác suất $$22/64$$. Nếu A thấy 3 nón đầu tiên của B là toàn trắng hoặc toàn đen, A sẽ bỏ qua và xem xét 3 nón tiếp theo và cứ thế tiếp tục. B cũng làm tương tự. Nghĩa là họ chỉ áp dụng chiến thuật 3-nón khi thấy 3 nón có màu khác nhau, do vậy, có 60 khả năng mà tại đó ít nhất A hoặc B phải đoán (không bỏ qua). Và họ sẽ thắng lợi với xác suất 21 trong tổng số 60 trường hợp này, ít hơn 1 trường hợp so với chiến thuật 3-nón (là trường hợp 3 nón đầu tiên của cả 2 người đều màu đen). Và như vậy, xác suất chiến thắng là $$21/60 = 0.35$$.

### 3.5. Sáng tạo bất tận

Liệu chúng ta có thể nâng cao hiệu quả cho bài toán? Để giải đáp được câu hỏi này, trước tiên cần phát biểu lại bài toán một cách hệ thống. Thử xét với trường hợp $$n = 2$$:

Gọi $$P$$ là tập của tất cả các chuỗi 0 và 1; và $$\mathbb{N}$$ là tập số tự nhiên. Khi đó, một cách đội nón ở một chỉ số nào đó là một phần tử của $$P \times P$$.[^6] Một chiến thuật là một hàm $$S : P \times P \to \mathbb{N}$$, không quan tâm nếu hàm này có khả dựng hay không (hay dễ hiểu hơn là không quan tâm đến sự phức tạp của hàm này). Và như vậy với lý thuyết tập hợp dựa trên tiên đề chọn[^7], tồn tại một chiến thuật mà nếu người chơi sử dụng họ sẽ đưa tập con của $$P \times P$$ về chiến thắng với độ đo ngoài bằng 1. Điều này có nghĩa là luôn tồn tại chiến thuật mà người chơi không thua! Hoặc, quay lại những nghi ngờ kinh điển của Toán học về tiên đề chọn với những tranh cãi cũng vô tận như chính bản thân của vấn đề!

Như vậy, mặc dù tồn tại chiến thuật luôn chiến thắng (Lưu ý: tiên đề chọn được sử dụng), với trường hợp $$n = 2$$, chiến thuật tốt nhất được ghi nhận hiện tại vẫn chỉ là $$35\%$$ và với $$n > 2$$, kết quả hãy còn thấp hơn rất nhiều. Điều này có nghĩa là bài toán vẫn còn được để mở và mong chờ các đóng góp từ những người yêu toán học.

## 4. Lời kết

Như vậy là với 2 chuyên mục đầu tiên về toán học giải trí đăng tải ở 2 số đầu tiên của Epsilon, chúng tôi đã giới thiệu tương đối trọn vẹn “50 năm những bài toán đội nón”. Thông qua những bài toán này, chúng tôi hi vọng đã mang đến cho độc giả không chỉ là những bài toán đố thuần túy mà còn từ đó cho thấy giá trị và vẻ đẹp của toán học tiềm ẩn ở mọi nơi.

Để tiện tra cứu, độc giả có thể truy tìm lại nguồn gốc của từng bài thông qua những tài liệu sau:

- **Phần 1:** chúng tôi sử dụng chủ yếu tài liệu ở [1] và [2]. Phần bài toán đội nón số 6, “người dẫn trò xảo quyệt” khá hiếm gặp. Bài toán theo ghi nhận của chúng tôi xuất hiện một cách chính thức tại Việt Nam vào năm 2007, trong khóa học của giáo sư Michel Waldschmidt, khoa Toán đại học Pierre et Marie Curie, Paris. Ông đã đến trường Đại học Khoa học Tự nhiên TP.HCM trong dịp này và giảng cho sinh viên và học sinh phổ thông Năng Khiếu các bài giảng rất thú vị.
- **Phần 2:** Chúng tôi sử dụng chủ yếu từ [3] và tham khảo Blog của Tanya Khovanova.
- **Phần 3:** Bạn đọc có thể xem thêm ở [4] và đặc biệt là ở [5] (trang gốc của tác giả Stan Wagon).

## Tài liệu tham khảo

1. E. Brown and J. Tanton, “A dozen hat problems,” *Archives of Psychology*, vol. 16, no. 4, pp. 22–25, 2009.
2. A. Zorn, “Colored hats and logic puzzles,” *Berkeley Math Circle*, 2013.
3. T. Khovanova, “A line of sages,” *The Mathematical Intelligencer*, 2014.
4. C. S. Hardin and A. D. Taylor, “An introduction to infinite hat problems,” *The Mathematical Intelligencer*, vol. 30, pp. 20–25, 2008.
5. S. Wagon, “Problem of the week 1179,” 2014.

---

[^1]: Phép sánh khác (thuật ngữ tiếng Anh là “Exclusive OR”, hay còn gọi là phép OR có loại trừ, và cũng còn gọi là tổng NIM), ký hiệu là $$\oplus$$, thực hiện “cộng” 2 chuỗi nhị phân bằng cách so sánh các bit từ phải sang trái. Ứng với mỗi cặp bit sẽ cho kết quả là 1 nếu 2 bit này khác nhau và kết quả là 0 nếu 2 bit này giống nhau. Ví dụ: $$0110010 \oplus 1010111 = 1100101$$.
[^2]: Mã Hamming được đặt theo tên của nhà toán học người Mỹ, Richard Wesley Hamming (1915–1998).
[^3]: Hoán vị chẵn (even permutation) là một hoán vị có số lượng nghịch thế (inversion), tức số cặp mà ở đó số lớn xuất hiện trước số nhỏ, là chẵn. Ví dụ `[1 3 4 2]` có 2 nghịch thế là `(3, 2)` và `(4, 2)` nên là hoán vị chẵn.
[^4]: Thuật ngữ gốc là The “reset” strategy, ở đây chúng tôi gọi là “sửa sai” dựa trên ý tưởng của chiến thuật.
[^5]: Với 0 là đen và 1 là trắng, chiến thuật 3-nón tóm tắt như sau: `(0, 0, 0) -> 1`, `(0, 0, 1) -> 1`, `(0, 1, 0) -> 2`, `(0, 1, 1) -> 1`, `(1, 0, 0) -> 3`, `(1, 0, 1) -> 3`, `(1, 1, 0) -> 2`, hay gọi ngắn gọn là `11213321`, ứng với chỉ số cho bộ 8 giá trị khác nhau sinh ra từ 3 nón.
[^6]: Kết quả này được chứng minh bởi Freiling với tên gọi định lý C. Freiling.
[^7]: Tiên đề chọn, hay còn gọi là tiên đề Zermelo–Fraenkel được đưa ra bởi Zermelo vào năm 1904, là tiên đề khẳng định rằng với mỗi họ tập hợp tùy ý không rỗng và đôi một không giao nhau luôn tồn tại một tập hợp mà mỗi phần tử của nó là phần tử của một tập hợp trong họ tập hợp kia và phần tử đó là duy nhất. Một cách phát biểu khác của tiên đề chọn là: “Với một họ $$X$$ bất kỳ các tập hợp không rỗng, luôn tồn tại một hàm chọn $$f$$ định nghĩa trên $$X$$”. Đây chính là cơ sở của chứng minh cho bài toán vô hạn nón bằng cách áp dụng hàm chọn cho $$S$$.
