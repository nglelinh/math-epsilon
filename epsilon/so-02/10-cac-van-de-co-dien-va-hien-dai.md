---
layout: epsilon_article
issue_slug: "so-02"
slug: "10-cac-van-de-co-dien-va-hien-dai"
section: "Chuyên mục"
title: "Các vấn đề cổ điển và hiện đại"
author: "Trần Nam Dũng"
pages: "115–120"
year: 2015
lang: vi
permalink: /epsilon/so-02/cac-van-de-co-dien-va-hien-dai/
---

*Trần Nam Dũng (Đại học KHTN, TP. Hồ Chí Minh)*

Chuyên mục này dành cho các vấn đề cổ điển và hiện đại được trình bày dưới dạng các bài toán xâu chuỗi. Đó có thể là chuỗi các bài để giải bài toán đẳng chu, chứng minh đẳng thức Euler kỳ diệu $$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \frac{\pi^2}{6}$$, một chuỗi bài toán vận trù... Cách trình bày xuất phát từ những vấn đề đơn giản, dễ hiểu, những khái niệm mới sẽ được định nghĩa luôn trong bài để có thể đọc tương đối độc lập. Và mỗi một chuỗi bài sẽ nêu ra những vấn đề nhất định, có thể là giải quyết một bài toán kinh điển hay nêu ra những giả thuyết mới, những vấn đề mới.

Ban biên tập khuyến khích các độc giả gửi lời giải (toàn phần hoặc từng phần) cho Ban biên tập. Các lời giải hay sẽ được chọn đăng trong các số tiếp theo ($$N + 3$$). Thư điện tử xin gửi về theo địa chỉ `trannamdung@yahoo.com`, tiêu đề `[Epsilon] [Lời giải]`.

Trong số này chúng tôi chọn đăng chuỗi bài toán về Bất đẳng thức Shapiro do A. Khabrov đề nghị cho Hội nghị mùa hè của Cuộc thi toán giữa các thành phố, năm 2004 và bài toán về mạng lưới xa lộ trích từ đề thi Olympic toán của Pháp năm 2014.

---

**Đề bài.** Bốn thành phố Alençon, Bélançon, Célançon và Délançon nằm trên đỉnh của một hình vuông có cạnh $$100\text{ km}$$. Bộ giao thông vận tải muốn nối liền các thành phố với nhau bằng một mạng lưới xa lộ có tổng chiều dài ngắn nhất có thể.

## 1. Phần A

“Ta có thể xây xa lộ đi từ Alençon đến Bélançon, sau đó đến Célançon, cuối cùng đến Délançon” — Trợ lý thứ nhất nói.

“Hay là, ta có thể xây hai xa lộ chéo nhau: Một từ Alençon đến Célançon và xa lộ còn lại từ Délançon đến Bélançon” — Trợ lý thứ hai đề xuất.

“Và tại sao lại không dựng một xa lộ dạng nửa đường tròn, được bổ sung bởi hai đoạn xa lộ thẳng?” — Trợ lý thứ ba góp ý kiến.

![Ba phương án mạng lưới xa lộ của ba trợ lý](/public/epsilon/so-02/figures/fig10-1-tro-ly.svg)

1. Phương án nào trong ba phương án trên là ngắn nhất?
2. Một nhà toán học đã đề xuất một phương án khác: “Ta có thể nối Alençon và Délançon bằng một tam giác cân (tam giác $$AED$$ trong hình 4), sau đó Bélançon và Célançon bằng một tam giác cân đồng dạng (tam giác $$BFC$$) và nối hai đỉnh $$E$$ và $$F$$ như ta thấy trong hình sau”: Nếu $$EF = 20\text{ km}$$, mạng lưới xa lộ được thể hiện trên hình 4 có ngắn hơn các mạng lưới mà các trợ lý đã đề xuất trên đây không?

![Hình 4: Phương án mạng lưới xa lộ của nhà toán học](/public/epsilon/so-02/figures/fig10-2-hinh4.svg)

## 2. Phần B

