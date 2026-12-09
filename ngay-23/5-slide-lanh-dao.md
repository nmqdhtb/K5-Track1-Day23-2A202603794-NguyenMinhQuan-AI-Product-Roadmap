# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đề xuất thử nghiệm trợ lý AI sàng lọc CV (Mức 0→1) với 10 phòng nhân sự SME, ngân sách tối đa 40 triệu đồng, mục tiêu thời gian duyệt ≤ 2,5 phút/CV và tỷ lệ sửa < 15% trên ≥ 500 hồ sơ; ngày 90 quyết định mở rộng Mức 2. |
| 2. Ba việc chính | Bây giờ: bộ đề 200 CV, ẩn danh PII, bộ bằng chứng và gợi ý chấm CV (Mức 0→1). Tiếp theo: tự động phân loại nhóm CV rõ ràng (Mức 2, biên 62%) và tạo câu hỏi phỏng vấn. Sau này: tự động có giám sát (Mức 3, biên 76%) khi đủ điều kiện. |
| 3. Cần gì | Ngân sách tối đa 40 triệu đồng cho 90 ngày (6 triệu chi phí AI và duyệt 1.500 CV thử nghiệm; 34 triệu phát triển và gán nhãn). Nhân sự: 1 quản lý sản phẩm, 1 kỹ sư AI, 2 chuyên viên nhân sự chấm bộ đề 200 CV (30 giờ) và 10 SME thí điểm. |
| 4. Rủi ro lớn nhất | Rủi ro lớn nhất là AI chấm sai nhiều (sửa > 25%) hoặc lọt dữ liệu cá nhân (PII), khiến biên lỗ kéo dài. Kiểm chứng sớm: đo bộ đề 200 CV trước ngày 25, kiểm tra 0% lọt PII trước ngày 45 và rà soát tỷ lệ sửa tại ngày 60. |
| 5. Khi nào xem lại | Rà soát định kỳ ngày 30 (bộ đề 200 CV, ẩn danh PII), ngày 60 (sửa < 15%, báo sớm rủi ro) và ngày 90 (quyết định mở Mức 2 hay dừng). Rà soát sự kiện khi có mô hình mới, giá đổi ≥ 25%, đối thủ ra tính năng tương tự hoặc luật mới. |

## B · Slide

- Link hoặc file slide: [Slide lộ trình cho lãnh đạo (PDF)](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ giao bản thử nghiệm Mức 1 cho 10 SME vào ngày 60 (sau khi hoàn tất bộ đề 200 CV ngày 25 và ẩn danh PII ngày 45). Tầng Tiếp theo (Mức 2, biên 62%) có ngày ra quyết định vào ngày 90 nếu qua cổng ≥ 500 hồ sơ (đồng thuận ≥ 95%, sửa < 15%, 0 lỗi bỏ sót). Tầng Sau này (Mức 3) không hứa ngày giao, chỉ triển khai khi Mức 2 giữ biên ≥ 60% và đạt cổng đối chứng A/B trên ≥ 1.000 hồ sơ cùng 0 lỗi nghiêm trọng trên 3.000 hồ sơ. |
| Nếu sai thì sao? | Có điều kiện dừng đo được: NẾU vào ngày 90 tỷ lệ chuyên viên phải sửa > 25%, thời gian duyệt > 3,5 phút/CV hoặc phát sinh > 0 lỗi rò rỉ PII trên 10 SME thử nghiệm THÌ dừng mở rộng thương mại và lùi về Mức 0. Nếu đến ngày 60 tỷ lệ sửa ≥ 20%, đội sẽ báo sớm trước 30 ngày để hiệu chỉnh. Mức lỗ tối đa được giới hạn trong 40 triệu đồng cho toàn bộ 90 ngày thử nghiệm. |
