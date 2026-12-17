---
layout: epsilon_article
issue_slug: "so-15"
slug: "06-bai-toan-doi-non-phan-3"
section: "Toán học giải trí"
title: "Bài toán đội nón - Phần 3"
author: "Đặng Nguyễn Đức Tiến"
pages: "45–47"
year: 2019
lang: vi
permalink: /epsilon/so-15/bai-toan-doi-non-phan-3/
---

*Đặng Nguyễn Đức Tiến (Bergen, Na Uy)*

## Giới thiệu

Ở những số Epsilon đầu tiên (Epsilon 1 và 2), chúng tôi đã giới thiệu với bạn đọc hàng loạt bài toán đội nón khác nhau. Cho đến thời điểm hiện nay, người viết đã sưu tập được hơn 100 biến thể khác nhau của bài toán này, và có lẽ giới toán học vẫn chưa bao giờ thôi yêu mến thể loại bài toán này. Trong số Epsilon 15 này, chúng tôi giới thiệu một phiên bản mới của bài toán - Bài toán đội nón 2019, vẫn từ nguồn quen thuộc: nhà toán học Stan Wagon ở đại học Macalester.

## Bài toán

**(Bài toán đội nón 2019).** *Có rất nhiều chiếc nón có màu sắc khác nhau được đội trên đầu các người chơi, mỗi người được đội một nón và màu nón 2 người bất kỳ có thể trùng nhau. Mỗi người không biết màu nón của mình nhưng lại thấy được màu nón của mọi người khác. Khi người dẫn trò yêu cầu, tất cả bọn họ phải đoán màu nón của mình. Người chơi (toàn bộ) sẽ thắng nếu họ đoán cùng một màu, và ít nhất một người đoán đúng màu của mình. Ngược lại họ sẽ thua. Khác biệt với những bài toán đội nón trước, ngoài việc đội nón ra, ban tổ chức còn cung cấp một chiếc máy sinh ra một số nguyên ngẫu nhiên. Toàn bộ người chơi có thể thấy con số được tạo ra từ máy trước khi đoán màu nón, và họ trước khi được đội nón có quyền chọn phạm vi sinh ra số ngẫu nhiên này (ví dụ từ 1 tới 100).*

*Trong lúc chơi, người chơi không được có bất cứ trao đổi gì với nhau, nhưng họ được thảo luận chiến thuật trước khi chơi. Hãy tìm chiến thuật sao cho khả năng chiến thắng của họ là cao nhất.*

*Ví dụ một chiến thuật có thể như sau: giả sử chỉ có 2 màu nón (đỏ và xanh), 2 người chơi thì nếu máy sinh ra số chẵn, họ chọn màu đỏ, nếu máy sinh ra số lẻ, họ sẽ chọn màu xanh.*

a) *Hãy tìm chiến thuật sao cho khả năng thắng trong trường hợp có 2 màu nón, 2 người chơi là cao hơn 50%*

b) *Giả sử có 100 người chơi, và có 100 màu nón khác nhau. Nếu người chơi chọn khoảng sinh ngẫu nhiên từ 1 đến 100 và máy sinh ra số nào thì tất cả bọn họ sẽ hô màu ứng với số đó thì khi đó xác suất thắng của họ là 1%. Liệu có thể thắng với khả năng cao hơn?*

## Lời giải và bình luận

Bài toán này được lấy từ nguồn (Seacrest and Seacrest, *The prisoner shouting puzzle and variations*, Amer. Math. Monthly, 126 (April 2019), 291-305), kết hợp với các lời giải do Stan Wagon thu thập trên nhóm toán học giải trí của ông.

### Lời giải cho phần 1

Chiến thuật quen thuộc (mời bạn đọc xem lại nhóm bài toán này ở Epsilon 1 và 2) là "Cùng chọn màu đỏ", "Cùng chọn màu xanh", hoặc "Chọn màu mà mình nhìn thấy".

Rõ ràng trong 2 trường hợp đầu, họ luôn thỏa mãn điều kiện 1: đoán cùng màu nón với nhau, nhưng có thể màu họ đón không phải màu nón họ đội. Với trường hợp cuối (chọn màu mà mình nhìn thấy), thì chắc chắn họ sẽ thỏa điều kiện 2: có ít nhất 1 người đội đúng màu nón họ đội, nhưng lại có thể không thỏa điều kiện 1 vì họ có thể đoán 2 màu khác nhau. Như vậy, nếu giữ nguyên một cách chọn, khả năng thắng chỉ là $$1/2$$ hay 50%.

