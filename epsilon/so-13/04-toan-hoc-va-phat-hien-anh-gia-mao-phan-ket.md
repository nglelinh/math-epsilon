---
layout: epsilon_article
issue_slug: "so-13"
slug: "04-toan-hoc-va-phat-hien-anh-gia-mao-phan-ket"
section: "Toán ứng dụng"
title: "Toán học và Phát hiện ảnh giả mạo — Phần kết"
author: "Đặng Nguyễn Đức Tiến"
pages: "26–36"
year: 2017
lang: vi
permalink: /epsilon/so-13/toan-hoc-va-phat-hien-anh-gia-mao-phan-ket/
---

*Đặng Nguyễn Đức Tiến (DCU, Ireland)*

## Giới thiệu

Ở Epsilon 12, chúng tôi đã giới thiệu với bạn đọc phần đầu của bài viết về toán học và phát hiện ảnh giả mạo thông qua một phóng sự ảo. Trong phần tiếp theo này, chúng tôi sẽ giới thiệu với bạn đọc ba kỹ thuật dựa trên toán học để phát hiện ảnh chỉnh sửa.

## Vân tay của ảnh

Kỹ thuật đầu tiên mà chúng tôi giới thiệu với bạn đọc ở đây, gọi là kỹ thuật lấy vân tay của ảnh. Như chúng ta vẫn biết đối với con người thì xác suất để hai người có dấu vân tay giống hệt nhau là cực thấp, gần như không xảy ra. Và đối với máy ảnh cũng vậy, máy ảnh cũng có ... vân tay! Hình 1 mô tả lại một quá trình tạo ra một bức ảnh số từ máy ảnh hay điện thoại và tất cả các bước trong quá trình này như chúng tôi đã nói ở bài trước, đều để lại những dấu vết nhất định trên ảnh. Trong số đó, cảm biến của ảnh để lại dấu vết rõ rệt và dễ khai thác nhất. Toàn bộ quá trình làm ra cảm biến, dù là bởi nhà sản xuất tốt nhất, đều để lại những "tì vết" nhất định ở sản phẩm, và những lỗi cực nhỏ này tạo ra nhiễu khi máy cảm ứng và ghi nhận ánh sáng. Chính những mẫu nhiễu này, tạo nên "vân tay" của một máy ảnh!

![Hình 1: Quá trình tạo ra một bức ảnh bởi một máy ảnh kỹ thuật số](/public/epsilon/so-13/figures/fig04-1.svg)

Nhiễu cảm biến đặc sắc ở chỗ, nó khác nhau không chỉ từ hãng này với hãng khác (ví dụ Canon với Nikon) hay dòng máy này với dòng máy khác (ví dụ iPhone 6 với iPhone 7), mà còn khác nhau từ máy ảnh này với máy ảnh khác (ví dụ hai máy Nikon D700 sẽ có nhiễu khác nhau). Chính điều này đã làm cho nhiễu được xem như là vân tay của một máy ảnh. Và như vậy, khi xác định được mẫu nhiễu của một máy ảnh, đem ra so khớp với mẫu nhiễu từ một bức ảnh, ta có thể xác định được bức ảnh này có phải được chụp từ máy ảnh đang xem xét hay không mà không cần bất cứ một thông tin nào khác từ Exif (để biết Exif là gì, có thể xem lại ở bài trước). Điều này rất quan trọng, để có thể giúp nhiếp ảnh gia giữ được bản quyền của mình, và cũng giúp cho điều tra viên xác định nguồn gốc của máy ảnh.

Để xác định được mẫu nhiễu của máy ảnh, trước tiên ta cùng xem xét lại quá trình tạo ảnh ở Hình 1. Quá trình này được xấp xỉ (và đơn giản hoá) lại một cách toán học như sau:

$$I(x, y) = I^0(x, y) + I^0(x, y)K(x, y) + N(x, y) \qquad (1)$$

