---
layout: epsilon_article
issue_slug: "so-13"
slug: "17-dinh-ly-van-der-waerden-ve-cap-so-cong-va-mot-so-tong-quat-hoa"
section: "Tổ hợp"
title: "Định lý Van Der Waerden về cấp số cộng và một số tổng quát hóa"
author: "M. A. Lukomskaia (Hoàng Đức Tân dịch)"
pages: "205–208"
year: 2017
lang: vi
permalink: /epsilon/so-13/dinh-ly-van-der-waerden-ve-cap-so-cong-va-mot-so-tong-quat-hoa/
---

**Tác giả:** M. A. Lukomskaia  
**Người dịch:** Hoàng Đức Tân

---

Định lý Van der Waerden được phát biểu như sau:

**Định lý 1.** Đối với mọi cặp số tự nhiên $$k, l$$ luôn tồn tại số tự nhiên $$n(k, l)$$ sao cho nếu một đoạn bất kỳ của dãy số tự nhiên có độ dài $$n(k, l)$$ được phân chia theo một phương pháp bất kỳ thành $$k$$ lớp thì sẽ có ít nhất một lớp trong $$k$$ lớp đó chứa một cấp số cộng có độ dài $$l$$.

Ta sẽ chứng minh định lý tổng quát hơn định lý trên:

**Định lý 2.** Cho trước một dãy vô hạn các số tự nhiên nào đó:

$$t_1, t_2, \dots, t_q, \dots \qquad (1)$$

Đối với mỗi cặp số tự nhiên $$k, l$$ luôn tồn tại một số tự nhiên $$n(k, l)$$ sao cho nếu một đoạn bất kỳ của dãy số tự nhiên có độ dài $$n(k, l)$$ được phân chia theo một phương pháp bất kỳ thành $$k$$ lớp thì sẽ có ít nhất một lớp mà trong đó ta luôn tìm được $$l$$ số $$c_1, c_2, \dots, c_l$$ thỏa mãn điều kiện:

$$(c_2 - c_1) : (c_3 - c_2) : \dots : (c_l - c_{l-1}) = t_1 : t_2 : \dots : t_{l-1}.$$

Ta gọi ngắn gọn $$l$$ số đó tạo thành một **cấp số cộng tổng quát** có độ dài $$l$$ được tạo ra bởi dãy số $$(1)$$. Định lý Van der Waerden là trường hợp riêng khi $$t_1 = t_2 = \dots = t_q = \dots = 1$$. (Chứng minh thông báo cho Viện sĩ A. Ya. Khinchin trong cuốn *Ba viên ngọc trong lý thuyết số* là trường hợp riêng của chứng minh này.)

**Chứng minh.** Ta chứng minh định lý bằng phương pháp quy nạp toán học theo $$l$$: giả sử định lý đúng với một $$l \ge 2$$ nào đó và mọi $$k$$, ta cần chứng minh định lý cũng đúng với $$l + 1$$ và mọi $$k$$.

Trước tiên đặt $$t_1 = 1$$ (sau này sẽ bỏ ràng buộc này). Với $$l = 2$$ và mọi $$k$$, định lý hiển nhiên đúng với $$n(k, 2) = k + 1$$. Giả sử định lý đúng với $$l \ge 2$$ và mọi $$k$$. Đặt:

$$q_0 = 1, \quad n_0 = n(k, l), \quad q_s = (1 + t_l) n_{s-1} q_{s-1}, \quad n_s = n\left(k^{q_s}, l\right) > 0. \qquad (2)$$

Ta chứng minh có thể chọn $$n(k, l + 1) = q_k$$.

