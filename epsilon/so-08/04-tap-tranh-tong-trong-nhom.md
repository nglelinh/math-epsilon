---
layout: epsilon_article
issue_slug: "so-08"
slug: "04-tap-tranh-tong-trong-nhom"
section: "Toán học hiện đại"
title: "Tập tránh tổng trong nhóm"
author: "Terence Tao"
pages: "25–28"
year: 2016
lang: vi
permalink: /epsilon/so-08/tap-tranh-tong-trong-nhom/
---

*Terence Tao – UCLA, California, Mỹ*

*Trong số này, Epsilon trân trọng giới thiệu với độc giả một bài viết của nhà toán học Terence Tao, qua bản dịch của Trần Nam Dũng.*

Tôi và Vũ Hà Văn vừa đăng lên arXiv bài báo “tập tránh tổng trong nhóm” [1] (gửi đăng đến tạp chí Discrete Analysis), cùng với bài báo tổng quan đính kèm [2] (gửi đăng đến J. Comb.). Cho tập con $$A$$ của nhóm cộng tính $$G = (G, +)$$, ta định nghĩa $$\phi(A)$$ là lực lượng (số phần tử) của tập con $$B$$ lớn nhất của $$A$$ tránh tổng trong $$A$$ theo nghĩa mọi tổng $$b_1 + b_2$$ với $$b_1, b_2$$ là các phần tử phân biệt của $$B$$ nằm ngoài $$A$$. Ví dụ, nếu $$A$$ là chính nhóm đó thì $$\phi(A) = 1$$, vì không có hai phần tử nào của $$A$$ lại có thể có tổng là một cái gì đó nằm ngoài $$A$$. Một cách tổng quát, nếu $$A$$ là hợp của $$k$$ nhóm, thì $$\phi(A)$$ tối đa là bằng $$k$$ theo nguyên lý chuồng và thỏ.

Nếu $$G$$ là tập hợp các số nguyên, thì ta không có nhóm con thực sự nào, và ta có thể dự đoán rằng $$\phi(A)$$ sẽ tăng cùng với $$A$$. Ví dụ ta có kết quả đơn giản sau:

**Mệnh đề 1.** *Nếu $$A$$ là tập hợp gồm $$2^k$$ số tự nhiên thì $$\phi(A) > k$$.*

*Chứng minh:* Ta sử dụng lý luận của Ruzsa [3] vốn được dựa trên một lý luận cũ của Choi [4]. Gọi $$x_1$$ là phần tử lớn nhất của $$A$$, và sau đó một cách đệ quy, khi $$x_1, x_2, \dots, x_i$$ đã được chọn, gọi $$x_{i+1}$$ là phần tử lớn nhất trong $$A$$ không bằng $$x_1, x_2, \dots, x_i$$ sao cho $$x_{i+1} + x_j \notin A$$ với mọi $$j = 1, \dots, i$$, và kết thúc quá trình xây dựng này khi không tìm được một $$x_{i+1}$$ như vậy. Quá trình này sẽ cho chúng ta dãy $$x_1 > x_2 > \cdots > x_m$$ các phần tử trong $$A$$, tránh tổng trong $$A$$ và có tính chất với mọi $$y \in A$$, hoặc $$y$$ bằng với một trong các $$x_i$$, hoặc $$y + x_i \in A$$ với $$i$$ nào đó với $$x_i > y$$. Lặp lại quá trình này, ta thấy mọi $$y \in A$$ đều có dạng $$x_{i_1} - x_{i_2} - \cdots - x_{i_j}$$ với $$j \ge 1$$ nào đó và $$1 \le i_1 \le i_2 \le \cdots < i_j \le m$$. Số các biểu thức $$x_{i_1} - x_{i_2} - \cdots - x_{i_j}$$ tối đa là $$2^m - 1$$, do đó $$2^k \le 2^m - 1$$, từ đó $$m \ge k + 1$$. Vì $$\phi(A) \ge m$$ nên ta suy ra điều phải chứng minh.

Đặc biệt ta có $$\phi(A) \gg \log \lvert A \rvert$$ đối với các tập con $$A$$ của tập hợp các số nguyên. Ta có thể cải thiện cận dưới đơn giản này, nhưng sẽ rất tốt công sức. Cận dưới tốt nhất cho đến thời điểm hiện hiện nay là

$$\phi(A) \ge \log \lvert A \rvert (\log \log \lvert A \rvert)^{1/2 - o(1)}$$

một kết quả của Shao [5] (xây dựng dựa trên công trình trước đó của Sudakov, Szemeredi và Vu [6] và của Dousse [4]). Trong chiều ngược lại Ruzsa [3] đã xây dựng ví dụ một tập hợp $$A$$ lớn với $$\phi(A) \le \exp(O(\sqrt{\log \lvert A \rvert}))$$.

