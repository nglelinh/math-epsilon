---
layout: epsilon_article
issue_slug: "so-14"
slug: "06-gioi-thieu-bai-toan-toi-uu-hai-lop"
section: "Toán học ứng dụng"
title: "Giới thiệu bài toán tối ưu hai lớp (Bi-level Optimisation Problem)"
author: "Võ Nhật Vinh"
pages: "49–54"
year: 2018
lang: vi
permalink: /epsilon/so-14/gioi-thieu-bai-toan-toi-uu-hai-lop/
---

*Võ Nhật Vinh*  
*(Đại học Caen Normandie, Caen, Pháp)*

## Giới thiệu

Tại giải Penalty Challenge 2019, một nhóm các cầu thủ sẽ thách thức một nhóm các thủ môn đang thi đấu tại V-League 2019 với màn "đấu súng" từ chấm 11 m: duy nhất một cú đá với một thủ môn và một cầu thủ mà mỗi nhóm tự chọn. Mỗi thủ môn tại thời điểm hiện tại có một phong độ (xác suất chặn được bóng) khác nhau. Ứng với mỗi cầu thủ, mỗi thủ môn có một xác suất chặn được cú đá 11 m của cầu thủ đó. Câu hỏi được đặt ra là: thủ môn nào sẽ được chọn, để xác suất chắc chắn chặn được bóng là cao nhất.

## 1. Giới thiệu chung

Trong câu chuyện vừa kể phía trên, với mỗi thủ môn, xác suất chắc chắn chặn được bóng ứng với xác suất chặn được bóng thấp nhất khi đối đầu với các cầu thủ. Sự so sánh giữa các xác suất thấp nhất này cho phép chọn lựa thủ môn phù hợp tiêu chí: là người có xác suất thấp nhất cao nhất. Nói cách khác, đây là bài toán "lớn nhất – nhỏ nhất" (Max–Min) bao gồm hai bài toán tối ưu, trong đó lời giải của một bài toán này (xác suất thấp nhất) được dùng như ràng buộc phục vụ cho bài toán còn lại (xác suất thấp nhất cao nhất). Đây là một ví dụ đơn giản của bài toán tối ưu hai lớp (*bi-level optimisation problem*).

Bài toán tối ưu hai lớp khởi nguồn từ trò chơi Stackelberg [1, 2] nhằm nghiên cứu sự phụ thuộc của các quyết định trong nền kinh tế thị trường [3]. Trong các nghiên cứu đó, quá trình lên kế hoạch kinh tế liên quan đến sự tương tác giữa các tác nhân ở hai cấp độ riêng biệt: vài cá nhân (được gọi chung là lãnh đạo — *leader*) ra chỉ thị cho những tác nhân còn lại (gọi là người đi theo — *followers*) [4]. Các bài toán này bắt đầu được nghiên cứu trong loạt bài của hai tác giả Bracken và McGill [5, 6, 7], nhưng thuật ngữ "hai lớp" (*bi-level*) bắt đầu xuất hiện trong một báo cáo của Candler và Norton [8]. Trong thực tế, bài toán này xuất hiện rộng rãi trong nhiều vấn đề thuộc các lĩnh vực đa ngành. Phần 3 sẽ giới thiệu thêm về bài toán này trong các lĩnh vực thực tế.

Bài toán tối ưu hai lớp xem xét hai biến quyết định $$x$$ và $$y$$ cho hai mục tiêu tối ưu phụ thuộc nhau, trong đó $$x(y)$$ là lời giải tối ưu cho bài toán thứ hai ứng với mỗi $$y$$ cho trước. Chương trình hai lớp là một bài toán tối ưu mà trong đó, một phần của các ràng buộc được định nghĩa bởi một bài toán tối ưu thứ hai. Theo [3], bài toán tối ưu thứ hai có thể được định nghĩa bởi $$(1)$$:
$$\min_{x} \{f(x, y) : g(x, y) \le 0\} \qquad (1)$$
Bài toán này được gọi là bài toán theo (*follower's problem*) hay bài toán dưới (*lower problem*). Gọi $$\Phi(y)$$ là tập nghiệm của bài toán $$(1)$$ và $$x(y)$$ là một phần tử nào đó của tập $$\Phi(y)$$. Nhiệm vụ của bài toán $$(2)$$, bài toán dẫn (*leader's problem*) hay bài toán trên (*upper problem*) là xác định lời giải tốt nhất $$y^*$$ và $$x(y^*)$$ thỏa mãn ràng buộc $$G(x(y), y) \le 0$$ và đem đến giá trị tốt nhất cho $$F(x(y), y)$$:
$$\min_{y} \{F(x(y), y) : G(x(y), y) \le 0,\; x(y) \in \Phi(y)\} \qquad (2)$$

