---
layout: epsilon_article
issue_slug: "so-13"
slug: "05-kiem-chung-la-mo-hinh"
section: "Khoa học máy tính"
title: "Kiểm chứng là mô hình"
author: "Trần Thanh Hải"
pages: "37–42"
year: 2017
lang: vi
permalink: /epsilon/so-13/kiem-chung-la-mo-hinh/
---

*Trần Thanh Hải (Vienna, Áo)*

**Giới thiệu.** Kiểm chứng là mô hình (*model checking*) là một trong những phương pháp phổ biến nhất để xác định tính đúng đắn của hệ thống. Ý tưởng của phương pháp này rất dễ hiểu và hiện thực hóa: hệ thống được biểu diễn bằng máy chuyển trạng thái, các trạng thái có thể tồn tại được sinh ra và kiểm tra. Sự bùng nổ tổ hợp các trạng thái là khuyết điểm lớn nhất của phương pháp này. Trong bài báo này, chúng tôi trình bày hướng tiếp cận trừu tượng hóa (*abstraction*) để vượt qua trở ngại này.

## 1. Chứng minh tính đúng đắn của hệ thống

Lỗi là một phần không thể tránh khỏi trong quá trình phát triển các hệ thống máy tính. Tổ chức NIST (viết tắt của US National Institute of Standards and Technology) ước tính các lỗi lập trình và thuật toán gây ra thiệt hại khoảng 60 tỉ đô la mỗi năm cho nền kinh tế Mỹ [7]. Ngoài ra, các kỹ sư phần mềm có thể dành tới một nửa quãng thời gian làm việc để sửa lỗi. Thực ra, ngay từ thuở ban đầu của máy tính, cộng đồng nghiên cứu đã phát triển nhiều phương pháp để đánh giá tính đúng đắn của chương trình. Hai phương pháp phổ biến để đảm bảo rằng chương trình không có lỗi là viết một chứng minh thông thường dựa trên các định lý và viết một chứng minh bằng cách liệt kê. Dưới đây, chúng ta sẽ cùng nhìn lại ưu khuyết điểm của hai phương pháp này.

Viết một chứng minh toán học là cách thức tin cậy nhất để đảm bảo tính đúng đắn của một hệ thống (bao gồm thuật toán, phần cứng và phần mềm). Tuy nhiên, viết một chứng minh hoàn chỉnh là một việc không hề dễ dàng vì nó đòi hỏi rất nhiều công sức và kiến thức. Khó khăn đầu tiên là làm cách nào để biểu diễn hệ thống một cách đơn giản. Nếu phải xem xét toàn bộ các yếu tố như sự giới hạn về tài nguyên, sự tương tác giữa các hệ thống với con người, các tính chất mà hệ thống nên có... thì hiện tại chúng ta vẫn chưa có một cách biểu diễn tiện lợi và chính xác. Do đó, ở đây chúng ta chỉ bàn về các cách tiếp cận dựa trên ngôn ngữ tự nhiên, mã giả và luận lý.

Mã giả (*pseudocode*) và ngôn ngữ tự nhiên hiện được sử dụng rộng rãi để mô tả và chứng minh tính đúng đắn (một lớp) hành vi của hệ thống. Tuy nhiên, kiểm tra các lập luận được trình bày bằng mã giả và ngôn ngữ tự nhiên không hề dễ dàng. Ngay cả ở những công bố khoa học có ảnh hưởng lớn trong lĩnh vực khoa học máy tính, vẫn có những sai sót trong chứng minh chỉ được phát hiện sau nhiều năm. Các yếu tố như bất đồng bộ (*asynchrony*), tổ hợp các kịch bản hoạt động... gây ra nhiều khó khăn trong việc kiểm tra các lập luận chứng minh, ngay cả đối với các chuyên gia [5].