Trong đó $$I$$ là ảnh gốc mà chúng ta nhận được, $$I^0$$ là ảnh lý tưởng mà nếu như không có nhiễu, chúng ta giả định sẽ nhận được ảnh đúng như vậy, $$K$$ là nhiễu của cảm biến, $$N$$ là nhiễu do các yếu tố khác, và $$(x, y)$$ là vị trí của điểm ảnh.

Trong $$(1)$$, chúng ta có $$N$$ khác nhau từ ảnh này sang ảnh khác, còn $$K$$ giống nhau (chỉ khác nhau giữa các máy ảnh) và đó chính là giá trị mà chúng ta cần tìm. $$I^0 K$$ được gọi là PRNU, viết tắt của *photo-response non-uniformity noise*.

Câu hỏi đặt ra là chúng ta chỉ có thông tin duy nhất là các ảnh $$I$$ có được từ máy ảnh, làm sao để tìm ra $$K$$?

Để làm được việc này, Jessica Fridrich, trong [1], đã đề xuất một phương pháp rất đơn giản nhưng hiệu quả với hai bước như sau:

**Bước 1.** Khử nhiễu cho ảnh, tức là với một ảnh $$I_k$$, tìm cách tính $$\hat{I}_k$$ với mục đích là $$\hat{I}_k$$ gần $$I_k^0$$ nhất. Khử nhiễu có thể áp dụng lọc tần số, hoặc các biến đổi khác, trong đó biến đổi Wiener là phương pháp được tác giả đề xuất. Sau đó tính sai biệt giữa $$I$$ và $$\hat{I}_k$$:

$$W_k(x, y) = I_k(x, y) - \hat{I}_k(x, y) \approx I_k(x, y)K(x, y) + N_k(x, y) \qquad (2)$$

**Bước 2.** Xấp xỉ $$K$$ từ các $$W_k$$ đơn giản hơn từ $$I_k$$ do trong $$(2)$$ không còn chứa nội dung của $$I_k$$ nữa. Từ $$(2)$$, ta có thể viết lại:

$$\frac{W_k(x, y)}{I_k(x, y)} = K(x, y) + \frac{N_k(x, y)}{I_k(x, y)} \qquad (3)$$

Và từ $$n$$ ảnh có được từ cùng máy ảnh ta có thể xấp xỉ $$K$$ bởi công thức sau:

$$K(x, y) \approx \frac{\sum_{k=1}^n W_k(x, y) I_k(x, y)}{\sum_{k=1}^n I_k^2(x, y)} \qquad (4)$$

Sau khi tính được $$K$$ từ một máy ảnh, từ một ảnh $$I_t$$ bất kỳ, ta có thể xác định liệu $$I_t$$ có phải được chụp bởi máy ảnh có nhiễu $$K$$ hay không nếu độ tương quan của ảnh này và $$K$$ đủ lớn. Độ tương quan $$\rho_t$$ giữa một ảnh $$I_t$$ và $$K$$ được tính như sau:

$$\rho_t = (I_t K) \otimes W_t \qquad (5)$$

với $$\otimes$$ là độ tương quan giữa 2 ma trận 2 chiều và được tính bởi công thức:

$$A \otimes B = \frac{\sum_m \sum_n (A_{mn} - \bar{A})(B_{mn} - \bar{B})}{\sqrt{\left(\sum_m \sum_n (A_{mn} - \bar{A})^2\right)\left(\sum_m \sum_n (B_{mn} - \bar{B})^2\right)}} \qquad (6)$$

với $$\bar{A}$$ và $$\bar{B}$$ là giá trị trung bình của $$A$$ và $$B$$ tương ứng.

