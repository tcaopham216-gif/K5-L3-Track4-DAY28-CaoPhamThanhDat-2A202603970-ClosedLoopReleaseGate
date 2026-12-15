# Báo cáo & Phiếu phát hành v2 · Lab Day 28 (Buổi 13)

- **MSHV:** 2A202603970
- **Họ và tên:** Cao Phạm Thành Đạt
- **Lớp (L3/L4):** L3

## 1. Dự đoán

Điền 5 dự đoán **trước khi** chạy `python run.py all` (kiểm tra bằng `python run.py check CP0`):

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Bộ nhận thức `det-v2` có độ trễ trung bình ~27 ms (nhỏ hơn ngân sách 33,3 ms ở 30 Hz). Khi phát lại theo thời gian thực trên cảnh đông người, tỷ lệ rớt khung có bằng 0 % không? | Không. Độ trễ trung bình dưới 33,3 ms vẫn có thể đi kèm các khung cảnh đông người vượt ngân sách. |
| 2 | Planner `EgoMLP` chỉ đọc lịch sử tốc độ 1,5 s qua của chính robot (không nhìn vật cản) sẽ xếp hạng cao hay thấp trên sai số L2 vòng hở? Và chuyện gì xảy ra khi cho tự cầm lái vòng kín? | EgoMLP có thể đứng đầu hoặc gần đầu theo ADE nhờ tốc độ trong log có tính liên tục. Khi tự lái, nó dễ bị tụt hạng vì không quan sát vật cản và các lỗi điều khiển làm lệch trạng thái các bước sau. |
| 3 | Nếu giữ nguyên chuyển động đã ghi của xe bám đuôi trong log (phát lại không phản ứng), planner an toàn phanh sớm trước người đi bộ sẽ gặp hiện tượng gì? | Robot phanh sớm có thể bị xe bám đuôi đâm từ phía sau vì xe đó tiếp tục quỹ đạo cũ mà không giảm tốc. |
| 4 | Chạy thử 30 lượt đêm mưa không xảy ra va chạm nào (`0/30`): có đủ bằng chứng kết luận xác suất va chạm dưới 1 % ở mức tin cậy 95 % không? | Không. Với 30 lượt độc lập, cận trên một phía 95% của xác suất lỗi vẫn gần 10%. |
| 5 | Khi huấn luyện bù dữ liệu vòng kín bằng thuật toán DAgger (`PercMLP_plus`), sai số L2 vòng hở so với nhật ký người lái sẽ giảm (tốt hơn) hay tăng (kém hơn) so với `PercMLP`? | Dự đoán ADE sẽ tăng. DAgger bổ sung các trạng thái phát sinh khi policy tự điều khiển và có thể làm quỹ đạo khác log người lái hơn. |

## 2. Phát lại nhật ký và kiểm toán lát cắt (CP1 · Chặng 1)

- Manifest lỗi thiếu `calib_id`. Thiếu mã này thì không truy được cấu hình hiệu chuẩn cảm biến và không thể bảo đảm tái lập kết quả trên cùng đầu vào.
- Lần chạy lại trên GPU lệch tối đa 0,00004, trong dung sai 0,0001. Ca sai thứ tự thông điệp lệch tối đa 0,22 và có 2,67% phần tử vượt dung sai.
- `det-v2` có độ trễ trung bình **27,27 ms** và rớt **15,67%** khung ở ngưỡng 33,3 ms. Ngưỡng tính theo từng khung nên độ trễ trung bình thấp vẫn có thể đi kèm tỷ lệ rớt khung cao.
- Recall của `day_occluded` giảm **9,3 điểm phần trăm**, vượt mức giảm cho phép 2 điểm. `night_rain` tăng 40,5 điểm phần trăm. Hai lát cắt dẫn đến hai kết luận khác nhau về cùng bộ nhận thức.

## 3. Vòng hở so với vòng kín (CP2 · Chặng 2)

| Planner | ADE vòng hở (m) | Điểm vòng kín | Tỷ lệ va chạm vòng kín |
| --- | ---: | ---: | ---: |
| `EgoMLP` | 0,0311 | 0,8001 | 6,67% |
| `ConstVel` | 0,2514 | 0,0267 | 96,67% |
| `SafeRule` | 0,3640 | 0,9950 | 0% |
| `PercMLP_plus` | 0,6077 | 1,0000 | 0% |
| `PercMLP` | 0,8996 | 0,6467 | 20,00% |

