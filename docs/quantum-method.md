# Phương pháp lượng tử — DiamondX10 Premier

**Tên đầy đủ:** Quantum-Inspired Exact-Score Method (phương pháp tỷ số chính xác lấy cảm hứng lượng tử).
**Nói thẳng ngay từ đầu:** phương pháp chạy hoàn toàn trên máy cổ điển (VM của BU). "Lượng tử" ở đây là **cấu trúc xác suất** của phương pháp — superposition (chồng chập kịch bản), collapse (sụp đổ trạng thái khi đội hình công bố), entanglement (ràng buộc tương quan giữa các chân xiên), measurement (đo lường = chấm điểm) — không phải phần cứng lượng tử, và BU không bao giờ quảng bá khác đi.

Tài liệu này cụ thể hoá: từng thành viên làm gì, dùng thuật toán gì, theo các bước nào, và phương án triển khai theo giai đoạn. Các quyết định nền (D1–D6, biên bản 2026-12-09) vẫn giữ nguyên; tài liệu này xây tầng phương pháp lên trên chúng.

---

## 1. Ý tưởng cốt lõi

Một trận đấu trước giờ bóng lăn **không có một phân phối tỷ số duy nhất** — nó là chồng chập của nhiều trạng thái có thể xảy ra: tiền đạo chủ lực đá chính hay dự bị, đối thủ pressing tầm cao hay lùi sâu, đội khách xoay tua vì cúp châu Âu hay tung đội hình mạnh nhất. Mỗi trạng thái cho một cặp lambda khác nhau, và do đó một ma trận tỷ số khác nhau.

Phương pháp cổ điển (v1 hiện tại) lấy **một** cặp lambda duy nhất rồi ra một ma trận — tức là ép trận đấu vào một trạng thái trước khi có đủ thông tin. Phương pháp lượng tử giữ trận đấu ở dạng **hỗn hợp xác suất của các trạng thái** cho tới khi thông tin thật (đội hình công bố) làm nó "sụp đổ" về một trạng thái. Xiên 4 không chọn độc lập từng chân mà tối ưu **toàn cục** trên cả tổ hợp, có tính tương quan giữa các chân.

Ba khác biệt so với v1:
1. **Ma trận tỷ số = hỗn hợp theo trọng số của các ma trận kịch bản** (không phải một lambda duy nhất).
2. **Chọn xiên = bài toán tối ưu tổ hợp** (dạng QUBO, giải bằng ủ mô phỏng — simulated annealing), thay vì xếp hạng modal score rồi lấy top 4.
3. **Có bước collapse**: khi đội hình chính thức ra (~60–75 phút trước trận), trọng số kịch bản sụp về trạng thái đã xảy ra, ma trận tính lại — dùng để kiểm toán hỗn hợp và, với trận đá sớm, cập nhật trước giờ publish.

---

## 2. Công thức lõi

**Trạng thái cơ sở (base state)** — Dixon–Coles như v1:

    λ_home = exp(μ + att_home − def_away + home_adv)
    λ_away = exp(μ + att_away − def_home)
    P(x,y) = τ_ρ(x,y) · Poisson(x; λ_home) · Poisson(y; λ_away)

với τ_ρ là hiệu chỉnh Dixon–Coles cho 4 ô tỷ số thấp (0-0, 1-0, 0-1, 1-1), xi suy giảm thời gian theo backtest (hiện 0,001).

**Chồng chập kịch bản (superposition)** — mỗi trận f có K_f kịch bản (thường 2–4). Kịch bản k nhân lambda cơ sở với các hệ số riêng:

    λ_home^(k) = λ_home · m_home^(k),   λ_away^(k) = λ_away · m_away^(k)
    M_f = Σ_k w_k · DC(λ_home^(k), λ_away^(k); ρ),   Σ_k w_k = 1

M_f là ma trận tỷ số cuối của trận — một hỗn hợp, không phải một điểm ước lượng.

