# Backtest thông tin — superposition từ thông tin trước trận (odds + shots + xG)

Runtime 85s. Số liệu từ `output/backtest-info-2526.json` do `src/backtest_info.py` sinh ra — chạy lại 1 lệnh là tái lập.

## 1. Protocol — kỷ luật dev/test

- **Mùa phát triển 2024/25:** chọn mọi hằng số tự do trên mùa này (walk-forward cùng protocol). **Mùa kiểm tra 2025/26:** hằng số đã đóng băng, chạy đúng 1 lần, không chỉnh gì sau khi thấy kết quả.
- Test dùng đúng protocol của `src/backtest.py`: vòng đấu thật (RoundNumber), cửa sổ mở rộng từ 2324, xi = 0,001, train nghiêm ngặt trước giờ đá đầu tiên của vòng.
- Ba cách tiếp cận: (a) v1 baseline — tính lại ở đây và đối chiếu bản backtest đầu (tính lại 3.0297 vs đã lưu 3.0297); (b) superposition proxy đầu tiên — **dùng lại số** từ `output/backtest-2526.json`, không chạy lại; (c) superposition thông tin (bản này).

## 2. Công thức đã khai báo (src/quantum_info.py)

- **State B (thị trường):** khử vig tỉ lệ odds B365 1X2 + O/U 2.5; tìm (λ_home, λ_away) khớp nhất (SSE nhỏ nhất) với xác suất ngầm định qua ma trận Poisson hiệu chỉnh tau (dùng rho của model cơ sở). Chất lượng fit: RMSE trung bình trên 4 xác suất đích = 0.0054; kiểm chéo Asian handicap: chênh lệch trung bình giữa xác suất cover ngầm định của ma trận thị trường và odds AH = 0.0335 (n = 759).
- **State C (form-shots) / State D (xG):** hệ số nhân lambda = clip((att_T × def_đối thủ)^e, 0.70, 1.45), với att/def là tỉ lệ cơ hội tạo ra / bị tạo ra trên trung bình giải trong 5 trận gần nhất trước vòng (chỉ dùng trận đã đá — thông tin hợp lệ trước giờ bóng lăn). C dùng shots on target; D dùng xG Understat (qua mirror xGTables, đã kiểm chứng khớp tỷ số 380/380 cả 3 mùa).
- **Trọng số hỗn hợp:** độ bất đồng model–thị trường d = |ln(λ_model/λ_market)| cộng hai phía; w_B = clip(a + b·d, 0, cap); w_C, w_D hằng số; w_A phần còn lại (sàn 0,05).
- **Hằng số đóng băng (chọn trên 2024/25, lưới 2916 tổ hợp):** e_C = 0.25, e_D = 0.25, a = 0.4, b = 1.5, cap = 0.9, w_C = 0.1, w_D = 0.0.

## 3. Mùa phát triển 2024/25 — vì sao chọn các hằng số này

| State đơn lẻ | Log loss TB (dev) |
|---|---|
| A_base | 3.0265 |
| B_market | 2.9457 |
| C_form_e0.25 | 3.0445 |
| D_xg_e0.25 | 3.0492 |
| C_form_e0.5 | 3.0842 |
| D_xg_e0.5 | 3.0993 |
| C_form_e0.75 | 3.1190 |
| D_xg_e0.75 | 3.1419 |
| **Hỗn hợp tốt nhất trên dev** | **2.9477** |

Hỗn hợp đóng băng chạy full-metric trên dev: log loss 2.9477, trúng modal 11.6%, top-5 47.1%. (Đây là số in-sample của mùa phát triển — chỉ để tham chiếu, không phải bằng chứng.)

## 4. Kết quả mùa kiểm tra 2025/26 (380 trận)

| Cách tiếp cận | Log loss TB | Trúng modal | Trúng top-5 | P TB gán cho tỷ số thật |
|---|---|---|---|---|
| (a) v1 baseline | 3.0297 | 11.6% | 50.5% | 0.0681 |
| (b) Superposition proxy (số dùng lại) | 3.0420 | 11.1% | 49.2% | 0.0675 |
| (c) Superposition thông tin | 2.8692 | 12.4% | 48.9% | 0.0692 |

Chênh lệch log loss (thông tin − v1): **-0.1605** (âm = tốt hơn).

State đơn lẻ trên mùa kiểm tra (chẩn đoán):

| State | Log loss TB (test) | Log loss TB (dev) |
|---|---|---|
| A_base | 3.0297 | 3.0265 |
| B_market | 2.8685 | 2.9457 |
| C_form_e0.25 | 3.0359 | 3.0445 |
| D_xg_e0.25 | 3.0509 | 3.0492 |
| C_form_e0.5 | 3.0605 | 3.0842 |
| D_xg_e0.5 | 3.0880 | 3.0993 |
| C_form_e0.75 | 3.0875 | 3.1190 |
| D_xg_e0.75 | 3.1208 | 3.1419 |

## 5. Chọn xiên greedy (38 vòng)

| Ma trận nguồn | Chân trúng / 152 | Tỉ lệ | Vòng 4/4 | Log loss nhị phân / chân |
|---|---|---|---|---|
| Greedy trên v1 | 23 | 15.1% | 0 | 0.4309 |
| Greedy trên thông tin | 26 | 17.1% | 0 | 0.4619 |

## 6. Calibration — superposition thông tin vs v1