Để việc kiểm tra chứng minh trở nên dễ dàng hơn, các hệ thống chứng minh với sự hỗ trợ của máy tính (hoàn toàn tự động hoặc cần tương tác với người) đã được phát triển. Các sản phẩm tiêu biểu như Coq, Isabelle, SMT solvers (CVC4, Z3...) đã được áp dụng thành công trong nhiều dự án của giới khoa học lẫn giới công nghiệp. Các công cụ này cho phép người dùng biểu diễn hệ thống dưới dạng các công thức luận lý (*logical formulas*) và hỗ trợ các phép suy diễn (*inference rules*) để kiểm tra tính đúng đắn của các bước chứng minh (hay định lý). Tuy nhiên, vì mới chỉ được phát triển khoảng vài chục năm gần đây nên các công cụ chứng minh chỉ hỗ trợ một số tiên đề trong vài lĩnh vực hẹp của toán học. Một khó khăn khác là không tồn tại một thuật toán (*undecidable problem*) để tự động tìm ra chứng minh cho một công thức toán học bất kỳ. Do vậy, viết một chứng minh hoàn chỉnh với sự hỗ trợ của máy tính vẫn đòi hỏi rất nhiều công sức, trí tuệ và đặc biệt là thời gian [8].

Trong nhiều trường hợp, viết một chứng minh hoàn chỉnh là điều gần như không thể, ví dụ như cho các thuật toán phân tán (*distributed algorithms*). Các kỹ sư tại Amazon đã thử sử dụng một công cụ hỗ trợ chứng minh là TLAPS trong các dự án của họ. Tuy nhiên, sau cùng họ đành phải bỏ cuộc và nghi ngờ tính khả thi của việc viết một chứng minh đầy đủ trong các dự án tiếp theo của họ [6].

Do những khó khăn trên, việc tồn tại một hướng tiếp cận đơn giản trở nên rất quan trọng. Qua quan sát, các nhà khoa học máy tính nhận ra nếu khi biểu diễn hệ thống bằng một máy trạng thái thì số trạng thái có thể tồn tại cũng không phải quá nhiều, từ vài ngàn trở lên. Kiểm tra hết toàn bộ những trường hợp là không khả thi với con người; tuy nhiên với sự phát triển mạnh mẽ của máy tính thì ý tưởng này dần trở thành hiện thực. Đầu những năm 1980, Edmund M. Clarke, E. Allen Emerson và Joseph Sifakis đã lần đầu thành công trong việc hoàn thiện hệ thống lý thuyết và phát triển các công cụ dựa trên ý tưởng liệt kê [4].[^1] Đối với người sử dụng, ngoài việc mô hình hóa hệ thống và các tính chất mong đợi thành những công thức luận lý (như khi viết chứng minh với sự hỗ trợ của máy tính) thì gần như tất cả những gì họ cần làm là nhấp vài nút đơn giản để chạy chương trình và đợi kết quả máy tính trả về. Hướng tiếp cận dựa trên liệt kê được đặt tên là *kiểm chứng là mô hình* (*model checking*). Ý nghĩa của tên gọi này là kiểm chứng xem một hệ thống có phải là một mô hình (*model* — thuật ngữ trong ngành luận lý) của một công thức luận lý (dùng để biểu diễn các tính chất của hệ thống). Dĩ nhiên, khuyết điểm lớn nhất của phương pháp này là sự bùng nổ không gian trạng thái. Để vượt qua trở ngại này, nhiều hướng giải quyết đã được đề xuất: trừu tượng hóa (*abstraction*), biểu diễn với biểu tượng (*symbolic representation*)... Nhờ các cải tiến trên, kiểm chứng là mô hình đã được sử dụng rộng rãi để chứng minh tính đúng đắn của các hệ thống phần cứng lẫn phần mềm.

Trong những phần tiếp theo, chúng ta sẽ lần lượt tìm hiểu kỹ hơn về kiểm chứng là mô hình và trừu tượng hóa.

## 2. Kiểm chứng là mô hình

