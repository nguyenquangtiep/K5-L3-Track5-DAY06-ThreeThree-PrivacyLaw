# DPIA · FaceCheck và SafeScore · Nhóm ThreeThree

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào:
  - **FaceCheck:** Xác thực khuôn mặt tài xế đầu mỗi ca làm việc bằng cách đối chiếu ảnh chụp trực tiếp với ảnh CCCD để ngăn tình trạng cho mượn tài khoản tài xế (41 vụ phát hiện trong Quý 3/2026); không khớp 2 lần liên tiếp sẽ tạm khóa tài khoản tự động.
  - **SafeScore:** Thu thập tọa độ GPS, tốc độ (mỗi 1 giây) và gia tốc (50 lần/giây) khi app tài xế mở để tính `diem_an_toan` hằng tuần, từ đó tự động xác định `muc_uu_tien` xếp chuyến (ảnh hưởng thu nhập) và chuyển bộ phận Thưởng và kỷ luật xem xét.
  - **Đối tượng và thời điểm:** Áp dụng cho toàn bộ tài xế đối tác trên ứng dụng tài xế CaseCo; hiện đang ở giai đoạn đánh giá tác động trước khi triển khai chính thức (dự kiến sau Quý 3/2026).
- Bên kiểm soát dữ liệu: **Công ty vận hành app đặt xe CaseCo** · Bên xử lý (nhà cung cấp): **FaceCheck Pte. Ltd.** (API nhận diện khuôn mặt đặt tại Singapore) và **nhà cung cấp dịch vụ sao lưu đám mây vùng Singapore** (sao lưu kho tài xế hằng đêm); ngoài ra có **nhà cung cấp SDK phân tích bên thứ ba** (đang bật mặc định, yêu cầu tắt/gỡ trước khi vận hành).
- Số tài xế bị ảnh hưởng (ước lượng): **Toàn bộ đội ngũ tài xế đang hoạt động trên nền tảng CaseCo** (ước tính quy mô nhiều nghìn tài xế trên hệ thống vận hành, thuộc nhóm xử lý dữ liệu sinh trắc học và vị trí thường xuyên, liên tục).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm:
  - Dữ liệu nhạy cảm trong luồng: `anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat`.
  - `anh_khuon_mat` và `vector_khuon_mat`: Dữ liệu sinh trắc học (đặc điểm nhận dạng vật lý riêng biệt, không thể thay đổi của cá nhân; vector đặc trưng vẫn dùng để nhận diện duy nhất một người nên vẫn là sinh trắc học).
  - `anh_cccd`: Ảnh giấy tờ tùy thân chứa ảnh chân dung, số định danh cá nhân và thông tin nhân thân nhạy cảm, rủi ro giả mạo danh tính rất cao nếu lộ lọt.
  - `toa_do_gps`: Thông tin vị trí chính xác của cá nhân qua dịch vụ định vị theo thời gian thực, cho phép suy ra lộ trình di chuyển, nơi ở và thói quen sinh hoạt.
  - `danh_sach_ung_dung`: Dữ liệu theo dõi hành vi trên không gian mạng/thiết bị cá nhân do SDK bên thứ ba thu thập mặc định, phản ánh ứng dụng tài chính, sức khỏe, liên lạc hoặc thói quen riêng tư của tài xế.
  - Lưu ý thêm: `danh_ba_dien_thoai` tuy được phân loại cơ bản trong danh mục nhưng chứa thông tin liên hệ của **người thứ ba** không liên quan đến thỏa thuận của CaseCo với tài xế, đồng thời `diem_an_toan` và `muc_uu_tien` tuy là dữ liệu cơ bản/suy ra nhưng tác động trực tiếp đến cơ hội nhận chuyến và thu nhập tài xế.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: **Không cần thiết và không cân xứng nếu quét bắt buộc đầu mọi ca.** Với tỷ lệ 41 vụ cho mượn tài khoản/quý, việc bắt toàn bộ tài xế quét sinh trắc học mỗi ngày tạo gánh nặng xâm phạm dữ liệu nhạy cảm quá mức. Phương án ít xâm phạm hơn là **quét xác thực định kỳ (ví dụ mỗi tuần một lần) kết hợp kích hoạt theo ngưỡng rủi ro bất thường** (đổi thiết bị lạ, đăng nhập ở vị trí/tốc độ bất thường, hoặc có khiếu nại từ hành khách), đồng thời cho phép xác thực thay thế (OTP + kiểm tra thủ công) trước khi khóa tài khoản.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: **Không cần gửi `anh_cccd` lặp lại ở mỗi ca sang FaceCheck.** Chỉ nên gửi `anh_cccd` **một lần duy nhất lúc tài xế đăng ký/tuyển dụng** (hoặc khi cập nhật giấy tờ mới) để tạo mẫu gốc/đối chiếu ban đầu; các lần xác thực sau chỉ đối chiếu với mẫu đã đăng ký hoặc thực hiện so khớp an toàn mà không truyền lại ảnh giấy tờ tùy thân xuyên biên giới liên tục.
