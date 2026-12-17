---
layout: epsilon_article
issue_slug: "so-08"
slug: "08-cac-bai-toan-doan-bai"
section: "Toán học giải trí"
title: "Các bài toán đoán bài"
author: "Đặng Nguyễn Đức Tiến"
pages: "55–60"
year: 2016
lang: vi
permalink: /epsilon/so-08/cac-bai-toan-doan-bai/
---

*Đặng Nguyễn Đức Tiến (Đại học Trento, Italy)*

Sân khấu bừng sáng trong tiếng hò reo vang dội, nhà ảo thuật xuất hiện và mời khán giả chọn ngẫu nhiên 5 lá bài từ bộ bài tây. Khán giả chọn kín đáo 5 lá rồi giao cho người trợ lý; người trợ lý đưa lại 4 lá cho nhà ảo thuật, chẳng hạn: bảy bích, đầm cơ, tám chuồng và ba rô. Chỉ còn duy nhất một lá trên tay người trợ lý, và nhà ảo thuật đọc đúng ngay đó là lá già bích!

## 1. Năm lá bài của Fitch Cheney

Tiếp nối các số trước, chuyên mục toán học giải trí kỳ này giới thiệu loạt bài toán đoán bài, mở đầu bằng bài toán kinh điển **Năm lá bài của Fitch Cheney**. Bài toán lần đầu được in trong cuốn *Math Miracle* của Wallace Lee (1950), ghi nhận tác giả sáng tạo trò ảo thuật từ thập niên 1920 là William Fitch Cheney (1894–1974). Ta có thể phát biểu bài toán dưới dạng toán đố như sau:

> Hai người $$A$$ và $$B$$ chơi một trò chơi: $$A$$ nhận ngẫu nhiên 5 lá bài từ bộ bài chuẩn 52 lá ($$B$$ không biết). Sau khi xem, $$A$$ giữ lại 1 lá tùy ý và đưa lần lượt 4 lá còn lại cho quản trò để xếp vào các vị trí đánh số từ 1 đến 4. $$B$$ nhìn vào 4 lá bài đó và phải đoán đúng lá bài còn lại thì thắng. Tìm chiến thuật để $$A$$ và $$B$$ luôn thắng.

Thoạt nhìn điều này có vẻ bất khả thi, vì 4 lá bài chỉ có $$4! = 24$$ hoán vị khác nhau trong khi bộ bài có tới 52 lá. Tuy nhiên, chiến thuật sau đây luôn thành công:

- Trong 5 lá bài luôn có ít nhất 2 lá đồng chất (cơ, rô, chuồng hoặc bích). Gọi 2 lá này là $$M$$ và $$N$$.
- Mỗi chất có 13 lá xếp theo vòng tròn (từ Át, 2, ..., 10, Bồi, Đầm, Già rồi quay lại Át). Do đó, luôn tồn tại một chiều "đếm tới" từ một lá sang lá kia sao cho khoảng cách tối đa là $$6$$ (và tối thiểu là $$1$$). Chẳng hạn, nếu hai lá là $$7$$ và Bồi thì từ $$7$$ đếm tới Bồi cách $$4$$ bước ($$8, 9, 10$$, Bồi); nếu là Bồi và $$3$$ thì từ Bồi đếm tới $$3$$ cách $$5$$ bước (Đầm, Già, Át, $$2, 3$$). Không mất tính tổng quát, chọn $$M$$ là lá đầu và $$N$$ là lá đếm tới.
- $$A$$ giữ lại lá $$N$$ và đặt lá $$M$$ ở vị trí số 1. Ba lá còn lại (tất cả 52 lá bài đều có thứ tự lớn nhỏ quy ước sẵn, ví dụ chất cơ > rô > chuồng > bích, cùng chất theo giá trị) có $$3! = 6$$ hoán vị khác nhau, tương ứng mã hóa cho khoảng cách từ $$1$$ đến $$6$$ giữa $$M$$ và $$N$$.
- Nhờ lá $$M$$ ở vị trí 1, $$B$$ biết được chất của $$N$$; nhờ hoán vị của 3 lá ở vị trí 2, 3, 4, $$B$$ biết được khoảng cách từ $$M$$ đến $$N$$ và suy ra chính xác lá $$N$$.

### Mở rộng bài toán

