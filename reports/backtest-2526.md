# Backtest 2025/26 — DiamondX10 Premier: v1 vs superposition, greedy vs annealing

Chạy walk-forward đủ 38 vòng / 380 trận, runtime 81s. Mọi con số dưới đây lấy từ `output/backtest-2526.json` do `src/backtest.py` sinh ra — chạy lại 1 lệnh là tái lập toàn bộ.

## 1. Protocol

- Mùa kiểm tra: **2025/26** (380 trận). Walk-forward theo vòng đấu thật (RoundNumber của fixturedownload, join vào kết quả football-data — khớp 380/380, mỗi vòng đúng 10 trận).
- Trước mỗi vòng: refit Dixon–Coles trên cửa sổ mở rộng (2324 + 2425 + các vòng 2526 đã đá), xi = 0,001, warm start. Dữ liệu train = mọi trận có giờ đá **trước** giờ đá đầu tiên của vòng — kết quả cùng vòng không thể rò vào dự đoán của chính vòng đó. Trận bị hoãn giữ RoundNumber gốc và được dự đoán bằng thông tin tại thời điểm vòng gốc bắt đầu.
- Ba cách tiếp cận so trên **cùng** fixture, **cùng** tập thông tin: (1) v1 baseline một lambda; (2) superposition proxy dữ liệu; (3) chọn xiên greedy vs annealing, cả hai xây từ ma trận superposition dưới cùng luật pool D3.

## 2. Superposition proxy — định nghĩa chính xác

Tin lực lượng lịch sử không tồn tại dạng có cấu trúc, nên kịch bản chỉ được xây từ dữ liệu có trước giờ bóng lăn:

- **Trạng thái cơ sở:** lambda từ fit Dixon–Coles đầy đủ.
- **Trạng thái phong độ (trọng số 0.35):** fit Dixon–Coles trên 60 trận gần nhất trước vòng (≈ 6 trận gần nhất mỗi đội), lambda từng trận co hình học về phía lambda cơ sở với alpha = 0.5.
- **Trạng thái mật độ (trọng số 0.25 khi tồn tại):** đội nào đá trận league trong vòng 4 ngày trước (ngày đá thật) thì có kịch bản xoay tua: lambda tấn công của đội đó × 0.92, của đối thủ × 1.05.
- Trọng số cơ sở = phần còn lại; ma trận hỗn hợp = tổng có trọng số của các ma trận kịch bản (cùng rho của model cơ sở).

**Proxy này kiểm tra CƠ CHẾ trộn ma trận, không kiểm tra trọng số theo tin tức của Yumi.** Mọi giá trị cố định ở trên là giá trị kiểm tra khai báo trước, không hề được tinh chỉnh trên mùa 2025/26.

## 3. Kết quả — chất lượng ma trận tỷ số (380 trận)

| Cách tiếp cận | Log loss TB | Trúng modal | Trúng top-5 | P TB gán cho tỷ số thật |
|---|---|---|---|---|
| v1 baseline | 3.0297 | 11.6% | 50.5% | 0.0681 |
| Superposition (proxy) | 3.0420 | 11.1% | 49.2% | 0.0675 |

Chênh lệch log loss (superposition − v1): **+0.0123** (âm = superposition tốt hơn).

## 4. Kết quả — chọn xiên 4 (38 vòng, từ ma trận superposition)

| Bộ chọn | Chân trúng / 152 | Tỉ lệ trúng chân | Vòng 4/4 | Log loss nhị phân TB / chân | Xác suất gộp TB của xiên đã chọn |
|---|---|---|---|---|---|
| Greedy | 22 | 14.5% | 0 | 0.4217 | 0.0413% |
| Annealing | 19 | 12.5% | 0 | 0.3834 | 0.0409% |

Phân phối số chân trúng mỗi vòng (0/1/2/3/4):

| Bộ chọn | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Greedy | 18 | 18 | 2 | 0 | 0 |
| Annealing | 21 | 15 | 2 | 0 | 0 |