Và như vậy, chỉ bằng toán học, ta có thể xác định liệu một bức ảnh bất kỳ có phải chụp từ một máy ảnh xác định hay không mà không cần thông tin Exif! Kỹ thuật này tuy rất đơn giản, nhưng lại hiệu quả bất ngờ, có thể áp dụng được với cả ảnh nén. Bằng kỹ thuật này, vào năm 2009, toà án Scotland đã chứng minh được tội trạng của một kẻ quấy rối tình dục trẻ em. Một trong những bài tập rất quen thuộc của người viết bài này là chúng tôi yêu cầu các sinh viên sau giờ giảng hãy chụp mỗi người khoảng 10 tấm ảnh khác nhau bởi máy ảnh hoặc điện thoại của mình. Sau đó, các ảnh này được tính PRNU và so sánh độ tương quan của các ảnh giữa các máy khác nhau với nhiễu của chúng. Kết quả luôn đạt được là ảnh bởi máy nào thì luôn có độ tương quan với nhiễu cao hơn các máy khác, kể cả những điện thoại cùng hãng, cùng dòng. Phương pháp này cũng được áp dụng để phát hiện ảnh cắt ghép từ 2 nguồn ảnh khác nhau (xem minh họa trong [1]: khi xoá đi một đối tượng từ ảnh gốc, vùng ảnh bị chỉnh sửa có mẫu nhiễu khác biệt rõ rệt và bị phát hiện qua bản đồ tương quan PRNU).

Với những độc giả muốn có ý định thử nghiệm, chúng tôi cũng cung cấp đoạn mã đơn giản sau đây viết bằng Matlab để tính PRNU cho một máy ảnh:

```matlab
function [PRNU] = calculatePRNU(path)
  dim = 512; % chỉ lấy nhiễu ở 512x512 đầu ảnh.
  imageList = dir([path filesep '*.jpg']);
  noOfImages = size(imageList, 1);
  I = zeros(dim, dim, noOfImages);
  W = zeros(dim, dim, noOfImages);
  for i = 1:noOfImages
    tempImage = imread([path filesep imageList(i).name]);
    I(:, :, i) = tempImage(1:dim, 1:dim, 1); % kênh đỏ
    denoisedImage = wiener2(I(:, :, i), [5 5]);
    W(:, :, i) = I(:, :, i) - denoisedImage;
  end
  PRNU = sum(W .* I, 3) ./ sum(I .* I, 3);
end
```

Sau khi tính xong PRNU, bạn đọc có thể tính độ tương quan của một ảnh bất kỳ với PRNU vừa tính được như sau:

```matlab
W = testImage - wiener2(testImage);
correlation = corr2(testImage .* PRNU, W);
```

## Histogram của ảnh nén nhiều lần

Như chúng tôi đã nhiều lần đề cập, ảnh nén luôn luôn để lại những dấu vết quan trọng trong việc xác định mức độ chỉnh sửa của một bức ảnh. Trong phần này, chúng ta hãy cùng xem xét một hiện tượng rất thú vị của một bức ảnh được nén 2 lần.

Trước khi bắt đầu, chúng tôi nhắc lại cơ bản nguyên lý của việc nén ảnh JPEG:

1. Đầu tiên ảnh từ không gian màu RGB được đổi sang YCbCr.
2. Tiếp theo từng kênh ảnh sẽ được nén riêng lẻ (mức độ lấy mẫu theo kênh Y có khác so với 2 kênh còn lại, nhưng không quan trọng đối với nội dung sắp đề cập).
3. Mỗi kênh màu tiếp theo được chia thành từng khối $$8 \times 8$$, và giá trị của các điểm ảnh được đổi sang phạm vi $$[-128, 127]$$.
4. Các điểm ảnh được chuyển sang không gian tần số bởi biến đổi cô-sin rời rạc (DCT):

$$F_c(w_k, w_l) = \sum_{m=0}^{7} \sum_{n=0}^{7} f_c(m, n) \cos(w_k m) \cos(w_l n)$$

với $$f_c$$ là giá trị điểm ảnh ở không gian thường.

5. Tiếp theo, các tần số sẽ được lượng hoá để giảm thông tin. Đây là mấu chốt của việc nén ảnh. Mỗi tần số sẽ được lượng hoá bởi một lượng $$q$$ được chọn trước:

$$\hat{F}_c(w_k, w_l) = \left\lfloor \frac{F_c(w_k, w_l)}{q(w_k, w_l)} \right\rfloor \qquad (7)$$

