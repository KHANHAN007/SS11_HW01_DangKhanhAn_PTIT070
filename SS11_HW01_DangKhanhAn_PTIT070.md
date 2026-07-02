# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án lựa chọn: **Phương án B**

Phương án tối ưu nhất là **Phương án B**.

---

## Lý do chọn phương án B

Phương án B hiệu quả nhất vì có đầy đủ cấu trúc 5 thành phần của một prompt tốt:

* **Vai trò**

  * Prompt yêu cầu AI đóng vai **Senior Java Developer**.
  * Điều này giúp AI sinh code theo hướng chuyên nghiệp, đúng chuẩn dự án.

* **Nhiệm vụ**

  * Nhiệm vụ được nêu rõ: viết class `PaymentValidator`.
  * Mục tiêu cụ thể là kiểm tra tính hợp lệ của số thẻ tín dụng.

* **Ngữ cảnh**

  * Prompt nói rõ đây là hệ thống **E-commerce**.
  * Việc validate thẻ xảy ra trước khi gửi API thanh toán.

* **Ràng buộc**

  * Dùng **Java 17**.
  * Triển khai thuật toán **Luhn**.
  * Ném `IllegalArgumentException` nếu thẻ rỗng hoặc chứa chữ cái.
  * Các ràng buộc này giúp AI không sinh code tùy tiện.

* **Định dạng đầu ra**

  * Chỉ trả về mã nguồn Java trong một code block.
  * Không giải thích lan man.
  * Kết quả dễ copy vào dự án.

---

## Lý do loại trừ phương án A

Phương án A:

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

Nhược điểm:

* Prompt quá ngắn, thiếu ngữ cảnh dự án.
* Không nói rõ dùng phiên bản Java nào.
* Không yêu cầu xử lý dữ liệu biên.
* Không nói cách xử lý khi số thẻ rỗng, null hoặc chứa chữ cái.
* Cụm “code ngắn gọn” có thể khiến AI bỏ qua validate quan trọng.
* Dễ sinh code chạy được nhưng chưa đủ an toàn cho hệ thống thanh toán.

---

## Lý do loại trừ phương án C

Phương án C:

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

Nhược điểm:

* Sai lệch phạm vi yêu cầu ban đầu.
* Bài toán chỉ yêu cầu validate thẻ, không yêu cầu lưu thông tin thẻ.
* Việc lưu thông tin thẻ có rủi ro bảo mật cao.
* AI có thể sinh thêm SQL, JDBC, cấu hình database không cần thiết.
* Làm tăng nguy cơ hallucination vì AI phải tự suy đoán schema, bảng, cột và quy trình lưu trữ.
* Không phù hợp với chuẩn an toàn trong hệ thống thanh toán.

---

## Kết luận

Nên chọn **Phương án B** vì prompt có vai trò, nhiệm vụ, ngữ cảnh, ràng buộc và định dạng đầu ra rõ ràng. Phương án này giúp AI sinh mã nguồn đúng trọng tâm, hạn chế suy đoán sai và phù hợp hơn với môi trường dự án TechShop.