Nhãn xiên — greedy: 38 chính thức / 0 tham khảo; annealing: 38 chính thức / 0 tham khảo (pool D3 giống hệt cho cả hai: sàn chân 10%, thiếu 4 chân đạt sàn thì điền theo xác suất và gắn nhãn tham khảo).

## 5. Calibration — xác suất modal dự đoán vs tỉ lệ trúng thật

| Bin xác suất | v1: n / dự đoán TB / trúng thật | Superposition: n / dự đoán TB / trúng thật |
|---|---|---|
| 0.00-0.08 | 0 / — / — | 1 / 0.073 / 0.0% |
| 0.08-0.10 | 48 / 0.096 / 4.2% | 44 / 0.095 / 9.1% |
| 0.10-0.12 | 166 / 0.111 / 9.6% | 152 / 0.111 / 7.2% |
| 0.12-0.15 | 150 / 0.132 / 16.0% | 157 / 0.131 / 15.9% |
| 0.15-0.20 | 11 / 0.172 / 9.1% | 19 / 0.164 / 5.3% |
| 0.20-1.00 | 5 / 0.291 / 20.0% | 7 / 0.266 / 14.3% |

## 6. Phân xử theo cổng giai đoạn (quantum-method.md §5)

- **Cổng giai đoạn B (superposition):** yêu cầu log loss hỗn hợp ≤ log loss v1. Kết quả: 3.0420 vs 3.0297 → **KHÔNG ĐẠT** đối với proxy dữ liệu này. Lưu ý cổng chính thức trong tài liệu phương pháp đòi shadow ≥ 2 vòng live với trọng số tin tức thật — backtest này là bằng chứng về cơ chế, không thay thế shadow live.
- **Cổng giai đoạn C (annealing):** yêu cầu chân xiên do annealing chọn không thua greedy về tỉ lệ trúng và log loss thực tế. Kết quả: chân trúng 19 vs 22, log loss nhị phân/chân 0.3834 vs 0.4217 → **KHÔNG ĐẠT** trên mùa này (cổng chính thức đòi ≥ 4 vòng shadow live).

## 7. Giới hạn — nói thẳng

- **Không backtest được:** tầng thị trường / KL divergence (dữ liệu không có odds tỷ số lịch sử) và trọng số kịch bản theo tin tức của Yumi (không có tin lực lượng lịch sử dạng có cấu trúc). Hai tầng này chỉ có thể kiểm chứng bằng shadow live; tài liệu này không mô phỏng chúng và không suy ra kết luận nào về chúng.
- Trạng thái mật độ chỉ nhìn lịch league trong dữ liệu football-data — mật độ cúp châu Âu / cúp quốc nội vô hình với proxy này, nên hiệu ứng xoay tua thật bị đánh giá thiếu.
- Fit phong độ đầu mùa dùng cuối mùa 2425 (đội hình đã thay đổi sau chuyển nhượng) và ba đội lên hạng không có data Premier League trong cửa sổ phong độ — lambda phong độ của họ dựa vào tham số khởi tạo, được giảm nhẹ nhờ co về lambda cơ sở.
- Một mùa duy nhất (380 trận) là mẫu nhỏ cho kết luận về xiên: số vòng 4/4 kỳ vọng ở cỡ xác suất gộp ~0,04% mỗi vòng là gần 0, nên 0 vòng 4/4 (nếu xảy ra) không phải bằng chứng phương pháp hỏng — thước đo chính là log loss và tỉ lệ trúng theo chân.
- Các giá trị cố định của proxy (trọng số 0,35 / 0,25, hệ số 0,92 / 1,05, alpha 0,5, gamma 0,05, c_ij theo khung giờ) là giá trị khai báo trước; đổi chúng sau khi đã thấy kết quả mùa này rồi chạy lại sẽ là tự lừa — muốn chỉnh phải kiểm chứng trên mùa khác.

