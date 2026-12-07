# Lab 6 · Ghi kết quả · Nhóm ThreeThree

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất và kết luận sau khi chữa: Chưa có ghi nhận về tình huống tranh luận lâu nhất. H5 là tình huống cần thảo luận: kết luận KHONG, KHONG_CO đối với việc bán lịch sử chuyến còn nhận diện được cho bảo hiểm (Luật 91/2025, Điều 7 khoản 6).
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận: H1 được dùng vị trí đón/trả để ghép xe và tính cước theo thỏa thuận; H2 không được dùng lại lịch sử chuyến để gửi SMS tiếp thị khi chưa có đồng ý riêng.
- Màn hình đồng ý duy nhất hợp lệ: B. Màn hình C hỏng điều kiện tự nguyện vì từ chối quét mặt làm mất khả năng nhận chuyến.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12/2026 (30 ngày) | Phản hồi trễ 3 ngày | Đề xuất đồng ý; hoàn thành ngày 04/12 đúng hạn thực hiện nhưng phản hồi trễ |
| Y05 (phản đối dùng để huấn luyện) | 12/12/2026 (15 ngày) | Phản hồi trễ 1 ngày; CHƯA XONG, còn 4 ngày | Đề xuất đồng ý |
| Y06 (rút đồng ý tiếp thị) | 23/12/2026 (20 ngày) | CHƯA PHẢN HỒI, TRỄ; CHƯA XONG, còn 15 ngày | Đề xuất đồng ý |
| Y08 (xóa) | 30/12/2026 (30 ngày) | CHƯA XONG, còn 22 ngày | Đề xuất đồng ý |

- Máy xét trễ tại ngày mặc định 08/12/2026. Ý kiến đồng ý cần nhóm xác nhận.
- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: file_excel_doi_tac, tệp Excel xuất từ kho phân tích gửi đối tác bảo hiểm tháng 9/2026. Bản đồ hiện tại đã bổ sung.
- Khách Y02 đòi xóa: he_thong_ke_toan phải giữ chứng từ thuộc diện lưu theo luật, căn cứ Điều 41 khoản 5 Luật Kế toán 88/2015/QH13 và Điều 12–13 Nghị định 174/2016/NĐ-CP theo bản đồ của nhóm. Ngừng sử dụng cho mục đích khác. Chín hệ thống còn lại phải xử lý yêu cầu xóa.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng: gộp tuổi theo khoảng 10 năm, giữ nguyên quận và giới tính. Máy in k = 3, l = 1, gồm 4 nhóm, bỏ 0/12 dòng.
- Nhóm vẫn lộ dù đã 3-ẩn danh: nữ, 30–39 tuổi, Quận 3. Cả ba dòng đều có điểm đến Bệnh viện Ung bướu, nên biết nhóm là suy ra điểm đến.
- (Mở rộng, 300 chuyến) Quy tắc: tuổi theo khoảng 15 năm (`{"khoang": 15}`), quận gộp theo vùng (`{"vung": true}`), bỏ giới tính (`"bo"`), bật `bo_nhom_nho: true`. Máy in 12 nhóm, k = 6, l = 3, bỏ 8/300 dòng (2,7% ≤ 5%), đạt mục tiêu k ≥ 5 và l ≥ 2.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3, gồm FaceCheck Singapore, sao lưu Singapore và SDK phân tích chưa rõ vị trí máy chủ, tạm coi là nước ngoài.
- Số trường thu thừa: 2, gồm danh_ba_dien_thoai và danh_sach_ung_dung.
- Rủi ro còn lại cao nhất sau biện pháp dự kiến: 4/9, gồm R2 và R4.
- Kết luận trong dpia.md: CHAP_NHAN_CO_DIEU_KIEN. Phải dừng toàn bộ P3 và P4 do không có cơ sở pháp lý. Chỉ triển khai P1, P2 và P5 khi đáp ứng đầy đủ điều kiện.
- Câu hỏi gửi Pháp chế theo dpia.md: FaceCheck và SafeScore có đáp ứng Điều 19 khoản 1 điểm d Luật 91/2025 khi đưa vào thỏa thuận tài xế không? Có nghĩa vụ bổ sung nào theo Luật 134/2025/QH15 không?

**Kết luận:** Xử lý dữ liệu theo đúng mục đích và căn cứ pháp lý, bảo đảm quyền chủ thể. Bảng 12 dòng đạt k = 3 nhưng l = 1 nên chưa an toàn để công bố nguyên trạng. DPIA chỉ chấp nhận có điều kiện, không triển khai P3 và P4 khi thiếu căn cứ; kiểm chứng các biện pháp trước khi triển khai.
