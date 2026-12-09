# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Độ đồng thuận bộ đề 200 CV ≥ 90%; tỷ lệ lọt PII = 0% trên 200 CV kiểm thử; số SME hoàn tất cài khung năng lực ≥ 8/10 doanh nghiệp | Đạt: mở chạy thử Mức 0 trên 10 SME; không đạt: gia hạn tối đa 10 ngày để sửa bộ đề và thu hẹp phạm vi từ 4 xuống 2 nhóm vị trí | Trưởng nhóm sản phẩm |
| Ngày 60 | Tỷ lệ chuyên viên phải sửa phân loại < 15%; thời gian duyệt ≤ 2,5 phút/CV trên ≥ 300 hồ sơ đầu tiên; mức chênh lệch thiên vị theo tuổi, giới tính < 3% | Đạt: bàn giao bản Mức 1 và chuẩn bị duyệt cổng ngày 90; tỷ lệ sửa 15–20%: tinh chỉnh prompt và khung chấm; tỷ lệ sửa ≥ 20%: báo sớm cho lãnh đạo nguy cơ trễ cổng hoặc dừng | Trưởng nhóm sản phẩm và Trưởng kỹ thuật |
| Ngày 90 | Độ đồng thuận AI–HR ≥ 95%, tỷ lệ sửa < 15%, 0 lỗi bỏ sót ứng viên đạt chuẩn trên ≥ 500 hồ sơ; tỷ lệ lọt PII = 0%; chi phí thử nghiệm ≤ 40 triệu đồng | Đi tiếp: chốt kế hoạch phát triển Mức 2; sửa: giữ Mức 1 thêm 30 ngày nếu sửa 15–20%; dừng hoặc đổi hướng: nếu sửa > 25%, thời gian duyệt > 3,5 phút/CV hoặc có lỗi rò rỉ PII | Giám đốc sản phẩm và Đại diện lãnh đạo |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề ≥ 200 hồ sơ (Mức 1) hoặc ≥ 500 hồ sơ (Mức 2): độ chính xác giảm > 2%, hoặc chi phí mô hình/CV tăng > 30%, hoặc chênh lệch thiên vị ≥ 3% | Đạt chuẩn và chi phí thấp hơn: chuyển mô hình theo 5 bước, báo cho HR và giám sát khiếu nại 14 ngày; không đạt: giữ mô hình cũ hoặc kích hoạt mô hình dự phòng đã kiểm thử | Trưởng kỹ thuật và Trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình mỗi CV biến động ≥ 25% làm biên lợi nhuận Mức 2 tụt dưới 60% hoặc vượt trên 70% | Biên < 60%: nén prompt, dùng mô hình nhẹ hơn cho bước lọc sơ bộ hoặc rà soát lại gói giá 1,8 triệu/tháng; biên > 70%: giữ giá để tăng tốc độ mở rộng khách SME | Quản lý sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Đối thủ hoặc phần mềm ATS lớn tung tính năng sàng lọc miễn phí có độ chính xác ≥ 95% trên cùng bài toán, hoặc tỷ lệ SME hủy dùng thử vượt > 20% | Chuyển các hạng mục chung (tạo câu hỏi mẫu, email) sang Mua hoặc dừng; dồn nguồn lực vào dữ liệu khung năng lực riêng và quy trình duyệt nội bộ sâu hơn | Giám đốc sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Có văn bản pháp lý mới về tuyển dụng AI hoặc bảo vệ dữ liệu cá nhân với hạn hiệu lực ≤ 90 ngày, hoặc rà soát nội bộ phát hiện ≥ 1 điểm không đạt tuân thủ | Đưa hạng mục tuân thủ lên tầng Bây giờ thành mốc cứng, bổ sung bằng chứng kiểm toán và tạm dừng nâng mức tự động đến khi đạt 100% yêu cầu | Phụ trách tuân thủ và Giám đốc sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI chấm lệch khung năng lực thực tế của SME (chuyên viên phải sửa > 25% hồ sơ hoặc vẫn tốn > 3,5 phút/CV) khiến khách không trả phí và sản phẩm kẹt ở Mức 0–1 bị lỗ kéo dài | Điều kiện dừng | File `3-lo-trinh-ba-tang.md`, dòng 8 (Điều kiện dừng), cột Bây giờ (0–3 tháng) |
| 2 | Sản phẩm gặp sự cố rò rỉ dữ liệu cá nhân (PII) hoặc bị cáo buộc thiên vị tuổi tác, giới tính khiến ban giám đốc SME từ chối ký triển khai và vướng chế tài pháp lý | Việc tầng Bây giờ | File `3-lo-trinh-ba-tang.md`, dòng 1 (Việc chính) và dòng 6 (Điều kiện cần), cột Bây giờ (Việc 2 ẩn danh PII/phân loại rủi ro và Việc 3 bộ bằng chứng thiên vị) |
| 3 | Các phần mềm ATS phổ thông hoặc mô hình nền lớn tích hợp sẵn tính năng sàng lọc CV miễn phí khiến sản phẩm mất lợi thế khác biệt | Rủi ro theo dõi | File `4-ra-soat.md`, bảng A (Lịch rà soát), dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" |
