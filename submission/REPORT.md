# Báo cáo & Phiếu phát hành v2 · Lab Day 28 (Buổi 13)

- **MSHV:** 2A202603483
- **Họ và tên:** Đặng Long Nhật
- **Lớp (L3/L4):** L3

Đây là bản tham khảo do Codex thực hiện trên trình mô phỏng của lab.

## 1. Dự đoán

Codex ghi năm dự đoán dưới đây trước khi chạy `python run.py all` trên gói dữ liệu của MSHV.

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Bộ nhận thức `det-v2` có độ trễ trung bình ~27 ms (nhỏ hơn ngân sách 33,3 ms ở 30 Hz). Khi phát lại theo thời gian thực trên cảnh đông người, tỷ lệ rớt khung có bằng 0 % không? | Tỷ lệ rớt khung lớn hơn 0. Một phần khung đông người có thể vượt 33,3 ms ngay cả khi trung bình dưới ngân sách. |
| 2 | Planner `EgoMLP` chỉ đọc lịch sử tốc độ 1,5 s qua của chính robot (không nhìn vật cản) sẽ xếp hạng cao hay thấp trên sai số L2 vòng hở? Và chuyện gì xảy ra khi cho tự cầm lái vòng kín? | `EgoMLP` có thể đứng đầu theo ADE vì vận tốc gần đây dự báo tốt chuyển động trên log. Hạng vòng kín sẽ thấp hơn khi gặp vật cản bất ngờ. |
| 3 | Nếu giữ nguyên chuyển động đã ghi của xe bám đuôi trong log (phát lại không phản ứng), planner an toàn phanh sớm trước người đi bộ sẽ gặp hiện tượng gì? | Phanh sớm làm xe phía sau đến gần theo quỹ đạo đã ghi và gây va chạm đuôi giả. Tác nhân phản ứng sẽ loại bỏ phần lớn số va chạm đuôi này. |
| 4 | Chạy thử 30 lượt đêm mưa không xảy ra va chạm nào (`0/30`): có đủ bằng chứng kết luận xác suất va chạm dưới 1 % ở mức tin cậy 95 % không? | Chưa đủ. Với thử nghiệm độc lập, cận trên một phía từ quy tắc 3/N xấp xỉ 10%, cao hơn 1%. |
| 5 | Khi huấn luyện bù dữ liệu vòng kín bằng thuật toán DAgger (`PercMLP_plus`), sai số L2 vòng hở so với nhật ký người lái sẽ giảm (tốt hơn) hay tăng (kém hơn) so với `PercMLP`? | ADE của `PercMLP_plus` tăng vì các hành động sửa sai và phanh sớm có thể lệch khỏi quỹ đạo log. Điểm vòng kín dự kiến tăng nhờ giảm va chạm. |

## 2. Phát lại nhật ký và kiểm toán lát cắt (CP1 · Chặng 1)

Thẻ kê khai thiếu `calib_id`, làm mất căn cứ xác nhận hai lượt dùng cùng hiệu chuẩn cảm biến. Lượt phát lại GPU có sai khác tuyệt đối lớn nhất 0,000040, nằm trong dung sai 0,0001. Lượt đảo thứ tự thông điệp có sai khác lớn nhất 0,22 và 2,67% giá trị vượt dung sai.

`det-v2` có độ trễ trung bình **27,174 ms** nhưng **51/300 khung vượt 33,3 ms**, tương ứng tỷ lệ rớt khung **17,0%**. `det-v1` đạt 18,700 ms và 0% rớt khung trên log này. Ngưỡng R2 là 2,0% rớt khung. [CP1](../results/cp1_replay.json)

| Lát cắt | Recall v2 − v1 (điểm %) |
| --- | ---: |
| day_clear | −1,10 |
| day_occluded | −6,80 |
| night_clear | +8,80 |
| night_rain | +43,00 |

Mức tăng ở `night_rain` kéo điểm trung bình lên trong khi `day_occluded` giảm 6,80 điểm %, vượt mức suy giảm tối đa 2,00 điểm % của R3.

## 3. Vòng hở so với vòng kín (CP2 · Chặng 2)

| Planner | ADE vòng hở (m) | Hạng vòng hở | Điểm vòng kín TB | Hạng vòng kín | Va chạm vòng kín |
| --- | ---: | ---: | ---: | ---: | ---: |
| EgoMLP | 0,031114 | 1 | 0,011672 | 4 | 59/60 |
| ConstVel | 0,251931 | 2 | 0,000000 | 5 | 60/60 |
| SafeRule | 0,399485 | 3 | 0,879000 | 2 | 0/60 |
| PercMLP_plus | 0,638792 | 4 | 0,949000 | 1 | 0/60 |
| PercMLP | 0,900380 | 5 | 0,160000 | 3 | 48/60 |