Bài toán tối ưu hai lớp có thể được giải bởi nhiều phương pháp khác nhau bằng cách biến đổi nó thành bài toán tối ưu thông thường (một lớp) ([3], trang 3). Nếu bài toán dưới cho lời giải duy nhất, bài toán hai lớp là ổn định (*stable*). Tuy nhiên, khi bài toán hai lớp được biến đổi thành bài toán một lớp, nó vẫn có thể được giải trong trường hợp nghiệm của bài toán dưới không là duy nhất.

Trở lại bài toán ở giải Penalty Challenge 2019, biến $$x$$ và biến $$y$$ lần lượt biểu diễn cho cầu thủ và thủ môn. Gọi $$P(x, y)$$ là xác suất chặn được bóng của thủ môn $$y$$ khi người sút bóng là cầu thủ $$x$$. Gọi $$Q(y)$$ là phong độ hiện tại của thủ môn $$y$$.

Bài toán dưới (*lower problem*) $$(1)$$ được viết lại như sau:
$$\min_{x} \{f(x, y) : g(x, y) \le 0\}$$
$$f(x, y) = P(x, y) \qquad (3)$$
$$g(x, y) = 0 \qquad (4)$$

Bài toán trên (*upper problem*) $$(2)$$ được viết lại như sau:
$$\min_{y} \{F(x(y), y) : G(x(y), y) \le 0,\; x(y) \in \Phi(y)\}$$
$$F(x(y), y) = -P(x(y), y) \times Q(y) \qquad (5)$$
$$G(x(y), y) = 0 \qquad (6)$$

## 2. Kỹ thuật giải

Bài toán tối ưu hai lớp, trong trường hợp đơn giản nhất, bao gồm hai bài toán tuyến tính cũng là một bài toán với độ khó $$\mathcal{NP}\text{-Hard}$$ [9]. Vì vậy, có thể nói rằng bài toán tối ưu hai lớp là một bài toán khó và để giải được nó, chúng ta cần thuật toán có độ phức tạp thuộc lớp $$\mathcal{NP}$$. Trong bài viết của mình [4], các tác giả đề cập đến khá nhiều kỹ thuật giải cho bài toán tối ưu hai lớp. Tuy nhiên, trong phạm vi bài viết với mục đích chính là giới thiệu bài toán này, kỹ thuật biến đổi bài toán tối ưu hai lớp sang bài toán tối ưu thông thường (một lớp) dựa vào điều kiện Karush–Kuhn–Tucker (KKT) sẽ được trình bày. Ngoài ra, một công cụ giải bài toán tối ưu hai lớp trong Matlab [10] cũng được giới thiệu.

### 2.1. Kỹ thuật sử dụng điều kiện KKT

Điều kiện KKT [11, 12] (*KKT conditions*) được dùng để biến đổi bài toán theo thành một điều kiện ràng buộc trong bài toán dẫn, qua đó biến bài toán tối ưu hai lớp thành bài toán tối ưu một lớp.

Bài toán tối ưu hai lớp được viết lại thành:
$$\min_{x, y} F(x, y) \qquad (7)$$
Thỏa mãn hệ điều kiện:
$$G(x, y) \le 0 \qquad (8)$$
$$g(x, y) \le 0 \qquad (9)$$
$$\lambda \le 0 \qquad (10)$$
$$\lambda^T \times g(x, y) = 0 \qquad (11)$$
$$\partial L(x, y, \lambda) = 0 \qquad (12)$$

Trong đó $$L(x, y, \lambda) = f(x, y) + \lambda^T \times g(x, y)$$. Nếu $$L(x, y, \lambda)$$ là một hàm lồi (*convex*) thì $$\partial L(x, y, \lambda) = \nabla L(x, y, \lambda)$$. Trong trường hợp tổng quát, điều kiện KKT là điều kiện đủ nên bảo đảm lời giải là nghiệm của bài toán (nếu có, nhưng không đảm bảo được tính đầy đủ của tập nghiệm).

Ngoài ra, khi bài toán theo không có nghiệm duy nhất, bài toán tối ưu hai lớp trở nên phức tạp hơn với trường hợp lạc quan (*optimistic position*) và trường hợp bi quan (*pessimistic position*) cũng như tính toàn cục hay cục bộ của lời giải tối ưu.

### 2.2. Công cụ YALMIP

Bộ công cụ (*toolbox*) YALMIP dành cho Matlab [13, 14] đóng vai trò của một giao diện phổ quát (*generic interface*) nhằm giúp người dùng giải quyết các bài toán tối ưu khác nhau, trong đó có bài toán tối ưu hai lớp một cách dễ dàng hơn. YALMIP cho phép người dùng chỉ đích danh công cụ giải (*solver*) kèm theo các tùy chọn. Nói cách khác, YALMIP đơn giản hóa việc thực thi (*implementation*) giải các bài toán tối ưu với `optimize` kèm theo sự chỉ định công cụ giải như `linprog` hay `quadprog`. Các bài toán tối ưu hai lớp đơn giản có thể được giải trực tiếp bằng cách sử dụng `solvebilevel` của YALMIP.