- GPS mỗi giây kể cả lúc không chở khách có cần không: **Không cần thiết và vi phạm nguyên tắc tối thiểu hóa dữ liệu.** Khi tài xế không chở khách (hoặc đang nghỉ, chỉ mở app xem thông báo/thu nhập), việc ghi GPS từng giây và gia tốc 50 lần/giây là giám sát đời tư ngoài phạm vi dịch vụ. Chỉ nên thu thập GPS và cảm biến **trong thời gian thực hiện cuốc xe** (hoặc lúc đang nhận điều phối chuyến), giảm tần suất lấy mẫu đủ cho phát hiện phanh gấp/quá tốc độ và ưu tiên xử lý dữ liệu gia tốc thô trên thiết bị (edge computing), chỉ gửi tóm tắt sự kiện bất thường về máy chủ.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Máy báo thu thừa 2 trường từ `sdk-thu-thap.csv`: `danh_ba_dien_thoai` và `danh_sach_ung_dung`. Đây là dữ liệu do SDK phân tích bên thứ ba bật mặc định thu thập mà **không phục vụ bất kỳ mục đích nào của FaceCheck hay SafeScore** (vi phạm nghiêm trọng nguyên tắc tối thiểu hóa dữ liệu tại Điều 3 Luật 91/2025). Biện pháp xử lý bắt buộc: **tắt/gỡ bỏ hoàn toàn các module thu danh bạ và danh sách ứng dụng trong SDK trước khi phát hành**, xóa sạch toàn bộ dữ liệu đã lỡ thu trong môi trường thử nghiệm/vận hành, và rà soát cấu hình mặc định của mọi SDK bên thứ ba.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: **Từ chối dứt điểm và yêu cầu đàm phán sửa hợp đồng xử lý dữ liệu (DPA).** CaseCo không có cơ sở pháp lý cho mục đích huấn luyện mô hình của nhà cung cấp (`P4` có `co_so = KHONG_CO`), đồng thời ảnh khuôn mặt là dữ liệu sinh trắc học mang tính nhận dạng cá nhân rất cao nên tuyên bố "ẩn danh hóa để cải thiện mô hình" không loại bỏ được nguy cơ tái nhận dạng. Phải yêu cầu FaceCheck xóa ảnh đầu vào trong vòng 24 giờ sau khi trả kết quả và nghiêm cấm dùng dữ liệu của tài xế CaseCo để huấn luyện mô hình; nếu nhà cung cấp không chấp thuận thì thay thế nhà cung cấp khác.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được:
  1. `app_tai_xe → facecheck_sg`: Gửi `tai_xe_id`, `anh_khuon_mat`, `anh_cccd` tới API của FaceCheck Pte. Ltd. tại **Singapore** (`BEN_XU_LY`).
  2. `kho_tai_xe → sao_luu_sg`: Sao lưu hằng đêm toàn bộ kho tài xế (gồm `anh_khuon_mat`, `vector_khuon_mat`, `anh_cccd`, `toa_do_gps`, `ket_qua_khop`, `thoi_diem_quet`, `toc_do`, `gia_toc`, `diem_an_toan`) sang dịch vụ đám mây vùng **Singapore** (`BEN_XU_LY`).
  3. `app_tai_xe → sdk_phan_tich`: Gửi `tai_xe_id`, `danh_ba_dien_thoai`, `danh_sach_ung_dung` tới SDK phân tích bên thứ ba chưa rõ vị trí lưu trữ (`BEN_THU_BA`) — theo nguyên tắc thận trọng phải coi là chuyển ra nước ngoài cho tới khi xác minh được máy chủ đặt tại Việt Nam (và phải gỡ bỏ do thu thừa).