| Bin | v1: n / dự đoán / trúng | Thông tin: n / dự đoán / trúng |
|---|---|---|
| 0.00-0.08 | 0 / — / — | 0 / — / — |
| 0.08-0.10 | 48 / 0.096 / 4.2% | 19 / 0.097 / 5.3% |
| 0.10-0.12 | 166 / 0.111 / 9.6% | 170 / 0.113 / 8.2% |
| 0.12-0.15 | 150 / 0.132 / 16.0% | 189 / 0.129 / 16.9% |
| 0.15-0.20 | 11 / 0.172 / 9.1% | 2 / 0.155 / 0.0% |
| 0.20-1.00 | 5 / 0.291 / 20.0% | 0 / — / — |

## 7. Phân xử cổng giai đoạn B

- Yêu cầu: log loss hỗn hợp ≤ log loss v1 trên mùa kiểm tra. Kết quả: 2.8692 vs 3.0297 → **ĐẠT**.

## 8. Giới hạn — nói thẳng

- Odds B365 trong file là odds trước trận do football-data ghi lại (bộ B365* mở trận; bộ closing B365C* cũng tồn tại trong file nhưng protocol này dùng bộ đã khai báo).
- Ba đội lên hạng không có dữ liệu EPL mùa trước: đầu mùa hệ số thông tin của họ = 1,0 cho tới khi đủ 2 trận — cả ở state shots lẫn xG.
- State xG dùng xG của chính các trận đã đá (thông tin trước trận của trận kế tiếp) — hợp lệ, nhưng xG lịch sử của Understat là bản đã chốt sau trận, không phải xG real-time.
- Lưới hằng số trên mùa phát triển vẫn có rủi ro overfit mùa phát triển; chênh lệch dev → test được trình bày đầy đủ ở mục 3–4 để tự đánh giá.
- Trọng số kịch bản theo tin tức của Yumi vẫn không nằm trong backtest này; bản này kiểm chứng tầng thông tin odds/shots/xG, không thay thế shadow live cho tầng tin tức.

## 9. Phân tích — cổng ĐẠT, nhưng ai mang về phần thắng?

Nói thẳng để không tự lừa nhau khi đọc con số −0,1605:

- **Toàn bộ phần thắng đến từ State B (thị trường).** Trên mùa kiểm tra, state thị trường *đứng một mình* đạt log loss 2,8685 — còn **tốt hơn cả hỗn hợp** (2,8692, chênh +0,0007). Trên mùa phát triển cũng vậy: B đứng một mình 2,9457 vs hỗn hợp tốt nhất 2,9477. Hỗn hợp không cộng thêm gì lên trên state thị trường; nó chỉ *không làm hỏng* state thị trường, nhờ trọng số bất đồng đã đẩy w_B lên gần cap 0,9.
- **Hai state thông tin phía model đều làm hại, ở cả hai mùa và mọi exponent:** form-shots (test 3,0359–3,0875 vs base 3,0297) và xG (3,0509–3,1208). Lưới phát triển đã tự loại xG (w_D = 0) và ép form-shots về mức tối thiểu của lưới (w_C = 0,10 — lưu ý lưới w_C không có giá trị 0, một thiếu sót thiết kế của lưới: form-shots bị *ép* phải có mặt tối thiểu 10%).
- **Vì sao odds thắng đậm như vậy:** odds B365 trước trận đã nén sẵn tin đội hình, chấn thương, động lực và dòng tiền — đúng những "thông tin cũ" mà model Dixon–Coles chỉ-bàn-thắng không nhìn thấy. Đảo ngược odds ra lambda (RMSE fit 0,0054 trên 4 xác suất đích; kiểm chéo AH lệch trung bình 0,0335) cho thấy cặp lambda thị trường là một ước lượng trước trận mạnh hơn hẳn lambda từ lịch sử bàn thắng. Đây là bằng chứng cho giá trị của *tầng thông tin thị trường*, không phải bằng chứng cho cơ chế trọng số bất đồng — cơ chế đó chủ yếu học được một điều: "hãy tin thị trường gần như tối đa".
- **Vì sao shots/xG ratio làm hại:** tỉ lệ 5 trận gần nhất rất nhiễu và phần lớn thông tin trong đó đã nằm trong fit bàn thắng (double counting) — nhân thêm hệ số chỉ khuếch đại nhiễu. xG đứng một mình còn tệ hơn shots ở mọi exponent, dù xG là thước đo chất lượng cơ hội tốt hơn trên lý thuyết; cách dùng đúng của xG (nếu có) nhiều khả năng là fit trực tiếp trên xG thay vì nhân hệ số lên lambda bàn thắng — chưa kiểm chứng ở đây.
- **Đánh đổi cần biết:** hỗn hợp thắng log loss và tỉ lệ trúng modal (12,4% vs 11,6%) nhưng *thua* top-5 (48,9% vs 50,5%) và log loss nhị phân theo chân xiên tệ hơn (0,4619 vs 0,4309) dù trúng nhiều chân hơn (26 vs 23). Ma trận nghiêng thị trường phẳng hơn ở đỉnh — tốt cho xác suất của tỷ số thật nói chung, chưa tốt hơn cho việc chọn chân xiên.
- **Hệ quả vận hành:** nếu đưa tầng này vào production, BU phụ thuộc vào feed odds B365 (hoặc tương đương) tại thời điểm publish — và "lợi thế" của BU lúc đó nằm ở khâu chọn xiên / kỷ luật, không còn nằm ở việc model nhìn trận đấu tốt hơn thị trường ở tầng 1X2.

