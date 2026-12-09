# Biên bản bổ sung — 2026-12-09: tầng thị trường vào production

**Bối cảnh:** Sau biên bản D1–D6, BU chạy thêm hai backtest trên mùa 2025/26 (walk-forward 380 trận):

1. Superposition proxy dữ liệu (trạng thái phong độ + mật độ): **thua** v1 — log loss 3,0420 vs 3,0297 (reports/backtest-2526.md).
2. Superposition thông tin ("thông tin cũ": odds trước trận + thống kê các trận trước + xG lịch sử; hằng số đóng băng trên mùa phát triển 2024/25, kiểm tra một lần trên 2025/26): **qua cổng giai đoạn B** — log loss **2,8692 vs 3,0297** (reports/backtest-info-2526.md).

**Phân tích trung thực (giữ nguyên từ báo cáo):** phần thắng gần như toàn bộ đến từ **state thị trường** — lambda suy ngược từ odds B365 1X2 + tài/xỉu 2,5 đứng một mình đạt 2,8685, nhỉnh hơn cả hỗn hợp. Hai state phía model (form-shots, xG-ratio) đều làm hại ở cả hai mùa; xG bị lưới phát triển loại (trọng số 0). Đảo ngược lại: odds trước trận đã nén sẵn tin đội hình / chấn thương / động lực mà model chỉ-bàn-thắng không thấy.

## Quyết định

- **D7 — Production từ vòng 1 (T7 12/12/2026):** ma trận tỷ số production là **bản trộn thông tin** theo công thức đóng băng của backtest: w_thị_trường = clip(0,4 + 1,5 × độ bất đồng log-lambda; 0; 0,9), w_form-shots = 0,10 (e = 0,25), w_xG = 0, còn lại là ma trận Dixon–Coles cơ sở (sàn 0,05). **Không ai được chỉnh hằng số** — muốn đổi phải có backtest trên mùa chưa dùng để test + quyết định ghi biên bản mới.
- **D8 — Fallback:** trận nào không lấy được odds hạng B365 tại thời điểm chạy thì dùng ma trận v1 cho trận đó, ghi rõ "fallback v1" trong file dự đoán và bài publish.
- **D9 — Shadow giữ nguyên:** ma trận v1 và ma trận kịch bản tin tức của Yumi vẫn được tính và ghi vào file dự đoán mỗi vòng để đối chiếu; tầng tin tức phán quyết sau 4 vòng live như đã chốt. Ma trận production không bị sửa tay theo FA.
- **D10 — Hệ quả vận hành:** Rich chụp snapshot odds (1X2 + OU2,5) ngay khi cửa sổ mở — đây là đầu vào production, không còn là beat tham khảo. Lợi thế của BU từ nay nằm ở khâu chọn xiên và kỷ luật, không ở việc đọc trận đấu hơn thị trường tại tầng 1X2.

Job vòng thứ Bảy (`dx10-premier-round`) đã được cập nhật theo quyết định này.