Ta có thể làm tốt hơn cho bộ bài lớn hơn 52 lá không? Hãy xem 4 lá bài sắp theo thứ tự là một thông điệp: có $$52 \times 51 \times 50 \times 49$$ thông điệp khác nhau, trong khi số tập 5 lá cần đoán là $$\binom{52}{5} = \frac{52 \times 51 \times 50 \times 49 \times 48}{5!}$$. Lượng thông điệp nhiều gấp $$\frac{5!}{48} = 2{,}5$$ lần số trường hợp. Thực tế, với 4 lá bài được đưa ra, ta có thể giải quyết bài toán cho bộ bài lên tới **124 lá** (bài tập dành cho độc giả; gợi ý: dùng số dư khi chia cho 5).

Tổng quát hóa: Cho $$m$$ lá bài lấy từ bộ bài $$n$$ lá, ta có thể giữ lại 1 lá và dùng $$m - 1$$ lá có thứ tự để xác định lá còn lại khi và chỉ khi:

$$n \le m! + m - 1.$$

Mở rộng hơn nữa, với bộ ba $$(n, m, k)$$ thỏa $$n > m > k$$, lấy $$m$$ lá từ bộ bài $$n$$ lá, có thể giữ lại $$m - k$$ lá và sắp xếp $$k$$ lá để xác định các lá còn lại khi và chỉ khi:

$$\binom{n}{m} \le n(n-1)(n-2)\cdots(n-k+1).$$

Bài toán 5 lá bài kinh điển tương ứng với bộ $$(52, 5, 4)$$. Ý tưởng chứng minh dựa trên lý thuyết đồ thị: xét đồ thị hai phía $$G$$ với một bên $$S$$ là tất cả các tập $$m$$ lá từ $$n$$ lá và bên kia $$T$$ là tất cả các bộ sắp thứ tự $$k$$ lá. Một chiến thuật thành công tương ứng với một cặp ghép bão hòa $$S$$ trên $$G$$, và có thể phân tích qua định lý König–Egerváry (hay định lý Hall).

## 2. Bài toán 55 lá bài

Trong loạt 3 bài toán tiếp theo, tác giả giới thiệu các bài toán từ Stan Wagon (số 922, 1219 và 1223). Trước hết là bài toán số 922 (Stan Wagon giới thiệu năm 2000, bắt nguồn từ bài toán của Sharygin):

> Có 55 lá bài ghi các số phân biệt từ 1 đến 55, đặt úp ngẫu nhiên thành một vòng tròn. Mỗi bước được lật xem một lá bài. Tìm chiến thuật lật ít lá nhất sao cho chắc chắn tìm được 1 lá có giá trị lớn hơn cả hai lá kề bên trái và bên phải của nó.

**Đáp án:** Trong tình huống xấu nhất, cần tối đa **10 lần** mở bài.

**Lời giải:**

- Gọi $$f(x)$$ là giá trị lá bài ở vị trí $$x$$. Xét bộ 3 vị trí $$(m, n, k)$$ theo thứ tự vòng tròn sao cho $$f(m) < f(n)$$ và $$f(n) > f(k)$$. Ta gọi bộ 3 như vậy có tính chất $$S$$.
- Nếu $$\lvert n - m \rvert > 1$$ (tức $$m$$ và $$n$$ chưa kề nhau), chọn một lá $$t$$ nằm giữa $$m$$ và $$n$$:
  - Nếu $$f(t) > f(n)$$, bộ 3 $$(m, t, n)$$ có tính chất $$S$$.
  - Nếu $$f(t) < f(n)$$, bộ 3 $$(t, n, k)$$ có tính chất $$S$$.
  Trong cả hai trường hợp, bộ 3 mới có các lá nằm gần nhau hơn. Lặp lại quá trình này sẽ thu được 3 lá liên tiếp thỏa tính chất $$S$$.
- Ký hiệu trạng thái khoảng cách giữa các lá trong bộ 3 là $$\{n - m - 1,\; k - n - 1\}$$ (số lá bài nằm giữa chúng). Mục tiêu là đưa về trạng thái $$\{0, 0\}$$.
- Xét trường hợp xấu nhất khi lần ngược từ trạng thái đích $$\{0, 0\}$$:
  - Trước $$\{0, 0\}$$ là $$\{0, 1\}$$.
  - Trước $$\{0, 1\}$$ là $$\{1, 2\}$$ (do đối xứng trái–phải, $$\{1, 2\}$$ và $$\{2, 1\}$$ như nhau).
  - Tiếp tục lần ngược theo quy luật:

