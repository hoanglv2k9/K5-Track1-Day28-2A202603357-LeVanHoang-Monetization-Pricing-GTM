# Trạm 1 · Ai trả tiền (ô 1)

Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh. Số liệu là tình huống giả định của đề.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trả lời tin nhắn Zalo OA và fanpage cho trung tâm tiếng Anh | Phần mềm | Quản lý vận hành trung tâm | Công cụ dựng chatbot Zalo vài trăm nghìn đồng mỗi tháng, hoặc ChatGPT 20 USD |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử | Nhân sự | Giám đốc trung tâm (người ký lương ca tối) | 2 tư vấn viên ca tối, 18.000.000đ mỗi tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự. Giám đốc so với 18.000.000đ đang trả cho ca tối, nên giá 12,18 triệu một tháng trông rẻ hơn. Nếu đặt vào túi phần mềm, chúng tôi bị so với công cụ vài trăm nghìn đồng và không bao giờ bán được giá này.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn 18h–23h và cuối tuần, đặt lịch học thử |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ lương một tháng (2 × 9.000.000đ) cho khoảng 1.350 cuộc (45% của 3.000 cuộc); tin nhắn trả lời muộn thì mất phụ huynh, đề chưa có số |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng, địa chỉ | Sản phẩm nhận | Trả lời từ bảng trung tâm cung cấp, không tự suy ra |
| Gửi bài kiểm tra trình độ, hướng dẫn làm | Sản phẩm nhận | Chỉ gửi bài và hẹn chấm, không tự xếp lớp |
| Đặt lịch học thử | Sản phẩm nhận | 180 lịch một tháng theo đề |
| Phụ huynh muốn gặp người, ca khó, xin giảm học phí | Vẫn để người | 900 cuộc một tháng (30%) vẫn chuyển tư vấn viên |
| Chốt đăng ký, thu học phí | Vẫn để người | Tư vấn viên ca ngày nhận lại sáng hôm sau |

Nói thật: trợ lý thay được phần lớn việc ca tối, chưa thay hết người. 900 ca chuyển vẫn cần tư vấn viên xử lý, nên trung tâm có thể giảm ca tối chứ chưa bỏ hẳn.

## Định nghĩa một job

- Một job là: một hội thoại tư vấn mà trợ lý trả lời đến tin cuối, không chuyển tư vấn viên, và hội thoại đóng sau 24 giờ không có tin nhắn mới.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: mỗi cuộc như vậy là một cuộc tư vấn viên ca tối không phải trả lời |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại Zalo OA và fanpage, không có sự kiện "chuyển người" và 24 giờ không có tin mới |
| Viết thành câu chặt được không? | Được: "không chuyển người, 24 giờ không có tin mới" là hai điều kiện máy đếm được. Phụ huynh hỏi một câu, được trả lời rồi im 24 giờ cũng tính là một job (người đọc thử hỏi lại điểm này) |