Từ những năm 1980, các thuật toán kiểm chứng là mô hình đã lần lượt được giới thiệu. Các thuật toán này thường dựa trên cách biểu diễn hệ thống bằng những công thức trong luận lý với thì. Để áp dụng các thuật toán này, chúng ta cần trải qua 3 bước [4]:

- **Mô hình hóa:** Người dùng biểu diễn hệ thống theo chuẩn đầu vào của thuật toán. Hệ thống có thể biểu diễn bằng máy automata hoặc một công thức luận lý với thì. Đôi khi, chúng ta cần phải loại bỏ các thông tin không cần thiết trong quá trình mô hình hóa.
- **Đặc tả:** Người dùng mô tả các tính chất về hành vi của hệ thống. Thông thường, các tính chất được biểu diễn bằng một loại ngôn ngữ với thì như CTL, LTL hay TLA+.
- **Kiểm chứng:** Các phần mềm kiểm chứng sẽ tự động sản sinh và kiểm tra các trạng thái có thể tồn tại. Tuy nhiên, đôi khi người dùng cần phải tham gia vào để lựa chọn loại trừu tượng hóa, phân tích kết quả trả về...

```java
import java.util.Random;
public class Rand {
  public static void main (String[] args) {
    Random random = new Random(42);
    // (1)
    int a = random.nextInt(2);
    // (2)
    System.out.println("a=" + a);
    // ... lots of code here
    int b = random.nextInt(3);
    // (3)
    System.out.println("b=" + b);
    int c = a/(b+a-2);
    // (4)
    System.out.println("c=" + c);
  }
}
```

*Hình 1: Chương trình Java minh họa [2].*

Chúng ta hãy cùng xem xét đoạn mã nguồn như trong Hình 1. Công cụ kiểm chứng Java PathFinder sẽ sản sinh ra các trường hợp thực thi như trong Hình 2. Dựa vào đó, chúng ta dễ dàng kiểm tra rằng có một trường hợp $$c < 0$$ và có lỗi xảy ra do thực hiện phép chia bằng 0.[^2] Dễ thấy rằng, nếu hai biến $$a, b$$ chỉ là hai số ngẫu nhiên kiểu `Int` thì chúng ta sẽ có $$2^{64}$$ trường hợp cần xem xét.

![Hình 2: Các trạng thái được sản sinh bởi chương trình Java PathFinder](/public/epsilon/so-13/figures/fig05-1.svg)

Một ưu điểm khác của phương pháp này là cho phép chúng ta giải thích nguyên nhân lỗi một cách trực quan và sinh động. Ví dụ như khi giải thích lỗi chia cho 0 của chương trình Java trên, công cụ kiểm chứng hoàn toàn có thể đưa ra một trường hợp cụ thể là $$a = b = 1$$.

Mặc dù ý tưởng của phương pháp kiểm chứng là mô hình rất đơn giản và gặp khó khăn về số trạng thái cần kiểm tra, hướng tiếp cận này đã giải quyết thành công nhiều vấn đề trong các dự án của giới khoa học và giới công nghiệp. Các ví dụ tiêu biểu như [1]:

- Sự cố gián đoạn mạng viễn thông AT&T: lỗi biên dịch câu lệnh `break` trong ngôn ngữ C.
- Vỡ phi thuyền Ariane 5: lỗi ép kiểu `float` sang kiểu `int`.
- Bộ vi điều khiển Pentium FDIV: lỗi liên quan tới phép chia số thực.

## 3. Trừu tượng hóa