$$\{0, 0\} \leftarrow \{0, 1\} \leftarrow \{1, 2\} \leftarrow \{2, 4\} \leftarrow \{4, 7\} \leftarrow \{7, 12\} \leftarrow \{12, 20\}.$$

- Với vòng tròn 55 lá, ta chọn mở 3 lá đầu tiên $$a, b, c$$ sao cho giữa $$a$$ và $$b$$ có 12 lá, giữa $$b$$ và $$c$$ có 20 lá (khi đó giữa $$c$$ và $$a$$ có $$55 - 3 - 12 - 20 = 20$$ lá).
  - Nếu $$f(a)$$ hoặc $$f(b)$$ lớn nhất trong 3 lá, ta có ngay bộ 3 với khoảng cách $$\{12, 20\}$$, và chỉ cần mở thêm tối đa 6 lá nữa để đưa về $$\{0, 0\}$$ (tổng cộng 9 lần mở).
  - Nếu $$f(c)$$ lớn nhất, ta có trạng thái $$\{20, 20\}$$; mở thêm 1 lá chia đôi khoảng cách 20 thành $$12$$ và $$7$$ sẽ đưa về $$\{12, 20\}$$ (hoặc tốt hơn), nên cần tối đa 7 lần mở thêm (tổng cộng $$3 + 7 = 10$$ lần mở).

Như vậy, trong trường hợp xấu nhất cần tối đa 10 lần lật bài. Tổng quát, số lá bài tối đa mà với $$n$$ lần lật ta chắc chắn tìm được cực đại địa phương chính là số Fibonacci tương ứng.

## 3. Bài toán 1219 (Bài toán chu trình hoán vị)

Bài toán này được Stan Wagon phát biểu ban đầu dưới dạng bài toán cai ngục và tù nhân; ở đây phát biểu lại dưới dạng trò chơi đoán bài:

> $$A$$ và $$B$$ chờ trong phòng riêng. Trước tiên $$A$$ ra xem bộ bài chuẩn 52 lá xếp ngửa thành một hàng. $$A$$ có quyền chọn tối đa 2 lá bài bất kỳ để đổi chỗ cho nhau (hoặc giữ nguyên). Sau đó toàn bộ bài được lật úp giữ nguyên vị trí, và $$B$$ được mời ra. Quản trò nêu tên một lá bài $$T$$ tùy ý; $$B$$ được lật tối đa 26 lá để tìm lá $$T$$. Trong lúc chơi $$A$$ và $$B$$ không được giao tiếp. Hãy tìm chiến thuật để $$A$$ và $$B$$ luôn thắng.

**Chiến thuật dựa trên chu trình:**

- Trước khi chơi, $$A$$ và $$B$$ quy ước đánh số cố định các lá bài từ $$1$$ đến $$52$$ và đánh số các vị trí trên bàn từ $$1$$ đến $$52$$.
- Khi cần tìm lá $$T$$, $$B$$ bắt đầu lật lá ở vị trí $$T$$. Nếu đúng là lá $$T$$ thì dừng; nếu thấy lá có số $$f(T) \neq T$$, $$B$$ lật tiếp vị trí $$f(T)$$, rồi vị trí $$f(f(T))$$, cứ thế cho đến khi gặp lá $$T$$.
- Dãy các vị trí $$x \to f(x) \to f(f(x)) \to \cdots \to x$$ tạo thành một **chu trình** của hoán vị. Vì toàn bộ chỉ có 52 lá nên tồn tại **nhiều nhất một** chu trình có độ dài lớn hơn $$\frac{52}{2} = 26$$.
- Khi xem bài ngửa, $$A$$ tìm xem có chu trình nào độ dài $$N > 26$$ hay không. Nếu không có, $$A$$ không cần đổi chỗ lá nào và $$B$$ chắc chắn tìm thấy $$T$$ trong tối đa 26 bước. Nếu có chu trình $$1 \to 2 \to 3 \to \cdots \to N \to 1$$ với $$N > 26$$, $$A$$ chỉ cần đổi chỗ lá ở vị trí $$26$$ và vị trí $$N$$. Khi đó chu trình độ dài $$N$$ tách làm hai chu trình có độ dài $$26$$ và $$N - 26 \le 26$$:

$$(1 \to 2 \to \cdots \to 26 \to 1) \quad \text{và} \quad (27 \to 28 \to \cdots \to N \to 27).$$