`EgoMLP` dẫn đầu vòng hở, còn `PercMLP_plus` dẫn đầu vòng kín. Spearman giữa hai thứ hạng tốt là **−0,60**. Vận tốc gần đây dự báo tốt vị trí tương lai trong nhiều đoạn log. Khi hành động tự thay đổi quỹ đạo, lịch sử vận tốc riêng thiếu tín hiệu về người cắt ngang. `PercMLP` thấy vật cản nhưng có trần phanh 0,68 m/s² học từ log êm. Ca cắt ngang sát đẩy nó vào trạng thái cần giảm tốc mạnh hơn. [CP2](../results/cp2_open_vs_closed.json) · [Biểu đồ xếp hạng](../results/fig_cp2_open_vs_closed.png)

## 4. Kịch bản và tác nhân phản ứng (CP3 · Chặng 4–5)

Trên 60 kịch bản của `SafeRule`, replay có 60 vụ va chạm đuôi và reactive có 0. Chuyển sang reactive loại **60 vụ va chạm đuôi giả trong mô phỏng**. Phân vị 10 của TTC nhỏ nhất trong các lượt reactive là 0,743 s. Replay giữ xe bám đuôi chạy theo log dù robot phanh sớm. Reactive tái tính khoảng hở và giảm tốc theo chuyển động đã thay đổi.

90 đoạn log tự nhiên phủ **9/20 ô ODD (45,0%)**, còn 11 ô trống. Nhiều đoạn ở cùng khoảng hở và tốc độ chỉ lấp một ô, trong khi các tổ hợp hiếm vẫn chưa được quan sát.

Trên lưới reactive 30 ô với khoảng hở 1,4–3,4 m và trễ thêm 0–300 ms, `PercMLP` va chạm **30/30** và `PercMLP_plus` va chạm **0/30**. `PercMLP` chưa có đuôi lưới toàn an toàn ở mức trễ nào. `PercMLP_plus` đạt biên đã kiểm 1,4 m ở cả năm mức trễ. [CP3](../results/cp3_scenarios.json) · [Lưới cắt ngang](../results/fig_cp3_cutin_grid.png)

## 5. Wilson, Oracle Substitution và cổng phát hành (CP4–CP5 · Chặng 3, 6 và 7)

### Kết quả trên 60 kịch bản ghép cặp

| Cấu hình | Lượt thành công | Wilson 95% |
| --- | ---: | ---: |
| v1 | 51/60 | 73,89–91,90% |
| v2_monolith | 5/60 | 3,61–18,07% |
| v2_staged_patch | 59/60 | 91,14–99,71% |

Scene-Cluster Bootstrap 95% của `v2_staged_patch` là **95,00–100,00%**, với 400 mẫu lại theo cụm và seed 13. Lấy mẫu theo cụm giữ các lượt trong cùng cảnh đi cùng nhau và phản ánh giả định phụ thuộc khác với Wilson.

Ghép `v1` và `v2_staged_patch` cho 50 cặp cùng đạt, 1 cặp chỉ v1 đạt, 9 cặp chỉ v2 đạt và 0 cặp cùng trượt. **10 cặp bất đồng** là các ca cần mở log để truy nguyên hành vi thay đổi, nhất là cặp bị suy giảm. Mức tăng ròng là (9 − 1)/60 = **13,33 điểm %**. Với 0 va chạm trong 30 lượt độc lập, cận trên một phía 95% là `1 − 0,05^(1/30)` = **9,5034%**. [CP4](../results/cp4_diagnosis.json)

### Oracle Substitution và lá chắn

Bản nguyên khối đạt 5/60 lượt. Thay riêng planner bằng oracle của lab làm tỷ lệ thành công tăng **86,67 điểm %** lên 57/60. Planner là nút thắt số 1 trong gói này. Xóa riêng độ trễ nhận diện tăng 11,67 điểm % lên 12/60. Xóa riêng bỏ sót vẫn đạt 5/60 với planner và độ trễ cũ.

Tuning trên 24 kịch bản chọn `shield_ttc_s = 1,1 s` và `shield_brake = 1,6 m/s²`. Đo bổ sung `PercMLP` gốc bằng `sim.run_episode("PercMLP", scenario, follower_mode="reactive")` trên 36 kịch bản giữ lại cho 32/36 lượt va chạm, điểm TB 0,0889. Bản có lá chắn đạt **0/36 va chạm** và **0,9778 điểm TB**. Phép đối chiếu giữ lại thực hiện sau khi bộ tham số đã được chọn. [Kết quả lá chắn](../results/cp5_release_gate.json)

### Phiếu phát hành

| Ứng viên | Rớt khung | Delta Recall tệ nhất (điểm %) | Wilson thấp | Crash lưới reactive | Thành công thêm 200 ms | Quy tắc trượt | Quyết định |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| v2_monolith | 17,0% | −6,80 | 3,61% | 100% | 0% | R2, R3, R4, R5, R6 | ROLLBACK |
| v2_dagger_only | 17,0% | −6,80 | 86,30% | 0% | 95,0% | R2, R3 | HOLD |
| v2_staged_patch | 0,50% | −0,50 | 91,14% | 0% | 98,33% | — | PROMOTE |

R1 đạt ở cả ba ứng viên. `v2_monolith` vượt ngưỡng rollback 40% va chạm lưới. `v2_dagger_only` sửa planner, song vẫn rớt 17,0% khung và giảm Recall 6,80 điểm % ở lát cắt tệ nhất. Cổng của lab chọn **`v2_staged_patch`** với hành động **`PROMOTE`** vì qua 6/6 quy tắc. [Phiếu phát hành](../results/release_sheet.json) · [Ma trận cổng](../results/fig_cp5_release_gate.png)

