# Capstone · Bản nháp DPIA · Nhóm ThreeThree

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

### Tính năng

Quản lý dữ liệu chuyến đi từ ứng dụng đặt xe (`chuyen_di`), bao gồm ghi nhận chuyến, trạng thái, cước và các luồng xử lý tiếp theo có liên quan.

Không đánh giá FaceCheck hoặc SafeScore trong hồ sơ này.

### Chủ thể dữ liệu

- Hành khách sử dụng dịch vụ CaseCo.
- Tài xế cung cấp dịch vụ vận chuyển.

Hai nhóm chủ thể được thể hiện qua `hanh_khach_id` và `tai_xe_id` trong schema Ngày 3.

### Các bên liên quan

- Bên kiểm soát dữ liệu: CaseCo, chịu trách nhiệm xác định mục đích và phương thức xử lý dữ liệu chuyến đi theo phạm vi nghiệp vụ của bài tập.
- Bên xử lý dữ liệu: Nhà cung cấp dịch vụ sao lưu tại Singapore (`BEN_XU_LY`).
- Bên thứ ba: Nền tảng quảng cáo nước ngoài (`BEN_THU_BA`).
- Đối tác bảo hiểm: Có nhận tệp Excel từ kho phân tích. Chưa xác minh đầy đủ trường dữ liệu, nơi lưu trữ và vai trò pháp lý của đối tác.

Phạm vi đánh giá bao gồm xử lý dữ liệu chuyến đi và các hoạt động tiếp theo có liên quan.

Vai trò pháp lý của đối tác bảo hiểm, hợp đồng với bên xử lý và phạm vi dữ liệu được tiếp nhận cần được Pháp chế kiểm chứng.

### Trách nhiệm quản trị dữ liệu

| Vai trò | Chức danh |
|---|---|
| Data Owner | Giám đốc Vận hành |
| Data Steward | Chuyên viên Quản trị dữ liệu Vận hành |
| Data Custodian của chuyen_di | Đội Kỹ thuật Ứng dụng (IT) |
| Data Custodian của stg_chuyen_di | Data Engineering |

Nguồn: Data Catalog Ngày 3 và tài liệu quản trị Ngày 5.

## 2 · Luồng dữ liệu

### 2.1. Luồng dữ liệu nghiệp vụ

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | kho_phan_tich | khach_id, lich_su_chuyen, vi_tri, phan_khuc | VN | CASECO |
| app_dat_xe | he_thong_ke_toan | ho_ten, so_dien_thoai, hoa_don | VN | CASECO |
| app_dat_xe | sao_luu | ho_ten, so_dien_thoai, email, lich_su_chuyen, vi_tri | Singapore | BEN_XU_LY |
| kho_phan_tich | tap_huan_luyen_goi_y | khach_id, lich_su_chuyen, vi_tri | VN | CASECO |
| kho_phan_tich | danh_sach_quang_cao | email_bam, phan_khuc | Nước ngoài | BEN_THU_BA |
| kho_phan_tich | file_excel_doi_tac | Chưa xác minh trường cụ thể | Chưa xác minh | Đối tác bảo hiểm |
| app_dat_xe | crm_cskh | ho_ten, so_dien_thoai, email, khieu_nai | VN | CASECO |

Danh sách trường được tổng hợp từ mô tả các hệ thống đích trong Ngày 6. Mapping trường trên từng chặng chưa được xác minh đầy đủ.

Không mặc định mọi trường tại hệ thống đích đều bắt nguồn từ bảng chuyen_di.

### 2.2. Tần suất xử lý

| Luồng | Tần suất |
|---|---|
| Ứng dụng → Kho phân tích | ETL mỗi đêm |
| Ứng dụng → Kế toán | Sau mỗi chuyến |
| Ứng dụng → Sao lưu | Hằng tuần |
| Kho phân tích → Tập huấn luyện AI | Mỗi quý |
| Kho phân tích → Quảng cáo | Hằng tháng |
| Kho phân tích → Đối tác bảo hiểm | Có bản xuất tháng 9/2026 |
| Ứng dụng → CRM | Mỗi giờ |

