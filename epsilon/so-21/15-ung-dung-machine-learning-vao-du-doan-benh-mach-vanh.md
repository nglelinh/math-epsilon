---
layout: epsilon_article
issue_slug: "so-21"
slug: "15-ung-dung-machine-learning-vao-du-doan-benh-mach-vanh"
section: "Toán học ứng dụng"
title: "Ứng dụng Machine Learning vào dự báo bệnh mạch vành"
author: "Nguyễn Duy Khuê (Bệnh viện Trường ĐHYD Cần Thơ), Henry Tran (The Pennsylvania State University)"
pages: "185–188"
year: 2022
lang: vi
permalink: /epsilon/so-21/15-ung-dung-machine-learning-vao-du-doan-benh-mach-vanh/
---

## Tổng quan

Hiện nay, kỷ nguyên công nghệ số được xem là một trong những xu hướng của thời đại, tác động đối với mọi lĩnh vực. Trong đó, lĩnh vực y tế cũng chịu tác động và còn nhiều tiềm năng chưa được khai phá cũng như việc ứng dụng các kỹ thuật khoa học trong cuộc cách mạng 4.0. Điển hình như hiện nay là sự bùng nổ thuật ngữ trí tuệ nhân tạo (AI), một ví dụ điển hình của lĩnh vực này là Robot can thiệp mạch vành nhờ vào sự phát triển của thuật toán *Machine Learning*.

*Machine Learning* là một chuyên ngành nhỏ của AI có rất nhiều thuật toán ứng dụng như: Linear Regression, Logistic Regression, Neural networks, Random Forest,... nó có chức năng tự học hỏi dựa trên dữ liệu đưa vào mà không phải lập trình sẵn. Cùng theo thời gian, bước tiến mới của Machine Learning là xử lý các dữ liệu khổng lồ như việc phân tích điểm khác biệt trong giọng nói của một người, đặc điểm nhận dạng trên một bức ảnh giải phẫu bệnh để đưa ra chẩn đoán bệnh, hay những bất thường trên siêu âm tim để gợi ý cho các bác sĩ lâm sàng — đó là lúc ra đời lĩnh vực Deep Learning. Hay thậm chí Deep Learning có thể tự đưa ra các gợi ý điều trị thuốc và tư vấn chế độ dinh dưỡng, dự phòng bệnh cho từng đối tượng bệnh nhân.

---

## 1. Phân tích dữ liệu trên các công cụ *Machine Learning*

Điều đặc biệt hiện nay, Deep Learning ứng dụng trong lĩnh vực khoa học sức khỏe nói chung còn nhiều hạn chế và còn bỏ ngỏ. Lý do giới hạn của việc này là các bác sĩ là những người bị động ứng dụng các kết quả từ các chuyên gia khoa học máy tính. Trong khi chính các chuyên gia về khoa học máy tính không thể nào hiểu rõ hết được những đòi hỏi cần có của các thuật toán Deep Learning ứng dụng trong y khoa. Đặc biệt hơn, hiện nay y học chứng cứ ngày càng phát triển thì điều đó cho thấy vai trò của *Machine Learning* ngày được đánh giá cao trong dự đoán các bệnh lý tim mạch.

Việc chẩn đoán bệnh nhân là một công việc được thực hiện tỉ mỉ bởi các bác sĩ lâm sàng. Tuy nhiên ngày nay, những việc làm này có thể hoàn toàn thực hiện được bằng các thuật toán của *Machine Learning* dựa trên các dữ liệu sẵn có của bệnh nhân, để phát hiện sớm và chính xác những bệnh nhân có mắc bệnh hay không.

| Thuộc tính (cột 1) | Thuộc tính (cột 2) |
| :--- | :--- |
| Họ tên | Cholesterol toàn phần |
| Tuổi | Đường huyết lúc đói |
| Giới tính | Điện tâm đồ khi nghỉ ngơi |
| Phân loại đau ngực | Tần số tim |
| Huyết áp tâm thu khi nhập viện | Đau ngực khi gắng sức |
| Đặc điểm đoạn ST | Kết quả chụp động mạch vành |
| Bệnh mạch vành | |

*Bảng 1: Các biến số thường thu thập trong hồ sơ người bệnh*

Phân tích dữ liệu là công việc bắt buộc phải làm trước khi thao tác các thuật toán trong *Machine Learning*. Đối với các dữ liệu về bệnh động mạch vành ở các khoa lâm sàng hiện nay, chúng ta có thể thu thập được các thông tin cơ bản về các dữ liệu.