`EgoMLP` dẫn đầu vòng hở và tụt xuống hạng 3 vòng kín. Lịch sử vận tốc giúp dự đoán tốt khi log còn bám quỹ đạo của người lái. Khi tự điều khiển, `EgoMLP` thiếu tín hiệu vật cản để cập nhật lệnh phanh và lỗi ở bước trước làm thay đổi trạng thái ở bước sau. `PercMLP` có nhận thức nhưng gặp các khoảng hở và tốc độ áp sát ít xuất hiện trong log huấn luyện. `PercMLP_plus` học thêm từ các trạng thái do policy tạo ra và đứng đầu vòng kín. Tương quan Spearman giữa hai bảng là **−0,20**.

## 4. Kịch bản và tác nhân phản ứng (CP3 · Chặng 4–5)

Trên 60 lượt chạy `SafeRule`, chuyển từ `replay` sang `reactive` giảm số va chạm đuôi từ **59 xuống 0**. Phát lại cứng giữ xe sau trên quỹ đạo cũ kể cả khi robot đã phanh sớm. Tác nhân phản ứng giảm tốc theo khoảng hở và tốc độ áp sát. Phân vị 10% của TTC nhỏ nhất với `SafeRule` là 1,696 s ở chế độ phản ứng.

90 đoạn log tự nhiên phủ **9/20 ô (45%)**. Các mẫu tập trung vào một số tổ hợp khoảng hở và tốc độ, nên thêm nhiều mẫu vào cùng ô vẫn để trống 11 ô. Trên lưới 30 ca cắt ngang, `PercMLP` va chạm **30/30**, còn `PercMLP_plus` va chạm **0/30**. Trần lực phanh của `PercMLP` khiến robot không giảm đủ tốc độ khi vật cản cắt vào sát. Trong miền đã quét, `PercMLP` chưa có khoảng hở an toàn ở bất kỳ mức trễ nào, còn biên đo được của `PercMLP_plus` là 1,4 m ở cả năm mức trễ.

## 5. Thống kê, chẩn đoán và cổng phát hành (CP4–CP5 · Chặng 3, 6 và 7)

| Cấu hình | Thành công trên 60 kịch bản | Wilson 95% |
| --- | ---: | --- |
| `v1` | 53/60 | [77,82%, 94,23%] |
| `v2_monolith` | 33/60 | [42,49%, 66,91%] |
| `v2_staged_patch` | 59/60 | [91,14%, 99,71%] |

- Scene-Cluster Bootstrap 95% của `v2_staged_patch` là **[95%, 100%]**. Phép lấy mẫu lại giữ các lượt cùng cảnh trong một cụm để bảo toàn phụ thuộc. Bảng ghép cặp có 52 cùng đạt, 1 chỉ `v1` đạt, 7 chỉ bản vá đạt và 0 cùng trượt. **8 cặp bất đồng** là các ca cần mở log để xác định nguyên nhân. Mức cải thiện ròng trên cùng tập là 10 điểm phần trăm.
- Với 0/30 lượt độc lập có va chạm, cận trên một phía 95% là **9,50%** theo công thức nhị thức chính xác. Xấp xỉ `3/N` cho 10%.
- Oracle Substitution xác định **nhận thức** là nút thắt. Loại bỏ bỏ sót vật cản nâng tỷ lệ thành công từ 55,00% lên 88,33% (**+33,33 điểm phần trăm**). Thay planner tăng 10 điểm. Phép thay riêng độ trễ nhận thức cho chênh −5 điểm trên tập này, vì vậy kết quả đo ủng hộ ưu tiên xử lý bỏ sót.
- Lá chắn bọc `PercMLP` chọn TTC **1,1 s** và lực phanh **1,6 m/s²** trên 24 kịch bản tuning. Trên 36 kịch bản tách riêng, tỷ lệ va chạm là **0/36** và điểm vòng kín trung bình **1,000**.