### 2.3. Sơ đồ luồng dữ liệu nghiệp vụ

```mermaid
flowchart TD
    A[Ứng dụng đặt xe] --> B[Kho phân tích]
    A --> C[Hệ thống kế toán]
    A --> D[Sao lưu Singapore]
    A --> E[CRM chăm sóc khách hàng]

    B --> F[Tập huấn luyện gợi ý điểm đến]
    B --> G[Nền tảng quảng cáo nước ngoài]
    B --> H[File Excel đối tác bảo hiểm]

    style D fill:#f9d5a7,color:#333
    style G fill:#f9d5a7,color:#333
    style H fill:#f9d5a7,color:#333
```

Các chặng màu cam cần được rà soát về chuyển dữ liệu ra nước ngoài hoặc chia sẻ dữ liệu với bên ngoài.

### 2.4. Luồng dữ liệu kỹ thuật kế thừa từ Ngày 3

```mermaid
flowchart TD
    A[chuyen_di] -->|Lọc chuyến hoàn thành| B[stg_chuyen_di]
    T[stg_thanh_toan] -->|JOIN chuyen_id| C[doanh_thu_theo_kenh]
    B --> C
    C --> D[dashboard_doanh_thu]
    D --> E[phan_bo_ngan_sach]
```

Bảng chuyen_di gồm các trường:

- chuyen_id
- hanh_khach_id
- tai_xe_id
- kenh
- doi_tac_id
- trang_thai
- dat_luc
- ket_thuc_luc
- gia_cuoc_vnd

Theo SQL Ngày 3:

- stg_chuyen_di chỉ lấy các chuyến đã hoàn thành.
- stg_chuyen_di loại bỏ hanh_khach_id nhưng vẫn giữ tai_xe_id.
- doanh_thu_theo_kenh tổng hợp doanh thu theo ngày và kênh, kết hợp dữ liệu thanh toán thông qua chuyen_id.
- dashboard_doanh_thu tổng hợp dữ liệu theo tuần.
- phan_bo_ngan_sach sử dụng kết quả doanh thu tuần gần nhất để hỗ trợ quyết định phân bổ ngân sách Marketing.

Việc loại bỏ mã hành khách không đủ để khẳng định stg_chuyen_di đã được ẩn danh hoàn toàn.

Vị trí lưu các bảng SQL và mapping với kho phân tích Ngày 6 chưa được xác nhận riêng. Không coi hai sơ đồ là một luồng kỹ thuật duy nhất khi chưa có bằng chứng.

### 2.5. Chuyển dữ liệu xuyên biên giới

Hai chặng chuyển dữ liệu ra nước ngoài đã có bằng chứng:

1. app_dat_xe → sao_luu tại Singapore.
2. kho_phan_tich → danh_sach_quang_cao tại nước ngoài.

Chặng kho_phan_tich → file_excel_doi_tac cần được điều tra bổ sung do chưa xác định được vị trí lưu trữ và phạm vi dữ liệu.

Chưa có bằng chứng xác nhận các hồ sơ đánh giá tác động chuyển dữ liệu xuyên biên giới đã được lập và nộp theo quy định.

Cần đối chiếu mapping trường trên từng chặng và tình trạng hồ sơ chuyển dữ liệu trước khi quyết định triển khai.

## 3 · Mục đích và cơ sở pháp lý

Mỗi mục đích xử lý phải được đánh giá độc lập. Không sử dụng một cơ sở pháp lý chung cho toàn bộ các hoạt động liên quan đến dữ liệu chuyến đi.

Các căn cứ tham khảo gồm Điều 3, Điều 9 và Điều 19 của Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15.