**Kiểm chứng thị trường (market check)** — từ odds tỷ số của nhà cái:

    q_ij = (1/o_ij) / Σ_ij (1/o_ij)        (chuẩn hoá, khử overround theo tỉ lệ)
    D_KL(M_f ‖ Q_f) > 0,15 nats → cờ đỏ: Rich điều tra, Yuling phân xử trước khi chốt.

**Chọn xiên (entanglement + tối ưu)** — biến nhị phân x_{f,s} ∈ {0,1} cho từng ứng viên (trận f, tỷ số s trong top-N của trận đó). Mục tiêu dạng QUBO:

    maximize  Σ x_{f,s} · log p_{f,s}
            − γ · Σ_{(i,j)} x_i x_j · c_ij          (phạt tương quan giữa các chân)
            − phạt vi phạm ràng buộc

Ràng buộc cứng: đúng 1 chân mỗi trận, đúng 4 trận, mỗi chân p ≥ 10% (luật D3). c_ij là hệ số tương quan giữa hai chân (cùng khung giờ → cùng điều kiện thời tiết; cùng phụ thuộc một nguồn tin lực lượng; hai trận cùng chịu một yếu tố lịch đấu). Giải bằng **simulated annealing** (lịch nhiệt độ hình học, nhiều lần khởi động lại), đối chiếu với lời giải greedy xếp hạng — lấy lời giải tốt hơn theo hàm mục tiêu, và ghi cả hai vào file dự đoán để chấm điểm so sánh về sau.

**Collapse** — khi đội hình chính thức công bố: đặt w = 1 cho kịch bản đã xảy ra, 0 cho các kịch bản còn lại của trận đó, tính lại M_f. Độ chênh log loss giữa bản hỗn hợp và bản collapse được ghi vào báo cáo chấm điểm — đó là "chi phí của sự chưa chắc chắn", thước đo chất lượng của tầng kịch bản.

**Đo lường (measurement)** — sau vòng đấu: log loss trên toàn ma trận từng trận, tỉ lệ trúng theo chân, phân phối số chân trúng từ Monte Carlo đối chiếu thực tế, biểu đồ calibration theo thập phân vị xác suất.

---

## 3. Phân vai cụ thể — ai làm gì, thuật toán gì

### Kel — Data & Infrastructure (chủ pipeline)
- **Việc:** ingest dữ liệu (football-data.co.uk, fixtures, odds snapshots), fit Dixon–Coles, viết bộ giải annealing và engine Monte Carlo, harness backtest, đóng gói run 1 lệnh.
- **Thuật toán:** MLE cho Dixon–Coles (scipy L-BFGS-B, trọng số suy giảm mũ theo thời gian); simulated annealing cho QUBO chọn xiên (lịch nhiệt T giảm hình học, ≥ 20 lần restart, giữ nghiệm tốt nhất); Monte Carlo vector hoá bằng numpy (100.000 vòng mô phỏng mỗi lần audit, lấy mẫu trực tiếp từ ma trận tỷ số cuối).
- **Sản phẩm:** lambda cơ sở + ma trận cơ sở trước 15:00 T7; bộ giải chọn xiên chạy ≤ 5 phút; báo cáo Monte Carlo kèm báo cáo chấm điểm T2.

### LJ — Quant models (chủ tầng mô hình)
- **Việc:** nghiên cứu biến thể mô hình, xây engine chồng chập kịch bản, phân tích calibration, giữ vai trò phản biện số học cho mọi thay đổi.
- **Thuật toán:** bivariate Poisson và kiểm định overdispersion (so sánh phương sai bàn thắng thực tế vs Poisson — nếu lệch hệ thống thì thử negative binomial); **hierarchical Bayesian partial pooling** cho sức mạnh đội mới lên hạng (co cụm về trung bình nhóm thay vì tin hoàn toàn data hạng Nhất — thay cho hiệu chỉnh trừ tay ở D2 khi đủ dữ liệu); mixture builder trộn các ma trận kịch bản theo trọng số; phân tích calibration (reliability bins, hệ số dốc calibration).
- **Sản phẩm:** engine kịch bản production trước giai đoạn B; báo cáo calibration mỗi 4 vòng; đề xuất biến thể mô hình kèm bằng chứng backtest (không đề xuất nào lên production thiếu backtest thắng baseline).