Sử dụng công cụ chuẩn của đồng cấu Freiman, các kết quả trên đấy cho số nguyên có thể mở rộng cho các nhóm abel không xoắn $$G$$. Trong bài báo của mình chúng tôi nghiên cứu trường hợp ngược lại khi $$G$$ là nhóm hữu hạn (nhưng vẫn abel). Trong bài báo này của Erdos [7] (mà trong đó đại lượng $$\phi(A)$$ lần đầu tiên được giới thiệu), câu hỏi sau đây được đặt ra: nếu $$A$$ là đủ lớn so với $$\phi(A)$$ thì có suy ra tồn tại hai phần tử $$x, y$$ thuộc $$A$$ sao cho $$x + y = 0$$ hay không? Chúng tôi đã tìm được những phản ví dụ đơn giản cho mệnh đề này. Ví dụ, nếu $$H$$ là một nhóm hữu hạn cộng tính tùy ý, khi đó tập hợp: $$A := [1 \bmod 7, 2 \bmod 7, 4 \bmod 7] \times H \subset (\mathbb{Z}/7\mathbb{Z}) \times H$$ có $$\phi(A) = 3$$ nhưng không có hai phần tử $$x, y \in A$$ nào có tổng bằng $$0$$; dạng ví dụ này vẫn đúng nếu thay $$7$$ bằng một số nguyên tố Mersenne lớn hơn, và ta có phản ví dụ trong $$\mathbb{Z}/2^n\mathbb{Z}$$ với $$n$$ lớn tùy ý. Tuy nhiên, theo hướng khẳng định, ta có thể chứng minh rằng câu trả lời cho câu hỏi của Erdös là khẳng định nếu $$\lvert G \rvert$$ không có ước nguyên tố nhỏ. Rõ hơn là

**Mệnh đề 2.** *Với mọi $$k \ge 1$$ tồn tại $$C \ge 1$$ sao cho nếu $$G$$ là nhóm abel hữu hạn có bậc không có ước nguyên tố nhỏ hơn hay bằng $$C$$ và $$A$$ là một tập con của $$G$$ có bậc ít lần là $$C$$ và $$\phi(A) \le k$$ thì tồn tại $$x, y \in A$$ sao cho $$x + y = 0$$.*

Có hai công cụ chính sử dụng để chứng minh kết quả này. Một là “bổ đề loại bỏ số học” được chứng minh bởi Kral, Serra và Vena [8]. Chú ý rằng điều kiện $$\phi(A) \le k$$ có nghĩa là với mọi các phần tử phân biệt $$x_1, \dots, x_{k+1} \in A$$, tồn tại một trong các phần tử $$x_i + x_j$$, $$1 \le i < j \le k+1$$, cũng nằm trong $$A$$. Một cách nôm na, bổ đề loại bỏ số học cho phép ta “gần như” có thể bỏ đi yêu cầu $$x_1, \dots, x_{k+1}$$ phân biệt, và điều này có nghĩa là từ $$x \in A$$ gần như có thể suy ra $$2x \in A$$. Phép đối xứng gần-vị tự này khi kết hợp với giả thiết rằng $$\lvert G \rvert$$ không có ước nguyên tố nhỏ sẽ cho rất nhiều sự “phân tán” trong hệ số Fourier của $$1_A$$ mà có thể được khai thác để chứng minh định lý.

Công cụ thứ hai là định lý cấu trúc dưới đây, là kết quả chính của bài báo của chúng tôi, và đi đường theo hướng phân loại các tập con $$A$$ với $$\phi(A)$$ nhỏ:

**Mệnh đề 3.** *Cho $$A$$ là tập con hữu hạn của một nhóm cộng tính $$G$$ bất kỳ với $$\phi(A) \le k$$. Khi đó tìm được các nhóm con hữu hạn $$H_1, H_2, \dots, H_m$$ với $$m \le k$$ sao cho $$\lvert A \cap H_i \rvert \gg_k \lvert H_i \rvert$$ và $$\lvert A \setminus (H_1 \cup \cdots \cup H_m) \rvert \ll_k 1$$. Hơn nữa, nếu $$m = k$$ thì tập ngoại lệ $$A \setminus (H_1 \cup \cdots \cup H_m)$$ bằng rỗng.*

Một cách nôm na, định lý này chỉ ra rằng ví dụ về hợp của $$k$$ nhóm con nói trước đó dường như là ví dụ “duy nhất” của các tập hợp $$A$$ với $$\phi(A) \le k$$ theo mô-đu-lô bổ sung vài tập con ngoại lệ nhỏ và vài sự làm tốt của các nhóm con cho các tập con dày.