| Mục đích | Cơ sở pháp lý đề xuất (Điều 9 hoặc Điều 19) | Trường cần thiết |
|---|---|---|
| Cung cấp dịch vụ đặt xe, ghi nhận chuyến và tính cước | Điều 19 khoản 1 điểm d – THOA_THUAN, nếu thực sự cần thiết để thực hiện thỏa thuận với chủ thể dữ liệu | Mã chuyến, mã hành khách, mã tài xế, điểm đón, điểm trả, thời gian, trạng thái, giá cước |
| Xuất hóa đơn và lưu chứng từ thanh toán | Điều 19 khoản 1 điểm đ – LUAT_KHAC, nếu thuộc nghĩa vụ pháp lý về hóa đơn và kế toán | Mã giao dịch, số tiền, thời điểm, thông tin hóa đơn bắt buộc |
| Phân tích chuyến đi và doanh thu theo kênh | Ưu tiên dữ liệu đã khử nhận dạng thực sự. Khâu tạo số liệu từ dữ liệu cá nhân vẫn phải có căn cứ phù hợp theo Điều 9 hoặc Điều 19 | Kênh, thời gian, doanh thu, số chuyến; mã chuyến ở bước nối bảng nếu cần |
| Sao lưu phục vụ vận hành | Rà soát cơ sở pháp lý của từng mục đích dữ liệu gốc và tính cần thiết của việc sao lưu. Đánh giá riêng nghĩa vụ chuyển dữ liệu xuyên biên giới theo Điều 20 | Dữ liệu thực sự cần thiết để phục hồi hệ thống |
| Huấn luyện mô hình gợi ý điểm đến | Điều 9 – DONG_Y nếu sử dụng cơ sở đồng ý. Chưa có bằng chứng đồng ý hợp lệ cho mục đích này | Lịch sử chuyến, vùng điểm đến, khung giờ, mã giả danh nếu cần |
| Tạo tệp đối tượng quảng cáo | Điều 9 – DONG_Y cho mục đích tiếp thị. Chưa có bằng chứng đồng ý riêng | Email băm, phân khúc khách hàng nếu thực sự cần thiết |
| Chia sẻ dữ liệu với đối tác bảo hiểm | Chưa xác minh được căn cứ phù hợp theo Điều 9 hoặc Điều 19, mục đích cụ thể và phạm vi chuyển giao | Chưa xác định được trường tối thiểu do mục đích chưa rõ |

### 3.1. Đánh giá cơ sở pháp lý

Hoạt động đặt xe và tính cước có thể sử dụng cơ sở thực hiện thỏa thuận nếu việc xử lý dữ liệu thực sự cần thiết để cung cấp dịch vụ.

Hoạt động xuất hóa đơn và lưu chứng từ có thể sử dụng cơ sở nghĩa vụ pháp luật nếu đáp ứng các quy định chuyên ngành.

Đối với chứng từ kế toán, tài liệu Ngày 5 viện dẫn Điều 13 Nghị định 174/2016/NĐ-CP. Phạm vi áp dụng cụ thể cần được Pháp chế xác nhận.

Hoạt động phân tích doanh thu nên ưu tiên sử dụng dữ liệu đã tổng hợp và khử nhận dạng thực sự.

Huấn luyện AI, quảng cáo và chia sẻ dữ liệu với đối tác bảo hiểm là các mục đích cần được đánh giá riêng, không mặc nhiên được phép chỉ vì dữ liệu đã được thu thập hợp pháp để cung cấp dịch vụ đặt xe.

Email băm không mặc nhiên là dữ liệu đã ẩn danh.

### 3.2. Kết quả đánh giá đề xuất

- Phân biệt hoạt động phục vụ dịch vụ chính với các hoạt động xử lý thứ cấp.
- Không mở rộng hoặc tiếp tục những mục đích chưa xác minh được căn cứ pháp lý.
- Kiểm tra bằng chứng đồng ý đối với hoạt động sử dụng cơ sở đồng ý.
- Xác minh phạm vi và mục đích chia sẻ với đối tác bảo hiểm.
- Rà soát Điều 7 về các hành vi bị nghiêm cấm, bao gồm vấn đề mua bán dữ liệu cá nhân.
- Rà soát nghĩa vụ chuyển dữ liệu xuyên biên giới.