Bảng giá trị $$q$$ được chọn trước với tiêu chí các tần số càng quan trọng thì $$q$$ càng nhỏ (bằng 1 đối với tần số ở $$(0, 0)$$) và ngược lại. Thông thường, để tăng hiệu quả tính toán thì các giá trị của $$F_c$$ sẽ được xếp dạng zig-zag, nhưng chúng tôi tạm lược bỏ ở đây. Công thức $$(7)$$ đôi khi được áp dụng bởi hàm làm tròn (round) thay vì hàm phần nguyên (floor).

6. $$\hat{F}_c$$ sau đó được nén bởi các thuật toán nén không mất mát, phổ biến nhất là dùng Huffman. Để giải nén ảnh JPEG, quá trình nén được thực hiện ngược lại, với các hàm ngược (ví dụ như biến đổi cô-sin rời rạc ngược).

Như vậy, dấu vết của việc nén ảnh JPEG có thể tìm thấy ở đâu? Chính là ở bước lượng hoá theo công thức $$(7)$$. Hãy cùng xét một giá trị $$u$$, được lượng hoá bởi giá trị $$a$$, ta sẽ có kết quả là:

$$q_a(u) = \left\lfloor \frac{u}{a} \right\rfloor$$

Để lấy lại giá trị gốc $$u$$ từ $$q_a(u)$$, ta áp dụng biến đổi nghịch đảo: $$q_a^{-1}(u) = au$$. Tuy nhiên, biến đổi này không phải là hàm nghịch đảo của $$q_a(u)$$ vì bản chất của hàm phần nguyên hay làm tròn là bất khả nghịch!

Hãy xét tiếp: nếu như $$u$$ được lượng hoá lần 1 bởi 1 lượng bằng $$b$$, sau đó nghịch đảo và lượng hoá lần 2 bởi một lượng bằng $$a$$ thì ta có:

$$q_{ab}(u) = \left\lfloor \left\lfloor \frac{u}{b} \right\rfloor \frac{b}{a} \right\rfloor$$

Điều gì sẽ xảy ra ở đây? Histogram của các giá trị sau lượng hoá sẽ để lại dấu vết của lần nén trước. Hay nói cách khác, khi ảnh được nén 2 lần, khi xem xét các giá trị sau lượng hoá ở lần thứ 2, thì các giá trị lượng hoá ở lần thứ 1 sẽ xuất hiện trong histogram.

Hãy xem ví dụ ở Hình 2, bắt đầu từ một dãy ngẫu nhiên $$U$$ các số trong phạm vi từ $$0$$ đến $$128$$, ở hình (a) là histogram của dãy này sau biến đổi $$q_2(U)$$ và hình (b) là kết quả histogram sau biến đổi $$q_3(U)$$ (lượng hoá với $$2$$ và $$3$$). Ta thấy dáng dấp của histogram giữa 2 hình rất giống nhau, và gần với phân phối chuẩn do hàm sinh ngẫu nhiên dựa trên phân phối Gauss. Ở hình (c) và (d) là kết quả của việc lượng hoá 2 lần: ở (c), ta thấy histogram sau biến đổi $$q_{23}(U)$$ thì dấu vết của lần lượng hoá 1 ($$q_3(U)$$) thể hiện rất rõ ở việc mỗi 3 cột (bin) thì lại có 1 cột trống; đối với (d), ta thấy dấu vết ở lần lượng hoá đầu ($$q_2(U)$$) thông qua việc cứ mỗi 2 cột thì có 1 cột giá trị thấp hơn, hay nói cách khác, ta thấy dáng dấp của 2 phân bố trong một phân bố cuối cùng.

![Hình 2: Lượng hoá 2 lần, dấu vết của lần lượng hoá thứ 1 sẽ xuất hiện ở histogram cuối cùng](/public/epsilon/so-13/figures/fig04-2.svg)

Vì sao lại có hiện tượng này? Chúng ta hãy cùng xem xét chi tiết hơn:

- Đối với lượng hoá 1 lần, chúng ta có: $$f(x) \to f_a(x) = q_a(f(x))$$. Với phép biến đổi này, toàn bộ các giá trị trong đoạn $$[av, av + (a - 1)] \to v$$. Và do vậy, histogram kết quả sẽ là:

$$\sum_{k=0}^{a-1} H(av + k) = H_a(v).$$

