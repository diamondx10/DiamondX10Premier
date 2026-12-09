# Phương pháp dự đoán tỷ số — DiamondX10 Premier

Chốt tại buổi họp team 2026-12-09 (tranh luận phương pháp: Poisson/Dixon–Coles vs Monte Carlo mô phỏng; chọn trận vs chọn model; lớp tin tức).

## 1. Lõi: Dixon–Coles

- Mỗi đội có tham số tấn công `attack_i` và phòng ngự `defence_i`; hệ số sân nhà `home`.
- Lambda trận: `λ_home = attack_home × defence_away × home`, `λ_away = attack_away × defence_home`.
- Xác suất tỷ số (x, y) = Poisson(x; λ_home) × Poisson(y; λ_away) × hệ số hiệu chỉnh Dixon–Coles `tau(x, y)` cho 4 ô tỷ số thấp (0-0, 1-0, 0-1, 1-1) với tham số tương quan `rho`.
- Ước lượng bằng maximum likelihood trên 2 mùa gần nhất.

## 2. Lambda từ xG

- Dùng expected goals (xG) thay cho bàn thắng thật khi fit sức mạnh đội — giảm nhiễu do dứt điểm may rủi.
- Trọng số thời gian: `w = exp(-xi × số ngày)`, `xi` chọn bằng backtest (ứng viên: 0.001 / 0.003 / 0.0065), có sàn dữ liệu 2 mùa để tránh đuổi theo nhiễu phong độ 3 trận.

## 3. Lớp điều chỉnh tin tức (trước mỗi vòng đấu)

Mỗi yếu tố quy ra hệ số nhân lambda, ghi lý do và nguồn:

- Tiền đạo / chân sút chủ lực vắng mặt: lambda tấn công × 0.80–0.85
- Trung vệ trụ cột vắng mặt: lambda đối thủ × 1.10–1.15
- Vừa đá cúp châu Âu giữa tuần + xoay tua: lambda tấn công × 0.90–0.95
- Tân HLV / hiệu ứng đổi ghế: đánh dấu thủ công, không tự động

## 4. Ma trận tỷ số + Monte Carlo audit

- Ma trận 0–8 bàn mỗi đội từ mô hình Dixon–Coles.
- Monte Carlo 100.000 lượt với tương quan bàn thắng để kiểm tra 4 ô tỷ số thấp có lệch hệ thống so với đóng form không; lệch > 1 điểm % thì điều tra trước khi dùng.

## 5. Chọn xiên 4

- Với mỗi trận trong vòng: lấy tỷ số có xác suất cao nhất (modal score) sau mọi điều chỉnh.
- Xếp hạng các trận theo xác suất modal score; ưu tiên trận lệch một phía (lambda chênh ≥ 1.2) và tổng lambda ≤ 2.6.
- Chọn 4 trận đầu bảng → xiên. Xác suất cả xiên = tích 4 xác suất — **ghi con số này lên đầu mọi báo cáo**.
- Đối chiếu odds correct-score của nhà cái cho từng chân; chân nào xác suất model thấp hơn rõ rệt so với xác suất hàm ý từ odds thì phải ghi chú giải thích.

## 6. Chấm điểm & kỷ luật

- Log loss trên toàn bộ ma trận tỷ số từng trận (không chỉ trúng/trượt modal score).
- Brier score cho modal score; tỷ lệ trúng từng chân; tỷ lệ trúng xiên (kỳ vọng rất thấp — theo dõi để hiệu chỉnh, không phải để khoe).
- Paper-only cho tới khi có quyết định khác ở vòng duyệt cuối.