### 3.3. Câu hỏi gửi Pháp chế

- Cơ sở pháp lý cụ thể của hoạt động phân tích dữ liệu cá nhân là gì?
- Có bằng chứng đồng ý hợp lệ cho huấn luyện AI và quảng cáo hay chưa?
- Hồ sơ đánh giá tác động chuyển dữ liệu xuyên biên giới đã được lập chưa?
- Tệp Excel gửi đối tác bảo hiểm được chia sẻ theo thỏa thuận nào?
- Phạm vi chứng từ và thời hạn lưu giữ bắt buộc theo pháp luật là gì?
- Cơ sở của thời hạn lưu GPS thô 6 tháng là gì?

## 4 · Cần thiết

### 4.1. Phân loại dữ liệu

Kế thừa từ phan-loai-truong.csv Ngày 5.

| Trường dữ liệu | Lớp bảo mật | Loại dữ liệu cá nhân | Owner |
|---|---|---|---|
| diem_don_vi_do_kinh_do | HAN_CHE | Nhạy cảm | Giám đốc Vận hành |
| lich_su_chuyen | HAN_CHE | Nhạy cảm | Giám đốc Vận hành |
| gia_cuoc_vnd | MAT | Cơ bản | Trưởng khối Tài chính |

### 4.2. Thời hạn lưu giữ

Kế thừa từ lich-luu-giu.csv Ngày 5.

| Tập dữ liệu | Thời hạn | Mốc tính | Khi hết hạn | Owner |
|---|---|---|---|---|
| chuyen_di | 36 tháng | cuoi_nam_tao | AN_DANH | Giám đốc Vận hành |
| diem_gps_tho | 6 tháng | cuoi_nam_tao | XOA | Giám đốc Vận hành |
| chung_tu_thanh_toan | 120 tháng | cuoi_nam_tao | XOA | Trưởng khối Tài chính |

Không áp dụng chung một thời hạn lưu giữ cho toàn bộ dữ liệu liên quan đến chuyến đi.

Căn cứ lưu giữ GPS thô trong 6 tháng vẫn cần được Pháp chế xác nhận theo ghi chú Ngày 5.

Các mốc trên là lịch lưu giữ của nhóm, chưa phải kết quả xác minh độc lập nghĩa vụ pháp luật.

Không mặc nhiên suy ra việc bỏ định danh hành khách đã làm cho dữ liệu staging hoặc dữ liệu sau hết hạn trở thành dữ liệu ẩn danh hoàn toàn.

### 4.3. Trường dữ liệu có khả năng thu thừa

Chưa có đủ mapping và thông tin mục đích để kết luận trường nào không cần cho bất kỳ mục đích nào trong toàn bộ hệ thống.

Các trường sau cần được đánh giá theo từng mục đích cụ thể:

| Trường dữ liệu | Mục đích cần rà soát | Lý do |
|---|---|---|
| hanh_khach_id | Báo cáo doanh thu tổng hợp | Không cần nhận diện từng hành khách |
| tai_xe_id | Báo cáo doanh thu theo kênh | Không cần nhận diện từng tài xế nếu không phân tích hiệu suất cá nhân |
| Họ tên | Báo cáo thống kê | Không cần xác định danh tính cá nhân |
| Số điện thoại | Huấn luyện AI gợi ý điểm đến | Chưa thấy nhu cầu sử dụng thông tin liên hệ để dự đoán điểm đến |
| Email | Huấn luyện AI gợi ý điểm đến | Không trực tiếp phục vụ việc dự đoán điểm đến |
| GPS chính xác | Báo cáo doanh thu theo kênh | Chỉ cần thông tin tổng hợp theo thời gian và kênh |
| Lịch sử chuyến chi tiết | Tệp đối tượng quảng cáo | Có thể không cần toàn bộ hành trình nếu mục đích chỉ yêu cầu phân khúc khách hàng |

Không khẳng định các trường trên đang tồn tại trong mọi tập dữ liệu đích khi chưa có bằng chứng mapping.