| Ứng viên | Quyết định | Quy tắc bị chặn |
| --- | --- | --- |
| `v2_monolith` | `ROLLBACK` | R2, R3, R4, R5, R6 |
| `v2_dagger_only` | `HOLD` | R2, R3, R4, R6 |
| `v2_staged_patch` | `PROMOTE` | Không có |

`v2_monolith` kích hoạt ngưỡng khẩn cấp vì 100% ô va chạm, vượt 40%. `v2_dagger_only` xử lý được va chạm trên lưới nhưng vẫn rớt 15,67% khung, suy giảm Recall 9,3 điểm ở lát cắt xấu nhất và có cận Wilson dưới 52,36%. Ứng viên được chọn là **`v2_staged_patch`**, hành động **`PROMOTE`**, với cận Wilson dưới 91,14%, 0% va chạm trên lưới và 0,50% rớt khung.

| Tỷ lệ thành công | 0 ms | 100 ms | 200 ms |
| --- | ---: | ---: | ---: |
| `v1` | 88,33% | 88,33% | 88,33% |
| `v2` chưa vá nhận thức | 65,00% | 65,00% | 65,00% |
| `v2` đã vá | 98,33% | 98,33% | 98,33% |

Các đường đều phẳng từ 0 đến 200 ms. Chênh lệch xuất hiện ngay từ 0 ms, phù hợp với ảnh hưởng của nhận diện muộn hoặc bỏ sót vật cản. R6 chỉ cung cấp bằng chứng ở mức trễ đã đo. Muốn đánh giá độ trễ lớn hơn cần mở rộng dải thử, kết hợp vật cản bị che khuất và các ca cắt ngang sát.

| Lỗi | Sửa ở đâu | Sai lệch nếu để sót |
| --- | --- | --- |
| B1 | `replay.realtime_drop_rate` so từng khung với ngân sách 33,3 ms | So trung bình khiến CP1 báo 0% rớt khung và có thể cho ứng viên vượt R2. |
| B2 | `open_vs_closed.closed_loop_score` trả 0 ngay khi va chạm | Trừ một hằng số vẫn cho lượt va chạm điểm dương và làm lệch thứ hạng vòng kín. |
| B3 | `diagnosis.rule_of_three_upper_bound` dùng cận trên nhị thức | Gán rủi ro bằng 0 phóng đại độ chắc chắn khi số lượt chạy ít. |
| B4 | `release_gate.stress_degradation_drop` lấy tỷ lệ ở 0 ms trừ tỷ lệ ở 200 ms | Đảo dấu làm suy giảm có vẻ là cải thiện. |

## 6. Đối chiếu dự đoán và lộ trình khắc phục

| Dự đoán | Đối chiếu với kết quả |
| --- | --- |
| 1 | Đúng. Mức trung bình 27,27 ms đi kèm 15,67% khung vượt ngân sách. |
| 2 | Đúng. `EgoMLP` đứng đầu vòng hở với ADE 0,0311 m và rơi xuống hạng 3 vòng kín với điểm 0,8001. |
| 3 | Đúng. 59 va chạm đuôi biến mất khi tác nhân phía sau có thể phản ứng. |
| 4 | Đúng. Cận trên 95% là 9,50%, cao hơn mức 1% cần chứng minh. |
| 5 | Lệch. ADE của `PercMLP_plus` giảm từ 0,8996 m xuống 0,6077 m. Dữ liệu DAgger cải thiện vòng kín và tình cờ cũng đưa dự đoán gần hơn với log đối chiếu trong lần đo này. |

Trước lần triển khai tiếp theo, ưu tiên thu thêm `day_occluded` ở góc tường và các tổ hợp khoảng hở nhỏ, tốc độ áp sát cao thuộc 11 ô còn trống. Giữ ca `night_rain` trong tập kiểm thử để xác nhận mức tăng Recall được duy trì. Cho bản vá chạy bóng cạnh `v1`, đồng bộ log theo thời gian, lưu `calib_id` và mở lại các cặp bất đồng để phân biệt bỏ sót, nhận diện muộn và phanh yếu. Sau khi đo được trễ truyền lệnh thực tế, mở rộng stress-test nếu phần đuôi phân phối vượt 200 ms, rồi kiểm tra lại cả sáu quy tắc trước khi tăng phạm vi triển khai.