### Yumi — Lực lượng (chủ cây kịch bản)
- **Việc:** xây cây kịch bản cho từng trận: tiền đạo chủ lực đá chính / dự bị / vắng; trụ cột phòng ngự trở lại / chưa; xoay tua sau cúp châu Âu hay không. Mỗi kịch bản kèm trọng số w và cặp hệ số nhân lambda.
- **Thuật toán:** cây kịch bản rời rạc có trọng số xác suất (discrete scenario tree); trọng số suy từ tin đội hình dự kiến của các nguồn tin cậy + tiền lệ xoay tua của HLV đó (tần suất xoay tua theo mật độ lịch đấu, thống kê từ dữ liệu quá khứ); hệ số nhân lambda theo khung đã thống nhất ở tài liệu hệ thống TA+FA (vắng tiền đạo chủ lực −20% lambda đội nhà, mất trung vệ trụ cột +15% lambda đối thủ, v.v.), mọi hệ số đều ghi lý do + nguồn (luật D6).
- **Sản phẩm:** file kịch bản của vòng (mỗi trận 2–4 kịch bản, trọng số cộng đúng bằng 1) trước 16:00 T7.

### Kathy — Chiến thuật & lịch đấu (chủ trường ngữ cảnh)
- **Việc:** phân tích tương tác lối chơi hai đội và các yếu tố lịch đấu/động lực; đồng thời xây "trường tương quan" của vòng — những yếu tố chung làm các trận không độc lập với nhau.
- **Thuật toán:** ma trận tương tác phong cách (style-interaction matrix: pressing tầm cao gặp build-up yếu → cộng lambda từ tình huống đoạt bóng ở 1/3 sân cuối; hai đội cùng low-block → trừ tổng lambda); đặc trưng mật độ thi đấu (số ngày nghỉ, phút thi đấu tích luỹ 14 ngày, di chuyển cúp châu Âu) đưa vào trọng số kịch bản xoay tua; bản đồ tương quan vòng đấu (cùng khung giờ → thời tiết chung theo thành phố, cùng áp lực lịch đấu) → ma trận hệ số c_ij nạp cho bộ giải QUBO.
- **Sản phẩm:** ghi chú tương tác từng cặp đấu + ma trận tương quan của vòng trước 17:30 T7.

### Rich — Thị trường (chủ kiểm chứng odds)
- **Việc:** chụp odds tỷ số tại hai thời điểm (mở cửa vòng và trước publish), dựng ma trận thị trường ngầm định, đo độ lệch với ma trận mô hình, theo dõi biến động odds.
- **Thuật toán:** khử overround bằng chuẩn hoá tỉ lệ (và đối chiếu phương pháp Shin khi độ lệch lớn); **KL divergence** từng trận giữa ma trận mô hình và ma trận thị trường; quy tắc phủ quyết mềm: chân xiên nào có xác suất thị trường thấp hơn 60% xác suất mô hình mà không giải thích được bằng tin cụ thể thì gắn cờ, Yuling quyết cuối; log biến động odds (mở → chốt) làm dữ liệu hiệu chỉnh cho các vòng sau.
- **Sản phẩm:** bảng divergence từng trận + danh sách cờ trước 18:00 T7.

### Yuling Pan — Tổng hợp (chủ quyết định cuối của BU)
- **Việc:** nhận ma trận hỗn hợp + báo cáo divergence + ma trận tương quan; chạy/kiểm tra kết quả chọn xiên (annealing vs greedy); áp luật D3 (sàn 10%, nhãn chính thức / tham khảo); ký file dự đoán và publish; chủ trì chấm điểm và quyết định thăng cấp giai đoạn.
- **Thuật toán (kỷ luật quyết định):** không sửa tay xác suất — chỉ được loại chân có cờ kèm lý do ghi rõ, hoặc hạ nhãn xiên xuống "tham khảo"; mọi can thiệp đều ghi vào file dự đoán để chấm điểm truy vết được.
- **Sản phẩm:** file dự đoán đã ký + bài publish trước 19:30 T7; biên bản thăng cấp/hạ cấp giai đoạn dựa trên log loss tích luỹ.