- Hồ sơ cần lập, gửi ai, hạn bao lâu:
  - Phải lập **Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài** theo **Mẫu số 09** (nộp kèm **Mẫu 01a/01b** và hợp đồng/thỏa thuận xử lý dữ liệu xuyên biên giới theo **Nghị định 356/2025, Điều 18**).
  - Đồng thời lập **Hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (DPIA)** theo **Mẫu số 10** (kèm **Mẫu 02a/02b** theo **Nghị định 356/2025, Điều 19**).
  - **Cơ quan nhận và thời hạn:** Gửi **01 bộ hồ sơ** tới cơ quan chuyên trách bảo vệ dữ liệu cá nhân (**Cục An ninh mạng và phòng, chống tội phạm sử dụng công nghệ cao — Cục A05, Bộ Công an**) trong thời hạn **60 ngày** kể từ ngày đầu tiên chuyển dữ liệu ra nước ngoài (Luật 91/2025, Điều 20) và kể từ ngày bắt đầu xử lý dữ liệu cá nhân (Luật 91/2025, Điều 21). Lưu ý: không viện dẫn miễn trừ DPIA 5 năm cho startup (Nghị định 356, Điều 41) vì CaseCo xử lý dữ liệu nhạy cảm (sinh trắc học, vị trí) thường xuyên; nếu thiếu hồ sơ hoặc hợp đồng chuyển ra nước ngoài có thể bị xử phạt theo Nghị định 330/2026 (Điều 55: 20–30 triệu đồng và buộc dừng xử lý; Điều 56: 30–100 triệu đồng).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Trước khi kích hoạt, CaseCo phải cung cấp thông báo quyền riêng tư rõ ràng bằng tiếng Việt nêu đủ: loại dữ liệu thu thập (nêu rõ dữ liệu nhạy cảm: ảnh mặt, vector sinh trắc, CCCD, GPS theo Nghị định 356 Điều 6), từng mục đích cụ thể (chống mượn tài khoản; tính điểm an toàn điều phối chuyến — tách bạch rõ các mục đích không bắt buộc), bên xử lý nước ngoài (FaceCheck Pte. Ltd. và hạ tầng sao lưu tại Singapore), thời hạn lưu trữ từng loại dữ liệu, cơ chế quyết định tự động ảnh hưởng đến xếp chuyến/khóa tài khoản, và hướng dẫn cách thực hiện quyền khiếu nại, sửa, xóa, rút đồng ý. Không sử dụng hộp thoại ép bấm "Đồng ý và nhận chuyến" để thay thế thông báo hoặc hợp thức hóa đồng ý không tự nguyện.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Tài xế gửi khiếu nại trực tiếp trên **mục Hỗ trợ / Khiếu nại trong app tài xế**, qua tổng đài hỗ trợ tài xế hoặc email đầu mối quyền riêng tư (`dpo@caseco.vn`). Người có thẩm quyền rà soát lại là **Tổ Xử lý Khiếu nại thuộc bộ phận Vận hành Tài xế** (chịu trách nhiệm bởi **Giám đốc Vận hành Tài xế**), đảm bảo **có con người xem xét độc lập** các trường hợp khóa tài khoản FaceCheck (mở khóa tạm qua OTP/gọi video trong 4 giờ nếu nghi lỗi ánh sáng/camera) và cung cấp nhật ký chi tiết các sự kiện bị trừ điểm SafeScore để tài xế đối chiếu, rà soát trong vòng **48 giờ**.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn:
  - `anh_khuon_mat` đầu ca: phía FaceCheck xóa tối đa trong **24 giờ** sau khi đối chiếu xong (không lưu 90 ngày); phía CaseCo chỉ giữ tối đa **30 ngày** phục vụ đối soát khiếu nại (hoặc **7 ngày** nếu không phát sinh tranh chấp), sau đó xóa tự động hoàn toàn.
  - `anh_cccd`: lưu theo vòng đời hợp tác tài xế phục vụ định danh ban đầu, không truyền lặp lại hằng ngày; xóa/ẩn danh sau khi tài xế chấm dứt hợp tác và hết thời hiệu giải quyết tranh chấp/lưu trữ theo luật (tối đa **20 ngày** sau ngày yêu cầu xóa hợp lệ nếu không thuộc diện giữ theo luật).
  - `vector_khuon_mat`: lưu trong thời gian tài xế hoạt động để đối chiếu; **xóa tự động trong 20 ngày** kể từ khi tài xế chấm dứt hợp tác hoặc có yêu cầu xóa hợp lệ.
  - `toa_do_gps`, `toc_do`, `gia_toc`: dữ liệu chi tiết theo giây chỉ lưu tối đa **30–90 ngày** để phục vụ tính `diem_an_toan` tuần và xử lý khiếu nại/tranh chấp chuyến; hết hạn sẽ **xóa tự động** (chỉ giữ điểm tổng hợp tuần nếu còn hợp tác).
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck:
  - Tài xế thực hiện quyền rút đồng ý (cho các mục đích dựa trên đồng ý, nếu có), phản đối hoặc yêu cầu hạn chế/sửa/xóa ngay tại **Cài đặt › Quyền riêng tư trên app tài xế**, qua **tổng đài** hoặc gửi email tới `dpo@caseco.vn`.
  - Theo **Nghị định 356/2025, Điều 5**: CaseCo phải **phản hồi trong 2 ngày làm việc** kể từ khi nhận yêu cầu. Thời hạn thực hiện: **15 ngày** đối với rút đồng ý, hạn chế, phản đối (hoặc **20 ngày** nếu bên xử lý/bên thứ ba phải cùng thực hiện); **10 ngày** đối với xem, sửa, cung cấp (**15 ngày** nếu có bên ngoài); **20 ngày** đối với xóa (**30 ngày** nếu có bên ngoài).
  - Khi tài xế yêu cầu xóa hoặc dừng xử lý, CaseCo phải **gửi lệnh chuyển tiếp tới FaceCheck Pte. Ltd. và hệ thống sao lưu Singapore** (trong vòng 24 giờ sau khi tiếp nhận) để buộc xóa các bản ghi liên quan và nhận xác nhận hoàn tất trong khung 20–30 ngày nêu trên.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29):
  - **Thông báo cho tài xế bị ảnh hưởng:** Vì sự cố liên quan đến dữ liệu sinh trắc học và dữ liệu vị trí, CaseCo phải thông báo cho tài xế bị ảnh hưởng trong vòng **72 giờ** kể từ khi phát hiện sự cố (Nghị định 356/2025, Điều 29 khoản 1 điểm a).
  - **Thông báo cơ quan chuyên trách:** Gửi thông báo tới **Cục A05 (Bộ Công an)** theo **Mẫu số 08** (gồm tính chất vụ việc, loại và số lượng dữ liệu/chủ thể bị ảnh hưởng, thông tin đầu mối liên hệ, hậu quả dự kiến và các biện pháp khắc phục đã/đang thực hiện) theo **Nghị định 356/2025, Điều 28**.
  - **Lưu hồ sơ vi phạm:** Lập và lưu trữ đầy đủ hồ sơ xử lý sự cố vi phạm bảo vệ dữ liệu cá nhân **ít nhất 5 năm** kể từ khi hoàn tất khắc phục (Nghị định 356/2025, Điều 29 khoản 1 điểm c).
  - **Nghĩa vụ của FaceCheck Pte. Ltd. (bên xử lý):** Theo hợp đồng xử lý dữ liệu (DPA), ngay khi phát hiện hoặc nghi ngờ lộ lọt ảnh/vector/CCCD, FaceCheck phải thông báo khẩn cho CaseCo **trong vòng 24 giờ** (không được chậm trễ để CaseCo kịp hoàn tất nghĩa vụ thông báo trong hạn 72 giờ theo Điều 29 và tránh chế tài phạt 40–60 triệu đồng theo Nghị định 330/2026 Điều 54).

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): **DỪNG toàn bộ mục đích P3 (xét thưởng tháng và kỷ luật tài xế dựa trên SafeScore) và P4 (FaceCheck lưu ảnh 90 ngày và sử dụng ảnh để cải thiện mô hình)** do không có cơ sở pháp lý phù hợp. Chỉ xem xét triển khai P1, P2 và P5 sau khi hoàn thành đầy đủ 6 điều kiện bắt buộc trước ngày go-live:
  1. **Tắt và gỡ bỏ module SDK phân tích bên thứ ba** đang thu thừa `danh_ba_dien_thoai` và `danh_sach_ung_dung`, xóa dữ liệu đã lỡ thu.
  2. **Ký lại DPA với FaceCheck Pte. Ltd.**: cấm sử dụng ảnh/vector để cải thiện mô hình, buộc xóa ảnh đầu vào trong 24 giờ (nếu từ chối phải đổi nhà cung cấp), và ràng buộc nghĩa vụ báo sự cố trong 24 giờ.
  3. **Sửa thiết kế thu thập để đảm bảo tính cần thiết:** chỉ gửi `anh_cccd` lần đầu tuyển dụng; giảm quét mặt sang định kỳ/theo dấu hiệu bất thường thay vì ép mọi ca; SafeScore chỉ ghi GPS/cảm biến khi đang chạy chuyến; bỏ hộp thoại ép đồng ý gắn với quyền nhận chuyến và bổ sung kênh khiếu nại có con người rà soát.
  4. **Ban hành lịch lưu giữ và xóa tự động** (ảnh đầu ca ≤ 24 giờ ở FaceCheck / ≤ 30 ngày ở CaseCo, GPS chi tiết 30–90 ngày, vector xóa trong 20 ngày sau nghỉ việc).
  5. **Lập và chuẩn bị nộp đủ bộ hồ sơ Mẫu số 09 (chuyển ra nước ngoài) và Mẫu số 10 (DPIA)** tới Cục A05 Bộ Công an đúng hạn 60 ngày; ưu tiên di chuyển hạ tầng sao lưu kho tài xế về vùng Việt Nam.
  6. **Chuyển câu hỏi cho Pháp chế** xác nhận phạm vi đưa FaceCheck/SafeScore vào Thỏa thuận đối tác tài xế theo Điều 19.1.d Luật 91/2025 và đánh giá nghĩa vụ tuân thủ bổ sung theo Luật Trí tuệ nhân tạo 134/2025 đối với hệ thống chấm điểm/nhận diện tự động ảnh hưởng thu nhập tài xế.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: **Rủi ro còn lại cao nhất là 4/9** ở `R2` (chuyển dữ liệu ra nước ngoài qua API FaceCheck Singapore và sao lưu đám mây Singapore, 2×2 = 4) và `R4` (sai sót trong quyết định tự động của FaceCheck/SafeScore, 2×2 = 4); tiếp theo là `R1` (lộ lọt dữ liệu nhạy cảm, 1×3 = 3). Mức rủi ro còn lại 4/9 là **có thể chấp nhận có kiểm soát** nếu và chỉ nếu toàn bộ 6 điều kiện trên được thực thi trước khi bật chính thức (nhờ đã loại bỏ việc truyền lặp `anh_cccd`, thu hẹp tần suất quét/GPS, có con người rà soát khiếu nại và hoàn tất hồ sơ Mẫu số 09/10). Nếu thiếu bất kỳ điều kiện nào — đặc biệt nếu FaceCheck giữ quyền huấn luyện mô hình hoặc SDK thu thừa chưa được gỡ — rủi ro giữ nguyên ở mức 9/9 và **phải DỪNG triển khai**.
- Người ký (owner nghiệp vụ): Giám đốc Vận hành Tài xế (bản dự thảo DPIA chờ hội đồng dữ liệu và lãnh đạo phê duyệt chính thức) · Nhân sự bảo vệ dữ liệu: Nhân sự Bảo vệ Dữ liệu Cá nhân (DPO) CaseCo · Ngày: 2026-12-07