Định lý này có màu sắc của các định lý đảo khác trong tổ hợp cộng tính như định lý Freiman và quả thật là ta có thể sử dụng định lý Freiman (và các công cụ liên quan như định lý Balog-Szemeredi để thu được một cách dễ dàng phương án yếu của định lý này. Thật vậy, nếu không có tập tránh tổng của $$A$$ bậc $$k + 1$$ thì tỷ lệ $$\gg_k 1$$ của tất cả các cặp $$a, b$$ trong $$A$$ phải có tổng cũng nằm trong $$A$$ (ngược lại ta có thể lấy $$k + 1$$ phần tử ngẫu nhiên của $$A$$ và chúng sẽ tránh tổng trong $$A$$ với xác suất dương). Từ điều này và định lý Balog-Szemeredi và định lý Freiman (trong mọi nhóm abel, được chứng minh bởi Green và Ruzsa [10]), ta thấy rằng $$A$$ phải “cân xứng” với “đối tập cấp số” (“coset progression”) $$H + P$$ của rank chặn trên. Sau đó ta có thể khử thành phần không xoắn $$P$$ của đối tập cấp số này bằng một số phương pháp (ví dụ sử dụng các phương án của lý luận trong mệnh đề 1), với kết quả cuối cùng mà người ta có thể xác định vị trí nhóm $$H_1$$ hữu hạn có phần giao lớn với $$A$$.

Từ điểm này sẽ hấp dẫn nếu loại bỏ $$H_1$$ khỏi $$A$$ và lặp lại. Nhưng ta sẽ gặp một khó khăn kỹ thuật là loại bỏ một tập hợp như $$H_1$$ khỏi $$A$$ có thể làm thay đổi đại lượng $$\phi(A)$$ theo một cách không thể dự đoán được, vì thế ta vẫn cần phải giữ $$H_1$$ lại khi phân tích tập thặng dư $$A \setminus H_1$$. Khó khăn thứ hai là tập hợp $$A \setminus H_1$$ có thể là nhỏ hơn đáng kể so với $$A$$ và $$H_1$$ nhưng vẫn còn lớn theo nghĩa tuyệt đối, do đó nói riêng thì mọi số hạng sai số có kích thước chặn trên bởi $$\epsilon \lvert A \rvert$$ với $$\epsilon$$ nhỏ có thể vẫn lớn so với tập thặng dư $$A \setminus H_1$$, và do đó số hạng sai số đó là không chấp nhận được. Ta có thể vượt qua được những khó khăn này nếu trước tiên ta thực hiện bước tiền “chuẩn hóa” của nhóm $$H_1$$, để cho tập thặng dư không giao với mọi đối tập của $$H_1$$ quá nhiều. Các lý luận còn trở nên phức tạp hơn khi ta bắt đầu loại bỏ nhiều hơn một trong các nhóm $$H_1, \dots, H_i$$ từ $$A$$ và phân tích tập thặng dư $$A \setminus (H_1 \cup \cdots \cup H_m)$$; thật vậy quá trình “quản lý epsilon” liên quan sẽ trở nên phức tạp đến nỗi mà chúng ta buộc phải sử dụng cách phát biểu phân tích không tiêu chuẩn của bài toán để giữ độ phức tạp của các lý luận ở mức chấp nhận được (xem bài viết blog trước của tôi về chủ đề này [11]). Một nhược điểm của cách làm như vậy là chúng ta không có giới hạn hiệu quả cho các hằng số trong định lý chính của chúng tôi; sẽ thú vị để có được một nó sẽ được một chứng minh trực tiếp hơn cho định lý của chúng tôi mà có thể sẽ dẫn đến giới hạn hiệu quả.

## Tài liệu tham khảo

[1] <http://arxiv.org/abs/1603.03068>

[2] <http://arxiv.org/abs/1603.03071>

[3] Imre Z. Ruzsa, *Sum-Avoiding Subsets*, The Ramanujan Journal, March 2005, Volume 9, Issue 1, pp 77-82.

[4] Choi, S. L. G. *On a combinatorial problem in number theory*. Proc. London Math. Soc. (3) 23 (1971), 629–642.

[5] Shao, Xuancheng *Finding linear patterns of complexity one*. Int. Math. Res. Not. IMRN 2015, no. 9, 2311–2327.

[6] Sudakov, B.; Szemerédi, E.; Vu, V. H. *On a question of Erdős and Moser*. Duke Math. J. 129 (2005), no. 1, 129–155.

[7] Erdős, P. *Extremal problems in number theory*. 1965 Proc. Sympos. Pure Math., Vol. VIII pp. 181–189 Amer. Math. Soc., Providence, R.I.

[8] Král', Daniel; Serra, Oriol; Vena, Lluís *On the removal lemma for linear systems over abelian groups*. European J. Combin. 34 (2013), no. 2, 248–259.

[9] Freiman theorem

[10] Green, Ben; Ruzsa, Imre Z. *Freiman’s theorem in an arbitrary abelian group*. J. Lond. Math. Soc. (2) 75 (2007), no. 1, 163–175.

[11] <https://terrytao.wordpress.com/2007/06/25/ultrafilters-nonstandard-analysis-and-epsilon-management/>
