# Nhật ký hỗ trợ AI

Công cụ: Claude Code (Claude Opus 5.5 và Sonnet 5.5), ngày 15/12/2026. Tôi giao AI đọc đề và soạn bản nháp cả 6 trạm cùng file Excel. Các dòng "Từ chối" bên dưới là phương án AI tự đặt ra rồi tự loại khi soạn, không phải gợi ý của người khác. Việc tôi tự làm thật: nhờ 2 người đọc thử ONE-PAGER (bạn cùng lớp và người ngoài ngành), gửi lại lời họ để sửa, và yêu cầu AI rà soát lại cả bài trước khi nộp. Sau khi AI soạn xong, tôi tự bấm máy lại các phép tính và thấy khớp với file Excel; AI cũng đối chiếu riêng bằng Python và `scripts/tom_tat.py`.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Chọn bài (Bước 0) | Chọn bài A vì đề khuyên chọn khi muốn chắc làm xong, và không cần số của sản phẩm riêng | Chấp nhận | Bài C cần chi phí mỗi việc từ Day 24 cho đúng sản phẩm; bài A có đủ số |
| Trạm 2 · tra sản phẩm thật | Intercom Fin 0,99 USD mỗi outcome; Tidio Lyro từ 63 USD/tháng trả theo năm | Chấp nhận | AI tải trang giá gốc ngày 15/12/2026 và đọc đúng các số này, không lấy từ trí nhớ |
| Trạm 2 · value metric | Tính theo lịch học thử (gần với kết quả) | Từ chối | Attribution cho việc đăng ký còn thấp; trung tâm sẽ cãi "phụ huynh tự đến". Giữ theo hội thoại hoàn thành |
| CFO stress test · mẫu số | Phải chia cho 2.100 cuộc hoàn thành, không phải 3.000 cuộc thử | Chấp nhận | Ô cost B51 báo Đạt; chia nhầm thì chi phí trông thấp hơn 30% |
| CFO stress test · HITL | Startup nên nhận luôn ca chuyển người (biến thể B) để bán trọn gói | Từ chối | Biến thể B tốn thêm 5,4 triệu mỗi tháng, giá sàn lên 13.176đ, vượt trần 6.000đ |
| Trạm 3 · giá trần | Dùng trần theo giá trị (81 triệu một tháng) cho rộng hành lang giá | Từ chối | Giám đốc không tự kiểm được giá trị học phí; dùng trần theo lương ca tối 12,6 triệu |
| Trạm 4 · kênh | Đi partner-led qua EduManager vì có sẵn 1.200 trung tâm | Một phần | Tính ra 30% doanh thu là 43,8 triệu sau 12 tháng, hơn chi phí người đi bán 25 triệu, và biên còn 55,2%; giữ EduManager cho tháng 4 trở đi |
| Kiểm số bằng công thức | Ba tab có công thức ở mọi ô xanh dương, mọi ô tự kiểm báo Đạt | Chấp nhận | Excel tính lại khi lưu; AI tính tay lại bằng Python các số phụ (biến thể B, hoàn vốn, biên khi containment 60% và 50%), khớp file |
| Ghi file Excel bằng script | Lần ghi đầu làm vỡ dấu tiếng Việt trong ô chữ | Từ chối | Bản lỗi bị bỏ; ghi lại với đúng mã hoá, kiểm lại bằng `scripts/tom_tat.py` |
| Sửa ONE-PAGER sau test người lạ | Người dùng gửi tóm tắt lời 2 người đọc thử; AI sửa ONE-PAGER theo từng câu hỏi lại và cắt chữ cho dưới 450 | Một phần | Giữ mọi sửa đổi trả lời câu hỏi lại; bỏ bớt chi tiết không ai hỏi (log 90 ngày, 324 triệu học phí ước tính) để vừa một trang. Bản trước khi sửa dài 449 chữ, bản sau khi thêm giải nghĩa lên 550 chữ nên phải cắt |
| Người dùng tự kiểm phép tính | Các con số trong file Excel và ONE-PAGER (chi phí mỗi job, giá sàn, biên lãi gộp, ngưỡng sống còn) | Chấp nhận | Tôi bấm máy lại và thấy khớp với file, nên giữ nguyên số; chưa phải sửa con số nào |