---

## 4. Các bước trong cửa sổ cuối tuần

| Giờ (T7, SGT) | Bước | Người | Đầu ra |
|---|---|---|---|
| 13:00 | Ingest dữ liệu mới nhất, fit lại Dixon–Coles | Kel | Lambda + ma trận cơ sở |
| 13:30 | Chụp odds mở cửa, dựng ma trận thị trường | Rich | Q_f cho mọi trận |
| 14:00–16:00 | Xây cây kịch bản từng trận | Yumi (+ Kathy cho kịch bản xoay tua) | Trọng số w, hệ số nhân |
| 16:30 | Trộn ma trận hỗn hợp (superposition) | LJ | M_f cuối mỗi trận |
| 17:30 | Ma trận tương quan vòng + ghi chú tương tác | Kathy | c_ij |
| 18:00 | Đo KL divergence mô hình vs thị trường, gắn cờ | Rich | Bảng divergence |
| 18:30 | Chọn xiên bằng annealing, đối chiếu greedy | Kel + LJ | Xiên 4 + xác suất thật |
| 19:00 | Tổng hợp, áp luật D3, ký | Yuling | File dự đoán |
| 19:30 | Publish repo + kênh Insights | Yuling | Bài publish |
| ~19:15–20:15 | Collapse audit cho trận đá sớm (đội hình ra trước publish thì cập nhật; sau publish thì chỉ ghi audit) | LJ | Log collapse |
| 02:00 T2 | Chấm điểm: log loss, chân trúng, Monte Carlo audit, chi phí collapse | Kel + Yuling | Báo cáo vòng |

---

## 5. Phương án triển khai theo giai đoạn

- **Giai đoạn A — v1 (đang chạy, cửa sổ 12/12):** Dixon–Coles một lambda + điều chỉnh FA dạng hệ số nhân đơn điểm (theo biên bản D1–D6). Mục đích: có baseline log loss thật để mọi giai đoạn sau phải thắng.
- **Giai đoạn B — Superposition (mục tiêu: từ vòng đấu thứ 3):** đưa cây kịch bản + ma trận hỗn hợp vào production. **Cổng thăng cấp:** log loss hỗn hợp ≤ log loss v1 trên tối thiểu 2 vòng chạy song song (shadow) — LJ chấm, Yuling ký.
- **Giai đoạn C — Tối ưu xiên + collapse (mục tiêu: từ vòng đấu thứ 6):** chọn xiên bằng annealing/QUBO thay greedy; collapse audit thành phần cố định của báo cáo. **Cổng thăng cấp:** chân xiên do annealing chọn có log loss thực tế và tỉ lệ trúng không thua greedy trên tối thiểu 4 vòng shadow.
- **Nguyên tắc xuyên suốt:** mọi giai đoạn chạy shadow song song trước khi thay production; số liệu phân xử, không tranh luận bằng cảm tính; paper-only tuyệt đối ở mọi giai đoạn.

## 6. Giới hạn nói thẳng

- Đây là phương pháp **quantum-inspired trên máy cổ điển**; không có lợi thế phần cứng lượng tử nào, và BU không tuyên bố có.
- Superposition chỉ tốt khi cây kịch bản và trọng số của Yumi tốt — trọng số kịch bản sai hệ thống sẽ làm ma trận hỗn hợp **tệ hơn** v1; đó là lý do có cổng shadow ở giai đoạn B.
- Tương quan giữa các chân (c_ij) hiện là ước lượng chuyên gia của Kathy, chưa phải hệ số học từ dữ liệu — cần tối thiểu một mùa số liệu mới hiệu chuẩn được; trước đó γ trong hàm mục tiêu giữ nhỏ để phạt tương quan chỉ là lực cản nhẹ, không lấn át xác suất.
- Xác suất trúng xiên 4 vẫn ở cỡ 1 trên vài nghìn mỗi vòng dù phương pháp tốt đến đâu — phương pháp lượng tử cải thiện **chất lượng xác suất** (log loss, calibration), không hứa hẹn biến điều gần như không thể thành có thể.
