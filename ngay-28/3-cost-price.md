# Trạm 3 · Chi phí và giá (ô 2, phần số)

Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`, đã chạy lại `scripts/tom_tat.py`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ mỗi hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ mỗi hội thoại (12,6 triệu một tháng, theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800đ mỗi hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% containment | price, B34 |
| Eval hiện tại | 70% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Chia nhầm cho job thử thì chi phí trông thấp hơn 30% (cost B41).

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm vẫn nhận 900 ca chuyển người như hôm nay, nên chi phí của chúng tôi chỉ gồm QA nội bộ 450.000đ. Nếu nhận về (biến thể B), mỗi tháng tốn thêm 5.400.000đ, chi phí mỗi job lên 4.392đ và giá sàn 13.176đ vượt xa trần 6.000đ.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công, trần là 9–12,6 triệu một tháng; theo giá trị lịch học thử là 32,4–81 triệu, chênh khoảng 6,4 lần. Chọn theo nhân công vì giám đốc tự kiểm ngay được bằng bảng lương ca tối. Giá trị học phí thì phụ thuộc việc đăng ký có nhờ trợ lý không, điều chưa chứng minh được.

## Ngưỡng sống còn

- Một câu: Ở giá 5.800đ, containment phải từ 54,9% trở lên thì biên lãi gộp mới đạt 60%. Eval hiện tại 70%, dư 15,1 điểm; tụt còn 60% thì biên vẫn 63,4%, còn 50% thì biên xuống 56,1%. Nếu xuống dưới ngưỡng, việc đầu tiên là tăng containment (bổ sung bảng học phí, lịch học vào hướng dẫn), không tăng giá vì giá đã sát trần 6.000đ.
- Hành lang giá rất hẹp: sàn 5.462đ, trần 6.000đ, chỉ rộng 9,8%. Đây là rủi ro lớn nhất của bài.