Một trường có thể cần thiết trong hệ thống đặt xe nhưng lại dư thừa trong hệ thống báo cáo hoặc phân tích.

### 4.4. Phương án ít xâm phạm quyền riêng tư hơn

| Hoạt động | Phương án đề xuất |
|---|---|
| Báo cáo doanh thu | Tổng hợp dữ liệu theo ngày, tuần và kênh |
| Nối dữ liệu giữa các bảng | Chỉ giữ mã chuyến trong bước nối bảng cần thiết |
| Huấn luyện AI | Giả danh mã khách hàng, loại bỏ thông tin liên hệ nếu không cần |
| Phân tích vị trí | Khái quát tọa độ thành khu vực |
| Công bố thống kê | Áp dụng k-Anonymity và l-Diversity, kiểm tra khả năng nhận diện lại |
| Kiểm thử phần mềm | Ưu tiên Synthetic Data đã kiểm tra nguy cơ tái tạo dữ liệu thật |
| Sao lưu | Mã hóa, phân quyền, giới hạn phạm vi và áp dụng lịch lưu giữ |
| Chia sẻ bên ngoài | Chỉ cung cấp trường tối thiểu sau khi xác minh mục đích và cơ sở pháp lý |

### 4.5. Lý do lựa chọn

Các phương án trên nhằm giảm lượng dữ liệu cá nhân được xử lý mà vẫn duy trì khả năng thực hiện mục đích nghiệp vụ.

Cần kiểm tra truy vấn SQL, nhu cầu nghiệp vụ, cấu hình hệ thống và kết quả thử nghiệm trước khi loại bỏ trường hoặc kết luận dữ liệu đã được khử nhận dạng.

Các bản sao lưu cần có quy trình phục hồi không làm sống lại dữ liệu đã có yêu cầu xóa hợp lệ.

## 5 · Rủi ro cho người có dữ liệu

### 5.1. Phương pháp đánh giá

Điểm rủi ro được tính theo công thức:

Rủi ro = Khả năng xảy ra × Mức độ gây hại.

Thang điểm khả năng xảy ra:

- 1: Thấp.
- 2: Trung bình.
- 3: Cao.

Thang điểm mức độ gây hại:

- 1: Thấp.
- 2: Trung bình.
- 3: Cao.

Các rủi ro từ 4 điểm trở lên cần có biện pháp giảm thiểu và chức danh chịu trách nhiệm.

Điểm số dưới đây là đánh giá đề xuất để nhóm thẩm định, không phải số liệu đo được từ hệ thống thực tế.