Trong đó dữ liệu bệnh mạch vành được chọn làm biến kết quả dự đoán. Đối với các biến số còn lại sẽ được chọn làm biến số dự đoán.

Đây là dữ liệu cơ bản được thu thập từ các hồ sơ bệnh án của người bệnh. Đối với thuật toán *Machine Learning*, các dữ liệu có thể trình bày từ hàng nghìn đến hàng triệu dòng, kích thước dữ liệu có thể lưu trữ dưới dạng GB. Trong việc phân tích dữ liệu, chúng ta cần xác định các kiểu biến số định tính và định lượng. Đối với các kỹ thuật đầu tiên khi phân tích dữ liệu, là cần xác định các mối tương quan của các biến số với bệnh mạch vành. Kế đến chúng ta có thể sử dụng kỹ thuật đánh giá khả năng phân phối của các biến số, và tìm hệ số tương quan với chẩn đoán là bệnh mạch vành ở Hình 1 và Hình 2.

![Biểu đồ tương tác từng cặp giữa các đặc trưng và phân phối đơn biến](/public/epsilon/so-21/figures/fig15-1.svg)

*Hình 1: Tương tác từng cặp giữa các biến số và biểu đồ phân phối đơn biến.*

![Ma trận hệ số tương quan từng cặp giữa các thuộc tính](/public/epsilon/so-21/figures/fig15-2.svg)

*Hình 2: Hệ số tương quan từng cặp giữa các thuộc tính.*

---

## 2. Phân tích kết quả

Sau khi đánh giá mối liên quan, tìm ra hệ số tương quan của các biến với bệnh mạch vành, ta sẽ tìm được các biến số liên quan chính. Để đánh giá được giá trị AUC, chúng ta chuyển các kiểu dữ liệu chữ liên quan sang dạng số liên tục. Khi thực hiện xong thao tác này, sẽ xuất hiện các biến số mới ở các cột mới.

Mục đích thao tác điều chỉnh các dữ liệu mang yếu tố nhiễu để giúp cho mô hình đạt giá trị AUC cao và có tính dự đoán cao hơn. Việc làm này giúp cho người phân tích có thể tìm ra được nhiều sự kết hợp các biến với nhau. Dựa theo sự phối hợp các biến khác nhau và các mô hình dự đoán khác nhau như: Linear Logistic, Neural Network, K-nearest neighbors,... (Hình 3).

![Đường cong ROC so sánh Logistic Regression và KNN](/public/epsilon/so-21/figures/fig15-3.svg)

*Hình 3: Đường cong ROC của các mô hình Logistic Regression và KNN.*

Khi chúng ta có dữ liệu mới của một bệnh nhân vào viện, chúng ta có thể thực hiện thao tác trên mô hình có độ tin cậy cao. Từ đó kết quả sẽ là một gợi ý cho các bác sĩ lâm sàng ở biến bệnh mạch vành có nguy cơ ở bệnh nhân này có hay không.

---

## 3. Kết luận

Trên đây là cách thực hiện dự đoán bệnh mạch vành của bệnh nhân dựa vào các thuật toán của *Machine Learning*. Ngoài bệnh mạch vành chúng ta có thể thực hiện cách thức tương tự đối với các bệnh lý khác. Ngoài mô hình dự đoán bệnh tật, chúng ta có thể thực hiện mô hình gợi ý điều trị cho bệnh nhân dựa vào các biến số trên dữ liệu của bệnh nhân. Đây là một trong rất nhiều hướng phát triển của trí tuệ nhân tạo trong lĩnh vực sức khỏe.

---

## Tài liệu tham khảo

[1] GBD 2015 Mortality Causes of Death Collaborators. Global, regional, and national life expectancy, all-cause mortality, and cause-specific mortality for 249 causes of death, 1980–2015: a systematic analysis for the Global Burden of Disease Study 2015. *Lancet* 388(10053), 1459–1544 (2016).  
[2] Obermeyer Z, Ezekiel JE. Predicting the future – big data, machine learning, and clinical medicine. *N. Eng. J. Med.* 375(13), 1216–1219 (2016).  
[3] Tsay D, Patterson C. From machine learning to artificial intelligence applications in cardiac care: real-world examples in improving imaging and patient access. *Circulation* 138(22), 2569–2575 (2018).  
[4] Cuocolo R, Perillo T, De Rosa E, Ugga L, Petretta M. Current applications of big data and machine learning in cardiology. *J. Geriatr. Cardiol.* 16(8), 601–607 (2019).