## 3. Một số áp dụng

Như đề cập ở phía trên, bài toán tối ưu hai lớp xuất hiện rộng rãi trong thực tế ở nhiều lĩnh vực đa ngành. Phần dưới đây giới thiệu hai bài toán thực tế mà bài toán tối ưu hai lớp đã được sử dụng để mô hình hóa chúng.

### 3.1. Bài toán thu phí cầu đường

Ở nhiều quốc gia, các tuyến giao thông huyết mạch được xây dựng theo hai nhánh song song: nhánh miễn phí và nhánh có thu phí (chất lượng tốt hơn, tốc độ cho phép cao hơn). Người điều khiển phương tiện giao thông có thể chủ động chọn nhánh đường tùy theo nhu cầu của mình. Ở góc độ đơn vị quản lý cầu đường, họ muốn thu thật nhiều tiền. Số tiền họ thu được phụ thuộc vào giá tiền đưa ra và số lượng xe chấp nhận trả số tiền ấy. Ngược lại, ở góc độ người điều khiển xe, mỗi người sẽ cân nhắc lựa chọn đường đi với việc chấp nhận trả mức phí đó hay không: nhanh hơn thuận tiện hơn thế nào, yêu cầu thời gian chuyến đi ra sao, nhu cầu đi nhanh hay chậm của những người ngồi trên xe...

Ứng với mỗi mức phí được ấn định, bài toán theo liên quan đến chi phí tối thiểu cho mỗi xe, tức là chi phí tốn kém khi sử dụng tuyến đường có thu phí (bao gồm phí cầu đường) hoặc chi phí sử dụng tuyến đường miễn phí. Nghiệm của bài toán theo là câu trả lời cho số lượng xe sử dụng tuyến đường có thu phí ứng với mức phí đã ấn định. Bài toán dẫn sẽ quyết định mức phí được ấn định để tích của mức phí và số lượng xe trả phí là lớn nhất.

### 3.2. Bài toán giá trong lưới điện thông minh

Khác với lưới điện truyền thống, người sử dụng điện trong lưới điện thông minh (*Smart-Grids*) có khả năng tùy chỉnh mức sử dụng điện của mình cũng như dễ dàng thay đổi nhà cung cấp.

Trong một dự án liên quan đến việc sử dụng bình ắc-quy trong lưới điện thông minh tại Đại học Kỹ thuật Vienna (TU Wien – Áo), mô hình đơn vị kinh doanh điện (trung gian giữa nhà cung cấp điện và người tiêu dùng) được áp dụng với vai trò thúc đẩy đảm bảo sản lượng tiêu thụ điện theo cam kết. Trong dự án này, chính sách giá linh hoạt theo giờ được ấn định bởi các đơn vị kinh doanh đã được nghiên cứu nhằm định hướng hành vi sử dụng điện của khách hàng. Tương tự bài toán thu phí cầu đường, sự ảnh hưởng qua lại của chính sách giá và hành vi của khách hàng đã được nghiên cứu trong bài toán tối ưu hai lớp [15].

Ở góc độ chi tiết hơn, việc sử dụng năng lượng tái tạo đòi hỏi sự tuân thủ chặt chẽ về công suất tiêu thụ điện (tải) nhằm tránh sự quá tải. Trong khi đó, các hộ gia đình ở Đức đã sử dụng đến 79 TWh điện để đun nước nóng vào năm 2015 [16], bao gồm xấp xỉ 12 TWh cho máy nước nóng gia đình [17]. Mức tiêu thụ điện này chiếm 9,3% lượng điện tiêu thụ của các hộ gia đình và 2,0% tổng lượng tiêu thụ điện của toàn nước Đức. Các con số này cho thấy bài toán sử dụng điện hiệu quả cho máy nước nóng gia đình rất quan trọng. Trường Đại học Kỹ thuật Hamburg (TUHH – Đức) đã thực hiện một nghiên cứu về bài toán này với việc áp dụng bài toán tối ưu hai lớp. Ứng với mỗi mức giá điện cho trước, các hộ gia đình sẽ có chính sách sử dụng máy nước nóng gia đình sao cho hóa đơn điện phải trả là thấp nhất (bài toán theo). Chính sách sử dụng máy nước nóng gia đình của các hộ dân ứng với mỗi mức giá điện sẽ cho ra đường tiêu thụ điện tương ứng — thứ mà người ta mong muốn nó giống với đường tiêu thụ điện định mức (căn cứ vào công suất điện được cung cấp vào các thời điểm). Vì vậy, trong bài toán dẫn, người ta mong muốn tìm ra mức giá điện sao cho sự khác biệt giữa đường tiêu thụ điện (ứng với mức giá) và đường tiêu thụ điện định mức là nhỏ nhất [18].