### 5.2. Bảng đánh giá rủi ro

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp đề xuất | Owner đề xuất | Điểm sau |
|---|---:|---:|---|---|---|
| R1 – Lộ GPS và lịch sử chuyến, làm lộ nơi ở, lịch trình và thói quen sinh hoạt của cá nhân | 2 | 3 | Mã hóa, phân quyền tối thiểu, ghi nhật ký truy cập, giới hạn độ chi tiết vị trí | Giám đốc Vận hành | 6 hiện tại; mục tiêu 3 sau kiểm chứng |
| R2 – Mất khả năng kiểm soát bản sao dữ liệu tại nước ngoài, gây nguy cơ lộ lọt hoặc không thực hiện được quyền xóa | 2 | 3 | Rà soát hợp đồng nhà cung cấp, hồ sơ chuyển dữ liệu, quyền truy cập, lịch lưu và bằng chứng xóa | Giám đốc Vận hành; DPO và Pháp chế tham vấn | 6 hiện tại; mục tiêu 3 sau kiểm chứng |
| R3 – Sử dụng dữ liệu để huấn luyện AI ngoài mục đích được phép, khiến cá nhân mất quyền kiểm soát dữ liệu hành trình | 2 | 3 | Kiểm tra căn cứ pháp lý, lọc dữ liệu đủ điều kiện, kiểm tra việc rút lại đồng ý trước khi tạo tập huấn luyện | Giám đốc Vận hành; cần xác nhận Owner nghiệp vụ AI | 6 hiện tại; mục tiêu 3 sau kiểm chứng |
| R4 – Đối tác bảo hiểm sử dụng dữ liệu ngoài phạm vi cho phép, có thể gây bất lợi cho chủ thể | 2 | 3 | Tạm dừng chia sẻ mới chưa đủ căn cứ, truy vết tệp Excel, xác minh hợp đồng, mục đích và xử lý bản sao | Giám đốc Vận hành; Chủ tịch Hội đồng dữ liệu phê duyệt chia sẻ | 6 hiện tại; mục tiêu 3 sau kiểm chứng |
| R5 – Nhận diện lại tài xế thông qua tai_xe_id và dữ liệu liên kết trong bảng staging | 2 | 2 | Loại bỏ mã tài xế khỏi tập thống kê nếu không cần thiết, kiểm thử tái định danh, phân quyền staging | Giám đốc Vận hành | 4 hiện tại; mục tiêu 2 sau kiểm chứng |
| R6 – Bỏ sót bản sao khi xử lý yêu cầu xóa hoặc rút lại đồng ý, dẫn đến tiếp tục xử lý dữ liệu trái với quyền của cá nhân | 2 | 3 | Cập nhật Catalog và Lineage, theo dõi yêu cầu tới từng hệ thống và bên nhận, lưu bằng chứng thực hiện | Giám đốc Vận hành; cần xác nhận Owner quy trình yêu cầu chủ thể | 6 hiện tại; mục tiêu 3 sau kiểm chứng |

### 5.3. Tổng hợp điểm rủi ro

| Mã | Điểm ban đầu | Điểm hiện tại | Điểm mục tiêu sau kiểm soát |
|---|---:|---:|---:|
| R1 | 6 | 6 | 3 |
| R2 | 6 | 6 | 3 |
| R3 | 6 | 6 | 3 |
| R4 | 6 | 6 | 3 |
| R5 | 4 | 4 | 2 |
| R6 | 6 | 6 | 3 |

Điểm mục tiêu được tính với giả định các biện pháp kiểm soát làm giảm khả năng xảy ra xuống mức 1, trong khi mức độ gây hại không thay đổi.

Chưa có bằng chứng triển khai và kiểm chứng hiệu quả của các biện pháp mới. Vì vậy, chưa ghi nhận giảm điểm rủi ro hiện tại.

### 5.4. Rủi ro còn lại

Rủi ro còn lại cao nhất theo đánh giá thận trọng của bản nháp: 6/9.

Điểm mục tiêu cao nhất sau khi thực hiện và kiểm chứng các biện pháp: 3/9.

Các rủi ro cần ưu tiên xử lý:

- Lộ lịch sử chuyến và dữ liệu vị trí.
- Mất khả năng kiểm soát bản sao tại nước ngoài.
- Huấn luyện AI ngoài mục đích được phép.
- Chia sẻ dữ liệu với đối tác bảo hiểm khi chưa xác minh đầy đủ.
- Bỏ sót bản sao khi thực hiện quyền của chủ thể dữ liệu.

### 5.5. Bằng chứng kiểm chứng hiệu quả biện pháp

| Biện pháp | Bằng chứng cần kiểm tra |
|---|---|
| Phân quyền truy cập | Kết quả rà soát quyền và nhật ký truy cập |
| Mã hóa và giới hạn dữ liệu | Cấu hình kỹ thuật và kết quả kiểm thử |
| Kiểm soát chuyển dữ liệu | Hợp đồng, hồ sơ đánh giá tác động và danh sách bên nhận |
| Quản lý sự đồng ý | Bản ghi đồng ý, mục đích, thời điểm và trạng thái rút đồng ý |
| Kiểm soát tập huấn luyện | Kết quả lọc dữ liệu theo mục đích và điều kiện xử lý |
| Hạn chế tái định danh | Kết quả kiểm thử khả năng nhận diện lại |
| Kiểm soát tệp Excel | Biên bản truy vết, xác minh phạm vi chia sẻ và xử lý bản sao |
| Thực hiện quyền xóa | Kết quả kiểm thử yêu cầu xóa qua các hệ thống liên quan |

