1. Phân tích lý do prompt thô thất bại

Prompt "Code này có chạy được không?" thất bại vì quá chung chung và không cung cấp đủ ngữ cảnh cho AI.

Các vấn đề cụ thể:

Không xác định vai trò: AI không được yêu cầu đóng vai QA/Tester nên thường chỉ kiểm tra cú pháp và khả năng biên dịch.

Không nêu mục tiêu kiểm thử: Prompt chỉ hỏi "có chạy được không", khiến AI tập trung vào việc code có thể compile và chạy trong trường hợp thông thường.

Không cung cấp bối cảnh về trường hợp biên: AI không được nhắc kiểm tra các tình huống như numbers == null hoặc numbers.isEmpty().

Không yêu cầu sửa lỗi hay kiểm thử: Vì không có ràng buộc này, AI không chủ động đề xuất giải pháp phòng lỗi hoặc viết test case.

Kết quả

AI bỏ sót hai lỗi logic nghiêm trọng:

NullPointerException: xảy ra khi numbers == null.

ArithmeticException hoặc kết quả không hợp lệ: xảy ra khi danh sách rỗng và thực hiện phép chia cho 0.

2. Prompt tối ưu mới
3. Code Java đã sửa lỗi
4. JUnit Test Case

Kết quả đạt được

Ngăn chặn NullPointerException khi danh sách là null.

Ngăn chặn lỗi chia cho 0 khi danh sách rỗng.

Thông báo lỗi rõ ràng bằng IllegalArgumentException.

Có đầy đủ test case để xác minh các trường hợp biên quan trọng.