Trừu tượng hóa là một phương pháp phổ biến để vượt qua những khó khăn do sự bùng nổ tổ hợp các trạng thái gây nên [4]. Ý tưởng cơ bản của trừu tượng hóa là thay vì xem xét không gian trạng thái hiện có, chúng ta sẽ tìm và xem xét một không gian trạng thái nhỏ hơn. Ta sử dụng các ký hiệu $$S$$ để chỉ không gian hiện tại và $$\hat{S}$$ để chỉ không gian nhỏ hơn. $$S$$ và $$\hat{S}$$ còn thường được gọi là không gian cụ thể (*concrete*) và không gian trừu tượng (*abstract*). Ta ký hiệu $$s, \hat{s}$$ lần lượt là một trạng thái trong $$S, \hat{S}$$. Việc chuyển đổi giữa hai không gian $$S$$ và $$\hat{S}$$ được xác định dựa trên hai hàm $$f : S \to \hat{S}$$ và $$g : \hat{S} \to S$$. Do $$\hat{S}$$ là không gian nhỏ hơn nên nhiều trạng thái cụ thể $$s_1, s_2$$ hoàn toàn có thể được ánh xạ vào một trạng thái trừu tượng $$\hat{s}$$. Có nhiều cách khác nhau để xác định $$\hat{S}, f, g$$ nhưng tất cả đều phải đảm bảo yếu tố vững chắc (*soundness*):

- Nếu tồn tại lỗi trên không gian $$S$$ thì phải tồn tại một lỗi tương ứng trên không gian $$\hat{S}$$.

Điều ngược lại hay tính toàn bộ (*completeness*) không quá quan trọng. Thực ra, trong rất nhiều trường hợp, chúng ta hoàn toàn không thể tìm được $$\hat{S}, f, g$$ đảm bảo cả hai tính chất vững chắc và toàn bộ.

Mỗi loại trừu tượng hóa thường chỉ phù hợp với một số hệ thống và tính chất nhất định. Hiện tại, nhiều phương pháp trừu tượng hóa đã được đề xuất. Dưới đây chúng ta sẽ xem xét phương pháp trừu tượng hóa với vị từ.

### 3.1. Trừu tượng hóa với vị từ

Trừu tượng hóa với vị từ (*predicate*) là một trong những hướng tiếp cận mạnh nhất hiện nay để vượt qua sự bùng nổ không gian trạng thái [3]. Các vị từ được dùng để trừu tượng hóa các biến dữ liệu của chương trình ban đầu và được xem như một biến `bool` của chương trình trừu tượng. Tập các vị từ sẽ thể hiện mối quan hệ giữa các biến dữ liệu trong chương trình ban đầu. Như vậy, ta có $$\hat{S} = \{p_1, \dots, p_k\}$$ với $$p_i$$ là các vị từ được chọn. Hai hàm $$f$$ và $$g$$ sẽ được xây dựng dựa trên mối quan hệ tồn tại như sau:

- Nếu $$s$$ là một trạng thái bắt đầu trong $$S$$ thì $$f(s)$$ phải là một trạng thái bắt đầu trong $$\hat{S}$$.
- Nếu tồn tại một phép chuyển trạng thái từ $$s_1$$ tới $$s_2$$ trong $$S$$ thì tồn tại một phép chuyển trạng thái từ $$f(s_1)$$ tới $$f(s_2)$$ trong $$\hat{S}$$.

Ví dụ với chương trình Java trong Hình 1, chúng ta có thể sử dụng vị từ $$(p_0, a = b)$$ để kiểm tra lỗi chia cho 0. Nếu $$p_0 = \text{TRUE}$$, chúng ta biết rằng trường hợp chia cho 0 sẽ xảy ra. Để giới hạn các giá trị mà $$a, b, c$$ có thể nhận, chúng ta có thể sử dụng các vị từ sau:

$$p_1:\; a \ge 0, \qquad p_2:\; a < 2$$
$$p_3:\; b \ge 0, \qquad p_4:\; b < 2$$
$$p_5:\; c \ge -2^{32} + 1, \qquad p_6:\; c < 2^{32}$$