## 4. Kết luận

Bài toán tối ưu hai lớp (*bi-level optimisation problem*) là một bài toán tối ưu trong đó có sự phụ thuộc kiểu dẫn-theo của hai biến quyết định. Bài toán này là một loại bài toán khó yêu cầu thuật toán với độ phức tạp thuộc lớp $$\mathcal{NP}$$ để giải. Cách thường sử dụng để giải bài toán này là cố gắng biến đổi bài toán gốc thành bài toán tối ưu thông thường một lớp. Có nhiều kỹ thuật để giải nhưng trong bài viết này, kỹ thuật sử dụng điều kiện Karush–Kuhn–Tucker (KKT) đã được giới thiệu. Ngoài ra, công cụ YALMIP trên môi trường Matlab cũng được giới thiệu để giải các bài toán tối ưu, trong đó có bài toán tối ưu hai lớp.

Bài toán tối ưu hai lớp xuất hiện rộng rãi trong thực tế, đặc biệt trong các lĩnh vực liên ngành. Trong bài viết này, các ví dụ liên quan tới bóng đá hay tính phí cầu đường cũng như điều chỉnh giá trong lưới điện thông minh (*Smart-Grids*) đã được giới thiệu và mô hình hóa bằng cách sử dụng bài toán tối ưu hai lớp. Bài toán này vẫn đang thu hút được nhiều nhà nghiên cứu nhằm sử dụng chúng để mô hình hóa các bài toán thực tế, cũng như nhằm tìm cách để giải chúng một cách hiệu quả hơn.

## Tài liệu

[1] H. Von Stackelberg, *The Theory of the Market Economy*. London: Oxford University Press, 1952.

[2] H. Von Stackelberg, *Market Structure and Equilibrium*. Berlin, Heidelberg: Springer Berlin Heidelberg, 2011.

[3] S. Dempe, *Nonconvex Optimization and Its Applications - Foundations of Bilevel Programming*. Dordrecht: Kluwer Academic Publisher, 2002.

[4] B. Colson, P. Marcotte, and G. Savard, "An overview of bilevel optimization," *Annals of Operations Research*, vol. 153, no. 1, pp. 235–256, 2007.

[5] J. Bracken and J. T. McGill, "Mathematical Programs with Optimization Problems in the Constraints," *Operations Research*, vol. 21, pp. 37–44, feb 1973.

[6] J. Bracken and J. T. McGill, "Defense Applications of Mathematical Programs with Optimization Problems in the Constraints," *Operations Research*, vol. 22, pp. 1086–1096, oct 1974.

[7] J. Bracken and J. T. McGill, "Production and marketing decisions with multiple objectives in a competitive environment," *Journal of Optimization Theory and Applications*, vol. 24, pp. 449–458, mar 1978.

[8] W. Candler and R. Norton, "Multilevel programming," tech. rep., World Bank Development Research Center, Washington D.C, 1977.

[9] R. G. Jeroslow, "The polynomial hierarchy and a simple model for competitive analysis," *Mathematical Programming*, vol. 32, pp. 146–164, jun 1985.

[10] MathWorks, "Matlab," 2016.

[11] W. Karush, *Minima of Functions of Several Variables with Inequalities as Side Constraints*. Msc thesis, University of Chicago, 1939.

[12] H. W. Kuhn and A. W. Tucker, "Nonlinear programming," in *Proceedings of 2nd Berkeley Symposium*, (Berkeley, CA), pp. 481–492, University of California Press, 1951.

[13] J. Löfberg, "YALMIP : A Toolbox for Modeling and Optimization in MATLAB," in *Proceedings of the CACSD Conference*, (Taipei, Taiwan), 2004.

[14] J. Löfberg, "YALMIP," 2017.

[15] R. M. Kovacevic, N. V. Vo, and J. Haunschmied, "Bilevel approaches for distributed DSM using internal individualized prices," in *2017 IEEE International Conference on Smart Grid Communications (SmartGridComm)*, pp. 521–526, IEEE, oct 2017.

[16] Destatis, "Destatis—statistisches bundesamt," 2017.

[17] G. Stryi-Hipp, "Grosol—studie zu großen solarwärmeanlagen," tech. rep., Bundesverband-Solarwirtschaft e.V, Berlin, 2007.

[18] T. Lübkert, M. Venzke, N. V. Vo, and V. Turau, "Understanding price functions to control domestic electric water heaters for demand response," *Computer Science - Research and Development*, vol. 33, pp. 81–92, feb 2018.