Trong phần này, chúng ta muốn chứng minh rằng mạng lưới xa lộ ngắn nhất thực sự là mô hình của nhà toán học đã đề xuất. Do đó ta sẽ tìm chiều dài của đoạn $$EF$$ để đạt được mạng lưới ngắn nhất này.

**Nhắc nhở hình học:** Nếu $$A, B, C$$ là ba đỉnh của một tam giác thì $$AB + BC \ge AC$$, dấu bằng xảy ra khi và chỉ khi $$B$$ thuộc đoạn $$AC$$. Chúng ta cũng biết rằng, nếu vẽ một đường cong bất kỳ giữa $$A$$ và $$B$$, chiều dài của đường cong sẽ luôn lớn hơn hay bằng chiều dài đoạn thẳng (đường thẳng là đường ngắn nhất).

**Bài toán 1.** Quay trở lại với mạng lưới xa lộ của chúng ta. Không mất tính tổng quát ta có thể giả sử là mạng lưới của chúng ta được tạo thành bởi hai đường cong nối các đỉnh đối diện (một nối $$A$$ với $$C$$ và một nối $$B$$ với $$D$$), và hai đường cong này nằm bên trong hình vuông cạnh $$100\text{ km}$$ như hình vẽ dưới đây.

![Hình 5: Hai đường cong nối A-C và B-D cắt nhau tại E0 và F0](/public/epsilon/so-02/figures/fig10-3-hinh5.svg)

Xét một mạng lưới được tạo bởi hai đường cong như hình 5. Ta xét xa lộ giữa Alençon và Célançon, bắt đầu từ Alençon. Gọi $$E_0$$ là giao điểm đầu tiên mà xa lộ này gặp với xa lộ nối Délançon và Bélançon và $$F_0$$ là giao điểm cuối cùng (hai điểm này có thể trùng nhau, hình 5). Chứng minh rằng tổng chiều dài của mạng lưới này lớn hơn hay bằng tổng chiều dài của mạng lưới dưới đây, tạo thành bởi các đoạn thẳng (hình 6).

![Hình 6: Mạng lưới tạo thành bởi các đoạn thẳng](/public/epsilon/so-02/figures/fig10-4-hinh6.svg)

**Bài toán 2.** Xét các đường thẳng $$\Delta_E$$ và $$\Delta_F$$, qua $$E_0$$ và $$F_0$$ tương ứng và song song với $$AD$$ (xem hình 7 dưới đây).

![Hình 7: Hai đường thẳng song song với AD qua E0 và F0](/public/epsilon/so-02/figures/fig10-5-hinh7.svg)

(a) Xác định điểm $$E$$ trên $$\Delta_E$$ sao cho tổng các khoảng cách $$DE + EA$$ là nhỏ nhất. Ta gọi $$F$$ là điểm tương tự trên $$\Delta_F$$ sao cho $$FB + FC$$ nhỏ nhất.

(b) Chứng minh rằng $$EF \le E_0 F_0$$.

(c) Từ các lý luận ở trên suy ra rằng mạng lưới cần tìm bắt buộc phải có dạng sau, trong đó $$E$$ và $$F$$ nằm trên trung trực đoạn $$AD$$ (hình 8).

![Hình 8: E và F nằm trên trung trực đoạn AD](/public/epsilon/so-02/figures/fig10-6-hinh8.svg)

**Bài toán 3.** Ta đã công nhận rằng trong mạng lưới tối ưu cần tìm, các điểm $$E$$ và $$F$$ phải nằm trên trung trực của $$AB$$ (tức $$AD$$).

(a) Hãy đưa ra lý luận chứng tỏ rằng mạng lưới tối ưu cần tìm phải đối xứng qua trung trực của $$AB$$.

(b) Sau tất cả những điều nói trên, mạng lưới cần tìm sẽ phải có dạng như nhà toán học đã đề xuất (hình 4). Bạn có thể giúp xác định chiều dài của $$EF$$ sao cho mạng lưới xa lộ dạng này có tổng chiều dài ngắn nhất có thể?

(c) Khi đó góc $$\widehat{DEA}$$ bằng bao nhiêu?