Nghĩa là có đúng $$a$$ cột từ histogram gốc đóng góp vào mỗi cột của histogram sau biến đổi.

- Với lượng hoá 2 lần, ta có: $$f(x) \to f_{ab}(x) = q_{ab}(f(x))$$. Với $$\left\lfloor \left\lfloor \frac{u}{b} \right\rfloor \frac{b}{a} \right\rfloor = v$$, histogram sẽ là:

$$\sum_{u=u_{\min}}^{u_{\max}} H(u) = H_{ab}(v)$$

với $$u_{\min} = \left\lceil \frac{a}{b} v \right\rceil b$$ và $$u_{\max} = \left\lceil \frac{a}{b}(v + 1) \right\rceil b - 1$$.

Số lượng cột của histogram gốc đóng góp vào cột $$v$$ của histogram kết quả (sau 2 lần lượng hoá) do vậy là:

$$n(v) = u_{\max} - u_{\min} + 1 = b \left( \left\lceil \frac{a}{b}(v + 1) \right\rceil - \left\lceil \frac{a}{b} v \right\rceil \right)$$

$$n(v) = n(v + b).$$

Do vậy, tính chu kỳ sẽ xuất hiện ở histogram kết quả!

- Cụ thể trong ví dụ ở Hình 2, ta có với $$b = 3, a = 2$$ thì $$n(3k + 2) = 0$$ và với $$b = 2, a = 3$$ thì $$n(2k + 1) = 2$$ và $$n(2k) = 4$$.

Vấn đề cuối cùng là với một histogram kết quả, làm thế nào để tính chu kỳ của histogram, nếu có? Câu trả lời là ta có thể áp dụng biến đổi Fourier!

Một lần nữa, để phục vụ cho bạn đọc muốn thử nghiệm, chúng tôi cung cấp đoạn mã Matlab sau sẽ minh hoạ toàn bộ quá trình thí nghiệm đã nêu trong phần này:

```matlab
q1 = 3;
q2 = 2;
data = randn(1, 20000);
data = data - min(data);
data = round(255 * data/max(data));
histogram = hist(data, max(data));
subplot(411);
bar(histogram);
xlim([min(data) max(data)]);
title('Dữ liệu gốc');
c1 = floor(data/q1);
histogram = hist(c1, max(c1));
subplot(412);
bar(histogram);
xlim([min(c1) max(c1)]);
title(['Lượng hoá bởi ' num2str(q1)]);
c2 = floor(c1 * q1 / q2);
histogram = hist(c2, max(c2));
subplot(413);
bar(histogram);
xlim([min(c2) max(c2)]);
title(['Lượng hoá lần 1 bởi ' num2str(q1) ', lần 2 bởi ' num2str(q2)]);
subplot(414);
f = abs(fftshift(fft(histogram)));
plot(f);
xlabel('Quantization');
```

## Bóng ma JPEG

Trong phần cuối của bài này, chúng tôi giới thiệu một kỹ thuật rất thú vị mà Hany Farid trong [2] gọi là hiện tượng *Bóng ma JPEG* (*JPEG Ghosts*).

Xét một dãy giá trị $$c_b$$ có được sau khi lượng hoá bởi $$b$$, và $$c_{ab}$$ có được sau khi lượng hoá bởi $$b$$ rồi lượng hoá lần 2 bởi $$a$$ thì khác biệt giữa $$c_b$$ và $$c_{ab}$$ (sau khi biến đổi nghịch đảo) khi $$a$$ thay đổi sẽ như thế nào? Hay cụ thể hơn, $$d(a, ab)$$ sẽ biến đổi như thế nào?

$$d(a, ab) = \lvert c_b b - c_{ab} a \rvert = \left\lvert \left\lfloor \frac{u}{b} \right\rfloor b - \left\lfloor \left\lfloor \frac{u}{b} \right\rfloor \frac{b}{a} \right\rfloor a \right\rvert$$