| Cấu hình trong biểu đồ trễ | 0 ms | 100 ms | 200 ms |
| --- | ---: | ---: | ---: |
| v1 | 85,00% | 85,00% | 85,00% |
| PercMLP_plus với nhận thức v2 chưa vá | 95,00% | 95,00% | 95,00% |
| PercMLP_plus với nhận thức v2 đã vá | 98,33% | 98,33% | 98,33% |

Ba đường đều phẳng trong 0–200 ms. `v2_unpatched_drop_0_to_200ms` = 0,00 điểm %. Dòng chưa vá của biểu đồ dùng `PercMLP_plus`, còn `v2_monolith` trong bảng cổng dùng `PercMLP`, vì vậy hai số stress khác nhau. Khác biệt giữa hai dòng `PercMLP_plus` phản ánh thay đổi trễ nhận diện và bỏ sót của gói cấu hình. R6 là cổng dự phòng tại 200 ms. Khả năng chịu trễ cao hơn cần đo thêm khi khoảng hở nhỏ và tốc độ áp sát lớn. [Oracle và đường cong trễ](../results/fig_cp4_oracle_latency.png)

| Lỗi | Hàm sửa | Hậu quả nếu giữ lỗi |
| --- | --- | --- |
| B1 | `realtime_drop_rate` | So trung bình với ngân sách che 51 khung vượt 33,3 ms và làm R2 đánh giá sai. |
| B2 | `closed_loop_score` | Trừ điểm cố định vẫn cho điểm dương ở một số lượt va chạm, thổi phồng thứ hạng. |
| B3 | `rule_of_three_upper_bound` | Trả 0 cho 0/30 lượt làm mất cận trên 95%. |
| B4 | `stress_degradation_drop` | Đảo phép trừ làm số suy giảm mang dấu âm. Ví dụ 90% giảm còn 58% tương ứng mức giảm +32 điểm %. |

## 6. Đối chiếu dự đoán và lộ trình khắc phục

1. **Đúng.** Độ trễ trung bình 27,174 ms vẫn cho tỷ lệ rớt khung 17,0%.
2. **Đúng.** `EgoMLP` đứng hạng 1 theo ADE nhưng tụt xuống hạng 4 với 59/60 lượt va chạm ở vòng kín.
3. **Đúng.** Cùng `SafeRule`, reactive giảm số va chạm đuôi từ 60 xuống 0 trên 60 lượt.
4. **Đúng.** Cận trên 9,5034% từ 0/30 cao hơn 1%.
5. **Đúng về vòng kín, sai về ADE.** `PercMLP_plus` tăng điểm vòng kín từ 0,160 lên 0,949 và giảm va chạm từ 48/60 xuống 0/60. ADE cũng giảm từ 0,900380 xuống 0,638792 m. Điều chỉnh hành vi phanh cải thiện cả hai chỉ số trên bộ log này, dù `PercMLP_plus` chỉ đứng hạng 4 theo ADE.

Ưu tiên sửa planner ở ca cắt ngang sát, thêm nhãn cho `day_occluded` và tối ưu phần đuôi phân phối độ trễ. Dựng kịch bản cho 11 ô ODD chưa phủ. Ở chế độ bóng, bản hiện hành giữ quyền điều khiển và bản vá chạy song song trên cùng đầu vào đã ghi manifest. Đối chiếu lát cắt góc khuất, số khung vượt ngân sách và các cặp bất đồng trước lần đánh giá kế tiếp. Trễ truyền lệnh đáng kiểm tra sâu hơn khi quãng đường đi trong thời gian trễ chiếm phần lớn dự trữ phanh. Quét thêm trên 200 ms ở các ca khoảng hở sát và tách trễ nhận diện khỏi trễ truyền lệnh.

## 7. Tái lập và thử thách mở

Bộ điều khiển tham khảo `safe_policy_action` giới hạn tốc độ áp sát từ khoảng cách dừng dự kiến, tuổi quan sát và trễ lệnh. Trên preview P1 và P2, cả hai bộ có 0% va chạm, với điểm trung bình lần lượt 1,00 và 0,98 sau làm tròn. Thử thách mở đạt **14,94/15**. Tổng điểm máy chấm thử công khai **69,94/70**. Điểm chính thức của thử thách cần Release Pack E1–E5 do giảng viên phát.

Số liệu phiếu phát hành lấy từ gói mô phỏng MSHV `2A202603483` trên Python 3.12.16, NumPy 2.4.6. Từ gốc repo, chạy các lệnh dưới đây để tái lập.

```sh
make setup
.venv/bin/python run.py gen-data
.venv/bin/python run.py check CP0
.venv/bin/python run.py test
.venv/bin/python run.py all
.venv/bin/python evaluate.py
.venv/bin/python run.py submit-check
```

[Trạng thái runner](../results/run_status.json) · [Quy trình nộp bài](../SUBMISSION.md)
