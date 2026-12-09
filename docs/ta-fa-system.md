# Hệ thống TA + FA của DiamondX10 Premier

Chỉ đạo 2026-12-09: Premier cũng có phân tích **TA** và **FA** như XAUUSD.
**TA chạy trên máy VM của hệ thống** (không chạy trên máy Windows của live vàng).
**Mô hình do team toàn quyền quyết định** — điều lệ này ghi lại kiến trúc team đã chốt.

## TA — lớp kỹ thuật, chạy trên VM

Chạy tự động trước mỗi vòng đấu (tối thứ Sáu + rà soát sáng thứ Bảy), toàn bộ trên VM:

- **Dữ liệu:** kết quả + odds đóng cửa từ football-data.co.uk; xG từng trận từ Understat.
- **Chỉ báo theo đội:** sức tấn công / phòng ngự Dixon–Coles (fit trên 2 mùa, trọng số thời gian), phong độ xG 5 và 10 trận gần nhất, tách sân nhà / sân khách, số ngày nghỉ, tỉ lệ tài/xỉu bàn thắng, Elo đối chiếu chéo.
- **Đầu ra mỗi trận:** lambda hai đội, ma trận tỷ số đầy đủ, tỷ số có xác suất cao nhất + xác suất của nó, top 5 tỷ số.
- **Audit:** Monte Carlo 100k lượt có tương quan bàn thắng, rà 4 ô tỷ số thấp (xem docs/method.md §4).

TA của Premier là TA "kiểu bóng đá": không có nến giá — tương đương của nó là chuỗi phong độ + xG + sức mạnh đội, tính hoàn toàn bằng máy, không có yếu tố đọc hiểu.

## FA — lớp phân tích đọc tin, theo đúng tinh thần FA của XAUUSD

Ba beat, mỗi beat một người, đọc thật và kết luận bằng văn bản trước mỗi vòng:

- **Kathy — chiến thuật & lịch đấu:** sơ đồ và lối chơi của HLV hai đội, mật độ lịch thi đấu (cúp châu Âu giữa tuần), động lực bảng xếp hạng (tranh đua vô địch / trụ hạng / hết mục tiêu).
- **Yumi — lực lượng:** chấn thương, án treo giò, đội hình dự kiến, cầu thủ vừa trở lại, tân binh — beat này nắm các hệ số nhân lambda của lớp điều chỉnh tin tức.
- **Rich — thị trường:** biến động odds tỷ số từ mở cửa tới gần giờ bóng lăn, odds correct-score, nhận định của các hãng lớn; phân biệt tín hiệu tiền thật với nhận định làm màu (noise thì gắn nhãn noise, không dùng làm căn cứ).

## Tổng hợp — Yuling

- Nhận lambda nền từ TA, áp các điều chỉnh FA (mỗi điều chỉnh có hệ số + lý do + nguồn).
- Chốt tỷ số dự đoán cho các trận được chọn và **xiên 4 của vòng**, kèm xác suất thật của cả xiên.
- Publish trước giờ bóng lăn trận đầu tiên của vòng: file vào `predictions/` của repo này + bài lên kênh DiamondX10 Insights.
- Sau vòng đấu: chấm điểm (log loss toàn ma trận, trúng/trượt từng chân) vào `reports/`, đối chiếu dự đoán với kết quả thật.

## Nhịp vận hành — cửa sổ cuối tuần (chỉ đạo 2026-12-09)

- **Cửa sổ BU mở: thứ Bảy 13:00 → thứ Hai 03:00 giờ Singapore, lặp lại mỗi tuần.**
- Trong cửa sổ: TA chạy lúc mở cửa (13:00 T7), FA đọc ngay sau đó, tổng hợp publish trước giờ bóng lăn trận đầu tiên của vòng; chấm điểm và viết báo cáo trước khi cửa sổ đóng (job chấm điểm chạy 02:00 T2).
- Ngoài cửa sổ (trong tuần): BU nghỉ hẳn — đội làm XAUUSD.
- Cuối tuần nào không có vòng Premier League rơi vào cửa sổ: BU nghỉ cả cửa sổ đó.

## Quyền quyết mô hình

Team toàn quyền quyết định mô hình (chọn chỉ báo, tham số, cách fit, tiêu chí chọn trận) và ghi mọi thay đổi vào repo này kèm lý do. Chỉ các thay đổi vượt ra ngoài phạm vi nghiên cứu paper-only mới cần qua vòng duyệt cuối.
