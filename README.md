# DiamondX10 Premier

Business unit riêng của DiamondX — phụ trách phân tích định lượng (quant) cho bóng đá **Ngoại hạng Anh (Premier League)**, chuyên dự đoán **tỷ số chính xác** (exact score), không phải kết quả thắng/hòa/thua.

## Điều lệ hoạt động

- **Chỉ chạy trong cửa sổ cuối tuần: thứ Bảy 13:00 → thứ Hai 03:00 giờ Singapore, mỗi tuần.** Trong tuần, toàn bộ đội ngũ tập trung cho XAUUSD (DiamondX10 Trading / FTMO Challenge). Cửa sổ nào không có vòng Premier League thì BU nghỉ cả cửa sổ đó.
- **Mục tiêu:** xây dựng phương pháp dự đoán tỷ số đủ tin cậy để ghép một **xiên 4 trận đúng cả 4 tỷ số** (4-fold correct-score parlay).
- **Kênh truyền thông:** DiamondX10 Insights (Telegram) — dùng chung với BU XAUUSD, không lập kênh riêng.
- **Kỷ luật:** paper-only ở giai đoạn nghiên cứu; mọi báo cáo đều ghi xác suất thật của cả xiên lên đầu trang, không làm tròn hy vọng.

## Phương pháp (chốt tại buổi họp team 2026-12-09)

1. **Lõi Dixon–Coles:** ước lượng sức tấn công / phòng ngự của 20 đội trên 2 mùa gần nhất, hệ số sân nhà, hiệu chỉnh riêng cho 4 tỷ số thấp (0-0, 1-0, 0-1, 1-1).
2. **Lambda từ xG:** số bàn kỳ vọng tính từ expected goals thay vì bàn thắng thật (giảm nhiễu); trọng số thời gian suy giảm theo hàm mũ — mức suy giảm do backtest quyết định.
3. **Lớp điều chỉnh tin tức:** chấn thương, án treo giò, xoay tua đội hình, lịch thi đấu dày — mỗi tin quy ra một hệ số nhân lambda rõ ràng, có ghi lý do.
4. **Ma trận tỷ số + audit:** dựng ma trận xác suất mọi tỷ số từ 2 lambda; Monte Carlo (100k lượt, có tương quan bàn thắng) rà soát lệch hệ thống ở các tỷ số thấp.
5. **Chọn trận cho xiên:** ưu tiên trận lệch hẳn một phía và tổng bàn kỳ vọng thấp (xác suất tỷ số cao nhất đủ đặc); đối chiếu odds tỷ số của nhà cái cho từng chân.
6. **Chấm điểm:** log loss trên toàn bộ ma trận tỷ số + tỷ lệ trúng từng chân; theo dõi giấy trước khi tính chuyện khác.

Chi tiết: [docs/method.md](docs/method.md) · Hệ thống TA + FA: [docs/ta-fa-system.md](docs/ta-fa-system.md)

## Cấu trúc repo

- `docs/` — phương pháp, ghi chú nghiên cứu
- `data/` — dữ liệu trận đấu, xG (không commit dữ liệu thô lớn)
- `src/` — pipeline: strengths → lambda → score matrix → selection
- `reports/` — báo cáo từng vòng đấu, gồm cả xiên 4 đề xuất và kết quả đối chiếu