Giám đốc Vận hành và nhân sự phụ trách bảo vệ dữ liệu cá nhân cần đánh giá lại rủi ro sau khi có bằng chứng thực hiện.

## 6 · Kết luận

### 6.1. Kết quả đánh giá

Kết luận đề xuất: **CHAP_NHAN_CO_DIEU_KIEN**.

Chấp nhận có điều kiện đối với phạm vi xử lý dữ liệu có căn cứ pháp lý hợp lệ và đáp ứng các biện pháp kiểm soát cần thiết.

Không tiếp tục các mục đích xử lý thứ cấp chưa xác minh được cơ sở pháp lý hoặc chưa kiểm soát được rủi ro ở mức chấp nhận được.

Không coi bản nháp DPIA này là quyết định cho phép triển khai hoặc bằng chứng đã tuân thủ pháp luật.

### 6.2. Điều kiện triển khai

1. Xác minh cơ sở pháp lý cho từng mục đích xử lý dữ liệu.
2. Rà soát và hoàn thiện hồ sơ đánh giá tác động chuyển dữ liệu xuyên biên giới thuộc diện bắt buộc.
3. Kiểm tra bằng chứng đồng ý đối với quảng cáo và huấn luyện AI nếu sử dụng cơ sở đồng ý.
4. Truy vết tệp Excel đã gửi cho đối tác bảo hiểm.
5. Loại bỏ dữ liệu không cần thiết trong các tập phân tích và xử lý thứ cấp.
6. Thực hiện lịch lưu giữ và xử lý dữ liệu khi hết hạn.
7. Kiểm chứng hiệu quả của các biện pháp kiểm soát.
8. Đánh giá lại rủi ro sau khi có bằng chứng kiểm chứng.
9. Bảo đảm quyền xem, sửa, xóa và rút lại đồng ý của chủ thể dữ liệu theo điều kiện áp dụng.
10. Xác nhận trách nhiệm của Owner, Custodian và bên nhận dữ liệu.

Hoạt động không có căn cứ pháp lý phù hợp hoặc có rủi ro không thể chấp nhận được phải dừng.

### 6.3. Soát chéo Owner

| Tài liệu | Owner |
|---|---|
| Data Catalog Ngày 3 – chuyen_di | Giám đốc Vận hành |
| Data Catalog Ngày 3 – stg_chuyen_di | Giám đốc Vận hành |
| Phân loại dữ liệu Ngày 5 – vị trí | Giám đốc Vận hành |
| Phân loại dữ liệu Ngày 5 – lịch sử chuyến | Giám đốc Vận hành |
| Lịch lưu giữ Ngày 5 – chuyen_di | Giám đốc Vận hành |
| Phân loại dữ liệu Ngày 5 – gia_cuoc_vnd | Trưởng khối Tài chính |

Owner của tập dữ liệu chuyến đi được xác định nhất quán là Giám đốc Vận hành.

Charter Ngày 5 xác định Trưởng khối Vận hành và Giám đốc Vận hành là cùng chức danh.

Tuy nhiên, trường gia_cuoc_vnd có sự khác biệt về trách nhiệm quản trị giữa Catalog cấp bảng Ngày 3 và phân loại cấp trường Ngày 5.

Vấn đề này đã được ghi nhận trong capstone/checkpoint-1.md Ngày 5.

Phương án đề xuất:

- Giữ Giám đốc Vận hành là Owner cấp bảng chuyen_di.
- Giữ Trưởng khối Tài chính là Owner của trường dữ liệu tài chính gia_cuoc_vnd theo phân loại Ngày 5.
- Trình Hội đồng dữ liệu xác nhận cách phân chia trách nhiệm.
- Cập nhật Catalog sau khi phương án được phê duyệt.
- Không tự thay đổi các tài liệu kế thừa khi chưa có quyết định.