Điều đáng quan tâm là khi chúng ta thay đổi giá trị mà $$a, b$$ có thể nhận thành toàn bộ các số có kiểu `Int`, để kiểm chứng trường hợp có xảy ra $$c = 0$$ hay không, ta chỉ cần thay đổi các vị từ $$p_1, p_2, p_3, p_4$$ thành:

$$p_1':\; a \ge -2^{32} + 1, \qquad p_2':\; a < 2^{32}$$
$$p_3':\; b \ge -2^{32} + 1, \qquad p_4':\; b < 2^{32}$$

và như thế không gian trạng thái trừu tượng của chúng ta vẫn chỉ có $$2^7$$ trạng thái dù không gian trạng thái ban đầu đã tăng thành $$(2^{32})^3$$.

Dễ thấy rằng, việc chọn lựa vị từ đóng vai trò rất quan trọng vì chúng sẽ được dùng để chứng minh tính chất của hệ thống và chúng cũng quyết định số lượng trạng thái. Trước đây, người dùng sẽ phải tự cung cấp các vị từ phù hợp cho các chương trình kiểm chứng. Hiện nay, trong nhiều trường hợp, các chương trình đã có thể tự động tìm kiếm các vị từ phù hợp để chứng minh tính chất mong muốn [3].

## 4. Tổng kết

Kiểm chứng là mô hình là một phương pháp tự động để chứng minh tính đúng đắn của chương trình. Liệt kê và kiểm tra tất cả các trạng thái có thể xảy ra là ý tưởng chính của phương pháp này. Tuy nhiên, khuyết điểm của nó là không phù hợp với các hệ thống có quá nhiều hoặc vô hạn trạng thái. Trừu tượng hóa là một phương pháp phổ biến để vượt qua khuyết điểm trên. Tuy nhiên, mỗi phương pháp trừu tượng hóa chỉ phù hợp với một lớp hệ thống và tính chất nhất định. Việc phát triển thêm nhiều hướng tiếp cận để giảm thiểu sự bùng nổ không gian trạng thái là một trong những hướng nghiên cứu quan trọng của lĩnh vực kiểm chứng hệ thống.

## Tài liệu tham khảo

1. *Introduction to model checking*, `https://moves.rwth-aachen.de/teaching/ss-15/introduction-to-model-checking`. Accessed: 2017-01-30.
2. *Java PathFinder*, `http://babelfish.arc.nasa.gov/trac/jpf`. Accessed: 2017-01-30.
3. Edmund Clarke, Orna Grumberg, Somesh Jha, Yuan Lu, and Helmut Veith, *Counterexample-guided abstraction refinement*, in *International Conference on Computer Aided Verification*, pp. 154–169, Springer, 2000.
4. Edmund M. Clarke, Orna Grumberg, and Doron Peled, *Model checking*, MIT Press, 1999.
5. Leslie Lamport, *Specifying systems: the TLA+ language and tools for hardware and software engineers*, Addison-Wesley Longman Publishing Co., Inc., 2002.
6. Chris Newcombe, Tim Rath, Fan Zhang, Bogdan Munteanu, Marc Brooker, and Michael Deardeuff, *How Amazon Web Services uses formal methods*, Communications of the ACM, 58(4):66–73, 2015.
7. Michael Newman, *Software errors cost US economy \\$59.5 billion annually*, NIST Assesses Technical Needs of Industry to Improve Software-Testing, 2002.
8. Natarajan Shankar, *Automated deduction for verification*, ACM Computing Surveys (CSUR), 41(4):20, 2009.

[^1]: Vào năm 2007, cả 3 nhà khoa học Edmund M. Clarke, E. Allen Emerson và Joseph Sifakis đã đều được trao tặng giải thưởng Alan Turing cho những đóng góp của họ trong việc phát triển phương pháp kiểm chứng hệ thống.
[^2]: Ở đây, chúng ta chỉ tập trung minh họa ý tưởng của kiểm chứng với mô hình nên không bàn tới việc mô hình hóa hệ thống và đặc tả tính chất như thế nào với Java PathFinder.