Chúng ta cũng thấy rằng chỉ có 4 khả năng với 2 nón: đỏ/đỏ, xanh/xanh, đỏ/xanh và xanh/đỏ. Dù khả năng nào xảy ra, thì 2 trên 3 chiến thuật nêu trên cũng đều giúp 2 người chơi chiến thắng với khả năng $$2/3$$ (cao hơn $$1/2$$). Do vậy họ có thể đưa ra chiến thuật đánh số cho các cách chọn trên 1: "Cùng chọn màu đỏ", 2: "Cùng chọn màu xanh", và 3: "Chọn màu mà mình nhìn thấy" và sau đó sẽ dùng máy sinh số ngẫu nhiên trong 1, 2, 3 để quyết định.

Chiến thuật với khả năng thắng $$2/3$$ này là tối ưu và phần chứng minh xin phép được xem như là bài tập đối với bạn đọc.

### Lời giải cho phần 2

Với trường hợp tổng quát với $$n$$ người chơi và $$h$$ màu nón, ta cũng có thể áp dụng cách làm ở phần 1.

Xét các màu là $$c(1), c(2), \dots, c(h)$$, ta có 2 "hệ" chiến lược như sau:

- Hệ các chiến lược chọn màu cố định $$F(i)$$ với $$1 \leqslant i \leqslant h$$: bất kể thấy nón màu gì, tất cả đều cùng chọn màu $$c(i)$$. Chiến lược này đảm bảo rằng tất cả các người chơi đều chọn cùng một màu.
- Hệ các chiến lược chọn màu nón của mình dựa trên những gì nhìn thấy: ta gọi các chiến lược này là $$S(j)$$, với $$1 \leqslant j \leqslant n - 1$$. Chiến lược $$S(j)$$ là: tưởng tượng xếp hàng mọi người theo màu nón tăng dần và hét màu mũ lên người thứ $$j$$ trong hàng đó.

Hãy xét hệ chọn màu cố định: Giả sử có $$k$$ ($$k \leqslant h$$) màu nón khác nhau trong một lần chơi. Khi đó chiến lược $$F(i)$$ với $$i$$ là một trong $$k$$ màu sẽ chắc chắn là chiến thuật thành công, và tất cả các chiến thuật khác sẽ thất bại. Vậy trong số $$h$$ chiến thuật hệ cố định, có $$k$$ chiến thuật thành công.

Với hệ chọn màu dựa trên màu nón nhìn thấy: giả sử toàn bộ $$n$$ người chơi đều xếp hàng theo màu nón tăng dần, ta tạm gọi hàng này là hàng "đầy đủ". Với bất kỳ một người chơi $$p$$ nào đó, đối với họ $$n - 1$$ người còn lại sẽ là một hàng có được từ hàng "đầy đủ" khi xóa đi phần tử thứ $$p$$. Thử xét chiến thuật $$S(j)$$, khi người $$p$$ chọn người thứ $$j$$ trong hàng, người này sẽ ứng với hoặc người $$j$$, hoặc thứ $$j + 1$$ so với hàng đầy đủ, tùy thuộc vào giá trị của $$p$$. Như vậy, chiến thuật $$S(j)$$ chỉ thành công khi và chỉ khi $$j$$ và $$j + 1$$ đội nón cùng màu với nhau. Bởi vì có $$k$$ màu nón nên có $$k - 1$$ vị trí trên hàng đầy đủ có 2 người liên tục khác màu nón với nhau, hay nói cách khác, trong số $$n - 1$$ chiến thuật $$S(j)$$ thì $$k - 1$$ sẽ thất bại, và sẽ có $$n - k$$ thành công.

Kết hợp 2 hệ chiến thuật lại với nhau, ta có $$k + (n - k) = n$$ chiến thuật có khả năng thành công trên tổng số $$h + n - 1$$ chiến thuật. Do vậy, tương tự như phần 1, với bất kể cách thức đội như thế nào, nếu người chơi chọn ngẫu nhiên cùng một chiến thuật để chơi thì khả năng thắng của họ là $$n/(h + n - 1)$$.

Với trường hợp cụ thể 100 màu nón, 100 người chơi, ta có khả năng chiến thắng là $$100/199$$, hơn 50.25%. Một kết quả cao vượt trội so với ước lượng sơ lược ban đầu.