Theo RACI kế thừa trong Charter Ngày 5, Chủ tịch Hội đồng dữ liệu giữ vai trò A (Accountable) đối với quyết định chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài.

Data Engineering và IT là Custodian, chịu trách nhiệm triển khai các biện pháp kỹ thuật, không phải Owner nghiệp vụ.

### 6.4. Người ký dự kiến

| Chức danh | Trách nhiệm |
|---|---|
| Giám đốc Vận hành | Owner nghiệp vụ của dữ liệu chuyến đi |
| Trưởng khối Tài chính | Tham vấn và thẩm định dữ liệu tài chính |
| DPO hoặc nhân sự phụ trách bảo vệ dữ liệu cá nhân | Thẩm định tác động bảo vệ dữ liệu cá nhân |
| Pháp chế | Thẩm định căn cứ pháp lý |
| Chủ tịch Hội đồng dữ liệu | Phê duyệt quyết định chia sẻ dữ liệu bên ngoài theo RACI |

Trạng thái ký: Chưa phê duyệt, đang trong giai đoạn đánh giá.

Ngày lập bản đánh giá đề xuất: 07/12/2026.

---

## 7 · Nguồn bằng chứng

### Ngày 3 – Metadata và Catalog

- capstone/catalog/README.md
- capstone/catalog/lineage-doanh-thu-theo-kenh.md
- du-lieu/raw/chuyen_di.csv
- du-lieu/sql/01_stg_chuyen_di.sql
- du-lieu/sql/03_doanh_thu_theo_kenh.sql
- du-lieu/sql/04_dashboard_doanh_thu.sql
- du-lieu/sql/05_phan_bo_ngan_sach.sql

### Ngày 5 – Security và Lifecycle

- ngay-05/phan-loai-truong.csv
- ngay-05/lich-luu-giu.csv
- capstone/checkpoint-1.md
- capstone/van-hanh/charter-v0.md

### Ngày 6 – Privacy Law

- du-lieu/he-thong.csv
- du-lieu/lineage.csv
- docs/handouts/16-huong-dan-lab-6.md
- RULES.md
- Tài liệu hướng dẫn học viên Ngày 6, trang 5.

### Văn bản pháp luật tham khảo

- Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15.
- Điều 3: Nguyên tắc bảo vệ dữ liệu cá nhân.
- Điều 7: Các hành vi bị nghiêm cấm.
- Điều 9: Sự đồng ý của chủ thể dữ liệu cá nhân.
- Điều 19: Xử lý dữ liệu cá nhân trong trường hợp không cần sự đồng ý.
- Điều 20: Chuyển dữ liệu cá nhân xuyên biên giới.
- Nghị định 174/2016/NĐ-CP, Điều 13, liên quan đến thời hạn lưu trữ tài liệu kế toán.

Nguồn:

https://chinhphu.vn/?classid=1&docid=214590&pageid=27160

Các căn cứ pháp luật chuyên ngành và hồ sơ thực tế cần được Pháp chế xác minh đầy đủ trước khi áp dụng.

## 8 · Ghi nhận sử dụng AI

Công cụ sử dụng: ChatGPT.

Ngày sử dụng: 07/12/2026.

Phạm vi hỗ trợ:

- Tổng hợp bằng chứng từ các repository Ngày 3, Ngày 5 và Ngày 6.
- Tổ chức nội dung theo cấu trúc DPIA.
- Nhận diện các rủi ro đối với chủ thể dữ liệu.

Các điểm rủi ro, biện pháp và kết luận là đề xuất đánh giá, không phải kết quả kiểm chứng thực tế hoặc quyết định đã được phê duyệt.

Nhóm chịu trách nhiệm rà soát, đối chiếu văn bản gốc, kiểm chứng bằng chứng và xác nhận nội dung chuyên môn cuối cùng trước khi nộp.

Nội dung hỗ trợ AI cần được ghi nhận tương ứng trong ngay-06/lab-6.md theo RULES.md và tài liệu hướng dẫn học viên.