Ta thấy rằng, khác biệt này sẽ cực tiểu khi $$a = 1$$, nghĩa là lần 2 không nén/lượng hoá gì cả, và khi $$a = b$$, nghĩa là lần 2 lượng hoá với cùng giá trị lần 1. Ta cũng thấy giá trị khác biệt $$d$$ sẽ tăng dần khi $$a$$ tăng dần.

Và như vậy, với một ảnh nén một lần mà ta không biết bất kỳ tham số gì của bảng lượng hoá, thì bằng phương pháp này, ta có thể tìm ra giá trị lượng hoá bằng cách khảo sát các giá trị có thể có và chọn giá trị mà khoảng cách là cực tiểu!

Một lần nữa, chúng tôi cung cấp mã nguồn Matlab để bạn đọc có thể thử nghiệm hiện tượng thú vị này:

```matlab
c0 = randn(1, 500);
c0 = c0 - min(c0);
c0 = round(10000 * c0/max(c0));
N = 30;
q1 = 17;
c1 = floor(c0/q1);
d = zeros(1, N);
for q2 = 1:N
  c2 = floor(c1 * q1 / q2);
  diff = c1 * q1 - c2 * q2;
  d(q2) = sum(diff .* diff);
end
plot(d/10000, 'x-', 'marker', 'o');
xlabel(['q_b = ' num2str(q1) ', q_a tăng từ 1 đến ' num2str(N)]);
ylabel('Khác biệt (x10^4)');
axis square;
```

Chúng ta tiếp tục đi đến một hiện tượng thú vị hơn. Giả sử chúng ta có $$c_{ab}$$ rồi, và chúng ta tiếp tục lượng hoá lần thứ 3 bởi 1 lượng $$x$$ thì khoảng cách $$d(ab, xab)$$ sẽ như thế nào?

Không khó đoán ra, chúng ta sẽ có $$d(ab, xab)$$ sẽ đạt cực tiểu khi $$x = 1$$ hoặc $$x = a$$ và sẽ tăng dần khi $$x$$ tăng dần. Tuy nhiên, khi khảo sát ta sẽ thấy rằng, $$d(ab, xab)$$ sẽ đạt cực trị địa phương khi $$x = b$$ (chẳng hạn với $$a = 17, b = 23$$, $$d$$ bằng $$0$$ tại $$x = 1$$ và $$x = 17$$ và đạt cực tiểu địa phương tại $$x = 23$$), và hiện tượng này gọi là *bóng ma JPEG*, vì vùng ảnh này sẽ "lờ mờ" xuất hiện trong cách tính khoảng cách $$d$$.

Với hiện tượng này, chỉ bằng việc nén ảnh với nhiều mức độ khác nhau và tính toán khác biệt, chúng ta có thể không chỉ tìm ra giá trị dùng để nén ảnh mà còn chỉ rõ ảnh được nén bao nhiêu lần cũng như phát hiện ra ảnh ghép! Chẳng hạn, nếu một ảnh gốc chưa nén được trích vùng trung tâm nén ở mức 65, rồi toàn bộ ảnh được nén ở mức 85, thì khi khảo sát lại ở mức 85 ảnh sai biệt đen toàn bộ (cực tiểu), còn ở mức 65 vùng ghép hiện ra như một "bóng ma"; tương tự với một bức ảnh ghép máy bay chiến đấu, khi khảo sát ở các mức nén 50, 55, 60, ..., 90, vùng ghép được nén lần 1 ở mức 60 trước khi nén toàn ảnh ở mức 90 sẽ hiện rõ bóng ma ở mức 60 [2].

Hi vọng qua bài viết này, bạn đọc tỉnh táo hơn khi xem xét một bức ảnh số cũng như có thể tự mình thử nghiệm và tạo ra vài công cụ để phát hiện ảnh chỉnh sửa.

## Tài liệu tham khảo

1. Jessica Fridrich, *Digital Image Forensics Using Sensor Noise*, IEEE Signal Processing Magazine, vol. 26, no. 2, pp. 26–37, 2009.
2. Hany Farid, *Exposing Digital Forgeries from JPEG Ghosts*, IEEE Transactions on Information Forensics and Security, vol. 1, no. 4, pp. 154–160, 2009.