Giả sử đoạn $$\Delta$$ của dãy số tự nhiên có độ dài $$q_k$$ được phân chia thành $$k$$ lớp. Hai số $$a, b \in \Delta$$ được gọi là cùng loại (viết $$a \sim b$$) nếu chúng cùng nằm trong một lớp. Hai đoạn $$\Delta'(a, a + 1, \dots, a + r)$$ và $$\Delta''(a', a' + 1, \dots, a' + r)$$ cùng độ dài trong $$\Delta$$ gọi là cùng loại (viết $$\Delta' \sim \Delta''$$) nếu $$a + j \sim a' + j$$ với mọi $$j = 0, 1, \dots, r$$. Số loại khác nhau của các đoạn độ dài $$m$$ là $$k^m$$.

Vì $$q_k = (1 + t_l) n_{k-1} q_{k-1}$$, đoạn $$\Delta$$ gồm phần bên trái là dãy $$n_{k-1}$$ đoạn độ dài $$q_{k-1}$$ và phần bên phải là dãy $$t_l n_{k-1}$$ đoạn độ dài $$q_{k-1}$$. Theo định nghĩa $$n_{k-1}$$, phần bên trái của $$\Delta$$ chứa một cấp số cộng tổng quát gồm $$l$$ đoạn cùng loại $$\Delta_1, \Delta_2, \dots, \Delta_l$$ độ dài $$q_{k-1}$$, với khoảng cách giữa các đầu mút trái của hai đoạn kề nhau là $$d_1, d_1 t_2, \dots, d_1 t_{l-1}$$. Gắn thêm phần tử thứ $$l + 1$$ là $$\Delta_{l+1}$$ (cách $$\Delta_l$$ một khoảng $$d_1 t_l$$, vẫn nằm trong $$\Delta$$).

Tiếp tục quá trình này trên mỗi đoạn $$\Delta_{i_1}$$ ($$1 \le i_1 \le l + 1$$) và lặp lại $$k$$ lần, ở bước cuối cùng ta nhận được các đoạn độ dài $$q_0 = 1$$ (tức là các số đơn lẻ) ký hiệu $$\Delta_{i_1 i_2 \dots i_k}$$ ($$1 \le i_1, \dots, i_k \le l + 1$$). Với $$1 \le s \le k$$ và $$1 \le i_r, i_r' \le l$$ ($$1 \le r \le s$$) ta có:

$$\Delta_{i_1 i_2 \dots i_s} \sim \Delta_{i_1' i_2' \dots i_s'}. \qquad (3)$$

Từ đó suy ra hai nhận xét quan trọng:
1. Với $$1 \le s \le k$$, $$1 \le i_r, i_r' \le l$$ ($$1 \le r \le s$$) và $$1 \le i_m \le l + 1$$ ($$s + 1 \le m \le k$$):
   $$\Delta_{i_1 \dots i_s i_{s+1} \dots i_k} \sim \Delta_{i_1' \dots i_s' i_{s+1} \dots i_k}. \qquad (4)$$
2. Với $$s \le k$$, $$i_s \le l$$, $$i_s' = i_s + 1$$:
   $$\Delta_{i_1 \dots i_{s-1} i_s' i_{s+1} \dots i_k} - \Delta_{i_1 \dots i_{s-1} i_s i_{s+1} \dots i_k} = d_s t_{i_s}. \qquad (5)$$

Đặt $$l' = l + 1$$. Xét $$k + 1$$ số:

$$a_r = \Delta_{\underbrace{1\dots 1}_{r}\underbrace{l'\dots l'}_{k-r}}, \qquad r = 0, 1, \dots, k. \qquad (6)$$

Theo nguyên lý Dirichlet, tồn tại $$0 \le r < s \le k$$ sao cho $$a_r$$ và $$a_s$$ cùng một lớp:

$$\Delta_{\underbrace{1\dots 1}_{r}\underbrace{l'\dots l'}_{k-r}} \sim \Delta_{\underbrace{1\dots 1}_{s}\underbrace{l'\dots l'}_{k-s}}. \qquad (7)$$

Xét $$l' = l + 1$$ số sau ($$1 \le i \le l'$$):

$$c_i = \Delta_{\underbrace{1\dots 1}_{r}\underbrace{i\dots i}_{s-r}\underbrace{l'\dots l'}_{k-s}}. \qquad (8)$$

Ta thấy $$c_{l'} = a_r \sim a_s = c_1$$ theo $$(7)$$, và tất cả các số $$c_i$$ ($$i < l'$$) đều cùng loại với $$c_1$$ theo $$(4)$$. Vậy cả $$l + 1$$ số $$c_1, \dots, c_{l'}$$ cùng nằm trong một lớp.

Hơn nữa, với $$i' = i + 1$$, xét các số trung gian $$c_{i, m} = \Delta_{\underbrace{1\dots 1}_{r}\underbrace{i'\dots i'}_{m}\underbrace{i\dots i}_{s-r-m}\underbrace{l'\dots l'}_{k-s}}$$ ($$0 \le m \le s - r$$). Ta có:

$$c_{i+1} - c_i = \sum_{m=1}^{s-r} (c_{i,m} - c_{i,m-1}) = \left(\sum_{m=1}^{s-r} d_{r+m}\right) t_i.$$

Vì $$\sum_{m=1}^{s-r} d_{r+m}$$ không phụ thuộc vào $$i$$, nên:

$$(c_2 - c_1) : (c_3 - c_2) : \dots : (c_{l'} - c_l) = 1 : t_2 : \dots : t_l.$$

Nếu $$t_1 \neq 1$$, xét dãy $$1, t_1, t_2, \dots, t_q, \dots$$; khi đó $$l + 1$$ số $$c_1, c_2, \dots, c_{l+1}$$ chứa $$l$$ số $$c_2, c_3, \dots, c_{l+1}$$ tạo thành cấp số cộng tổng quát có độ dài $$l$$ ứng với dãy $$(1)$$ cùng nằm trong một lớp. Định lý được chứng minh hoàn toàn.

---

**Thông tin liên hệ dịch giả:** Hoàng Đức Tân (`hdtan54@gmail.com`) — Số 3, Hẻm 147/89/29 phố Tân Mai, quận Hoàng Mai, Hà Nội.
