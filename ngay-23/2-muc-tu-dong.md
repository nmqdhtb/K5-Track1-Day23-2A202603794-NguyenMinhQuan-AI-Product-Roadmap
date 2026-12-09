# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính thiết kế 4 mức tự động: **Sàng lọc và chấm điểm phù hợp CV theo khung năng lực riêng của doanh nghiệp SME** (Việc 4 và Việc 6 — việc AI trực tiếp làm có thứ hạng cao nhất trong nhóm tự làm).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc CV đã ẩn danh PII, tóm tắt kinh nghiệm và gợi ý điểm phù hợp kèm đoạn trích dẫn theo khung năng lực riêng của SME | Chuyên viên nhân sự đọc toàn bộ CV, tự sửa điểm nếu lệch và tự quyết định Đạt hoặc Loại cho 100% hồ sơ | Không cần: điểm xuất phát | Dữ liệu: khung năng lực riêng của từng SME và quy tắc che PII. Hạ tầng: nhật ký lưu 100% lượt AI chấm điểm. Tuân thủ: thông báo rõ cho ứng viên và HR có dùng AI hỗ trợ (Luật Trí tuệ nhân tạo Điều 11) và xin đồng ý xử lý dữ liệu cá nhân. Con người: tập huấn 100% chuyên viên nhân sự cách đối chiếu trích dẫn | 100% | Chuyên viên nhân sự SME (kèm đội kiểm định giai đoạn thử) |
| Mức 1 · Hỗ trợ có duyệt | Tự phân nhóm CV vào 3 giỏ (Đạt rõ, Cần xem, Không đạt rõ) theo tiêu chí bắt buộc; chuyển nhóm Cần xem và mẫu kiểm tra sang hàng chờ duyệt | Chuyên viên nhân sự duyệt 100% nhóm Cần xem và kiểm tra ngẫu nhiên 20% hai nhóm còn lại (tổng khoảng 30% hồ sơ); giữ quyền chốt cuối | Độ đồng thuận AI–HR ≥ 95%, tỷ lệ chuyên viên phải sửa phân nhóm < 15% trên ≥ 500 hồ sơ CV thử nghiệm và 0 lỗi bỏ sót ứng viên đạt tiêu chí bắt buộc trên 500 hồ sơ (chứng minh tỷ lệ lỗi thật < 0,6% theo quy tắc 3); Trưởng nhóm sản phẩm xác nhận bằng biên bản ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề chuẩn ≥ 200 hồ sơ CV có 2 chuyên viên chấm khớp ≥ 90%. Hạ tầng: hàng chờ duyệt và bảng giám sát tỷ lệ sửa theo ngày. Tuân thủ: hoàn tất bộ bằng chứng kiểm tra thiên vị (chênh lệch theo tuổi, giới tính < 3%). Con người: cài sẵn 5% hồ sơ bẫy lỗi vào hàng chờ để kiểm tra thiên lệch tự động của người duyệt | 30% | Chuyên viên nhân sự SME |
| Mức 2 · Tự động một phần | Tự phân loại và chuyển thẳng nhóm Đạt rõ sang bước mời phỏng vấn, gợi ý phản hồi cho nhóm Không đạt tiêu chí cứng; tự đẩy ca mơ hồ lên người duyệt | Chuyên viên nhân sự chỉ xử lý các ca AI chuyển lên (khoảng 10%) và kiểm tra ngẫu nhiên 5% hồ sơ tự động (tổng 15% hồ sơ), đồng thời giải quyết khiếu nại ứng viên | Độ chính xác phân loại ≥ 97% trên ≥ 500 hồ sơ bộ đề chuẩn (đảm bảo mức chắc > 95%); 0 lỗi lọt PII và 0 lỗi từ chối nhầm ứng viên đạt chuẩn trên 1.000 hồ sơ (chứng minh tỷ lệ lỗi thật < 0,3% theo quy tắc 3); tỷ lệ khiếu nại ứng viên < 1%; Giám đốc sản phẩm và Trưởng phòng nhân sự thí điểm cùng xác nhận | Dữ liệu: bộ đề mở rộng ≥ 500 hồ sơ đa ngành. Hạ tầng: hệ thống lưu vết quyết định và nút lùi khẩn cấp về Mức 1 trong dưới 15 phút. Tuân thủ: hoàn tất hồ sơ phân loại rủi ro tuyển dụng AI (Luật Trí tuệ nhân tạo Điều 9) và lưu hồ sơ kiểm toán 12 tháng. Con người: bố trí người trực xử lý ca chuyển lên trong vòng 4 giờ làm việc | 15% | Chuyên viên nhân sự SME và Trưởng nhóm tuyển dụng |
| Mức 3 · Tự động có giám sát | Tự sàng lọc CV, tạo bộ câu hỏi phỏng vấn cá nhân hóa và đề xuất lịch phỏng vấn cho nhóm vị trí phổ thông chuẩn hóa; tự cảnh báo khi phân bố điểm lệch chuẩn | Trưởng nhóm nhân sự theo dõi bảng chỉ số chất lượng và thiên vị hằng tuần, kiểm tra ngẫu nhiên 5% hồ sơ và xử lý các vị trí ngoại lệ hoặc cấp cao | Thử nghiệm đối chứng A/B trên ≥ 1.000 hồ sơ cho thấy tỷ lệ ứng viên qua vòng phỏng vấn đầu không thấp hơn nhóm sàng lọc thủ công (chênh lệch ≤ 2%); 0 lỗi nghiêm trọng về thiên vị hoặc rò rỉ dữ liệu trên 3.000 hồ sơ (chứng minh lỗi thật < 0,1% theo quy tắc 3); Giám đốc sản phẩm và Phụ trách tuân thủ cùng xác nhận | Dữ liệu: đường ống tự cập nhật kết quả đậu/rớt phỏng vấn thật để hiệu chỉnh khung năng lực. Hạ tầng: cảnh báo trôi mô hình tự động và kiểm thử hồi quy khi nâng cấp mô hình. Tuân thủ: kiểm toán độc lập định kỳ mỗi nửa năm về công bằng tuyển dụng. Con người: duy trì phiên chấm thủ công hằng tháng để giữ kỹ năng đánh giá CV của đội nhân sự | 5% | Trưởng nhóm nhân sự SME |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 350
- Chi phí hạ tầng, công cụ khác mỗi việc: 450
- Số phút mỗi lần duyệt: 4
- Chi phí một giờ của người duyệt: 90.000
- Doanh thu hoặc giá trị mỗi việc: 4.500
- Nguồn các số trên: Ước lượng của nhóm cho 1 đơn vị công việc là 1 hồ sơ CV (chưa có file CS9): (1) Mô hình 350 đ/CV tính theo khoảng 2.500 token đầu vào (CV + khung năng lực) và 500 token đầu ra bằng mô hình hạng trung (~0,014 USD × 25.000 đ); (2) Hạ tầng 450 đ/CV gồm lưu trữ PDF, trích xuất văn bản, bộ lọc ẩn danh PII và lưu nhật ký kiểm toán chia cho 10.000 CV/tháng; (3) Mỗi lần duyệt 4 phút với chi phí quy đổi nhân công chuyên viên nhân sự 90.000 đ/giờ (lương ~15 triệu đ/tháng ÷ 168 giờ = 6.000 đ/lần duyệt; giả định đưa cả công duyệt/kiểm định chất lượng vào chi phí đơn vị để phản ánh chi phí kinh tế thực của sản phẩm); (4) Doanh thu ước tính 4.500 đ/CV từ gói thuê bao SME 1.800.000 đ/tháng cho hạn mức 400 CV (tiết kiệm 25% so với 6.000 đ/CV khi HR tự đọc thủ công).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 6.800 | -51% |
| Mức 1 | 30% | 2.600 | 42% |
| Mức 2 | 15% | 1.700 | 62% |
| Mức 3 | 5% | 1.100 | 76% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ đạt mục tiêu ≥ 60% từ **Mức 2** (chi phí 1.700 đ/CV, biên 62%) và nâng lên 76% ở **Mức 3** (1.100 đ/CV). Ở **Mức 0** sản phẩm lỗ nặng (-51%, chi phí 6.800 đ/CV) và ở **Mức 1** biên mới đạt 42% (2.600 đ/CV), nên Mức 0 và Mức 1 bắt buộc phải giữ ngắn và giới hạn quy mô nhỏ (10 SME thử nghiệm trong 90 ngày) để gom dữ liệu qua cổng; **Mức 2** là mức đích tối thiểu trước khi mở rộng bán thương mại.