Do mọi chu trình lúc này đều có độ dài không quá 26, $$B$$ luôn thắng.

**Bài tập cho độc giả:** Với chiến thuật trên, kỳ vọng số lần lật bài $$E(52)$$ để tìm một lá $$T$$ ngẫu nhiên là bao nhiêu? Và với $$n$$ lá bài tổng quát thì $$E(n)$$ bằng bao nhiêu? (Ví dụ: $$E(2) = 1$$, $$E(3) = \frac{11}{9}$$.)

## 4. Bài toán 1223 (Chiến thuật *double-door*)

Phát triển từ bài toán trên, xét trường hợp chỉ có 5 lá bài và $$B$$ chỉ được lật **đúng 1 lá**:

> Bộ bài có 5 lá đánh số từ 1 đến 5 xếp ngửa thành một hàng. $$A$$ được đổi chỗ tối đa 2 lá bất kỳ. Sau đó bài được lật úp, quản trò chọn ngẫu nhiên một số $$T \in \{1, 2, 3, 4, 5\}$$ và $$B$$ chỉ được lật **1 lá duy nhất** để tìm lá $$T$$. Tìm chiến thuật tối ưu cho $$A$$ và $$B$$ để tối đa hóa xác suất thắng.

- Nếu $$B$$ chọn ngẫu nhiên không cần $$A$$, xác suất thắng là $$\frac{1}{5} = 20\%$$.
- Nếu $$A$$ luôn đưa lá $$1$$ về vị trí $$1$$ và $$B$$ mở vị trí $$1$$ khi $$T=1$$ (còn lại mở ngẫu nhiên), xác suất thắng là $$\frac{2}{5} = 40\%$$.
- Nếu dùng chiến thuật theo đúng vị trí (ký hiệu `(12345)`, tức khi nghe $$T$$ thì $$B$$ mở vị trí $$T$$): $$A$$ tìm một cặp bị hoán vị sai chỗ để đổi lại cho đúng (nếu có); nếu không có cặp nào như vậy mà có chu trình độ dài $$k \ge 3$$, $$A$$ cắt tách 1 lá về đúng vị trí để còn chu trình độ dài $$k-1$$. Với cách này có $$284$$ trường hợp thắng trên tổng số $$5 \cdot 5! = 600$$ khả năng, đạt xác suất $$\frac{284}{600} = 47\frac{1}{3}\%$$.

Stan Wagon đưa ra công thức số trường hợp thắng $$f(n)$$ cho chiến thuật `(12...n)` với $$n$$ lá là:

$$f(n) = 2 \cdot n! - 1 + T(n),$$

trong đó $$T(n)$$ là số hoán vị của $$n$$ phần tử có tồn tại ít nhất một cặp bị hoán đổi vị trí (các giá trị đầu của $$T(n)$$ là $$0, 1, 3, 9, 45, 285, 1995$$; với $$n = 5$$ ta có $$f(5) = 2 \cdot 120 - 1 + 45 = 284$$).

Tuy nhiên, kết quả bất ngờ là chiến thuật `(11345)` — được Stan Wagon gọi là **double-door** (*cửa đôi*) — còn tốt hơn và là chiến thuật tối ưu! Cụ thể, khi quản trò gọi $$T$$, $$B$$ lật vị trí $$T$$ như bình thường, **trừ trường hợp $$T = 2$$ thì $$B$$ lại lật vị trí 1**. Tổng số trường hợp thành công tăng lên $$286$$ trên $$600$$, tức đạt xác suất $$\frac{286}{600} = 47\frac{2}{3}\%$$ (cao hơn $$\frac{1}{3}\%$$ so với `(12345)`).

Một câu hỏi mở vẫn chưa có lời giải tổng quát là chiến thuật tối ưu cho $$n = 52$$ lá là gì; hiện tại bằng tính toán kết hợp lý thuyết, Stan Wagon mới xác định được chiến thuật tối ưu cho $$n$$ từ $$1$$ đến $$10$$.

## Tài liệu tham khảo

1. Các bài toán của Stan Wagon tại [http://mathforum.org/wagon/](http://mathforum.org/wagon/).
2. Kleber, M., *The Best Card Trick*, Mathematical Intelligencer, 24 (2002).
3. Simonson, S. and Holm, T., *Using a Card Trick to Teach Discrete Mathematics*, PRIMUS, 13 (2003), 248–269.
