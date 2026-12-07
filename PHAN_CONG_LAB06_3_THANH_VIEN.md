# PHÂN CÔNG LAB 6 — PRIVACY LAW

**AI20K · Track 5 · Nhóm 3 người**  
Mục tiêu: làm song song, không sửa trùng file, không phụ thuộc vào tiến độ của nhau trong giai đoạn làm bài. Chỉ đồng bộ kết quả một lần ở bước tích hợp cuối.

## 1. Tổng quan

| Thành viên | Họ tên | Gói công việc | Điểm rubric | Thời lượng dự kiến |
|---|---|---|---:|---:|
| Người 1 | Nguyễn Minh Nhân | Ba chu trình: cơ sở pháp lý, đồng ý, quyền chủ thể, k-ẩn danh | 40/100 | 45–60 phút |
| Người 2 | Phạm Quang Tuấn | Toàn bộ DPIA FaceCheck và SafeScore | 60/100 | 50–70 phút |
| Người 3 | Nguyễn Quang Tiệp | Capstone DPIA, Charter, TEAM.md, báo cáo và tích hợp | Capstone, không cộng thêm vào 100 điểm Lab | 45–65 phút + 10–15 phút tích hợp |

Thời lượng là ước tính tổ chức công việc, không phải thời gian chính thức. Điểm là trọng số các phần của bài nhóm, không phải điểm cá nhân. Nhóm cần chuẩn bị sẵn fork Ngày 3 (catalog, lineage) và Ngày 5 (Charter, phân loại, lịch lưu giữ), gồm các nội dung kế thừa và chỉnh sửa theo phản hồi. Không cần chờ nhau để bắt đầu.

## 2. Người 1 — Ba chu trình thực hành (40 điểm)

### File sở hữu độc quyền

| File | Công việc | Điểm |
|---|---|---:|
| `ngay-06/co-so-phap-ly.csv` | 8 hoạt động H1–H8: kết luận, cơ sở, nguyên tắc, lý do | 10 |
| `ngay-06/dong-y.csv` | 4 màn hình A–D, năm điều kiện đồng ý và kết luận | 5 |
| `ngay-06/ban-do-muc-dich.csv` | Bản đồ tất cả hệ thống, kể cả bản sao trong lineage; cơ sở và nghĩa vụ lưu giữ | 15 |
| `ngay-06/khai-quat.json` | Bảng 12 dòng đạt k ≥ 3; giải thích nhóm còn lộ thông tin; bài 300 chuyến nếu có thời gian | 10 |

### Đầu vào có sẵn, chỉ đọc

- `du-lieu/hoat-dong-xu-ly.csv`, `du-lieu/man-hinh-dong-y.md`.
- `du-lieu/he-thong.csv`, `du-lieu/lineage.csv`, `du-lieu/yeu-cau-chu-the.csv`, `du-lieu/ngay-nghi.csv`.
- `du-lieu/bang-12.csv`, `du-lieu/chuyen-di-cong-bo.csv`, `du-lieu/vung-quan.csv`.
- Handout 16, slide Ngày 6 và văn bản pháp luật gốc khi cần đối chiếu.

### Thứ tự làm và tự kiểm

```powershell
python scripts/kiem_co_so.py
python scripts/kiem_dong_y.py
python scripts/kiem_yeu_cau.py
python scripts/kiem_yeu_cau.py --chi-tiet Y02
python scripts/kiem_yeu_cau.py --chi-tiet Y05
python scripts/kiem_yeu_cau.py --chi-tiet Y06
python scripts/kiem_yeu_cau.py --chi-tiet Y08
python scripts/kiem_an_danh.py
```

- [ ] Cơ sở pháp lý đủ 8 dòng, giá trị hợp lệ.
- [ ] Đồng ý đủ 4 màn hình, kết luận nhất quán với năm điều kiện.
- [ ] Bản đồ đủ cả bản sao lineage, bảng in 8 yêu cầu, không còn cảnh báo bỏ sót bản sao.
- [ ] k-ẩn danh in ĐẠT, k ≥ 3 trên bảng 12 dòng; giải thích nhóm vẫn lộ và vì sao.
- [ ] Kiểm tra căn cứ và lý do; không coi script pass là đúng luật.

### Gói bàn giao cho Người 3 (gửi qua chat, không sửa lab-6.md)

- Chu trình 1: hoạt động tranh luận lâu nhất, kết luận sau chữa, cặp mã cùng dữ liệu khác mục đích, màn hình đồng ý hợp lệ và điều kiện hỏng của C.
- Chu trình 2: hạn thực hiện, tình trạng máy in, ý kiến nhóm cho Y02/Y05/Y06/Y08; bản sao bị bỏ sót; hệ thống phải giữ theo luật đối với Y02 và lý do.
- Chu trình 3: quy tắc khái quát, k, l máy in, nhóm còn lộ và giải thích; kết quả mở rộng nếu làm, nếu không ghi rõ không thực hiện phần tùy chọn.
- Căn cứ đã đối chiếu, câu hỏi còn mở cho Pháp chế, nguồn gợi ý AI nếu có; một việc đã làm và một điều học được cho INDIVIDUAL.

**Không phụ thuộc Người 2 hay Người 3 để hoàn thành gói này.**

## 3. Người 2 — Toàn bộ DPIA FaceCheck và SafeScore (60 điểm)

### File sở hữu độc quyền

| File | Công việc | Điểm |
|---|---|---:|
| `ngay-06/luong-du-lieu.csv` | Bước 1: luồng dữ liệu, các chặng nước ngoài và bên nhận | 10 |
| `ngay-06/muc-dich.csv` | Bước 2: từng mục đích, cơ sở pháp lý, trường cần, căn cứ | 15 |
| `ngay-06/dpia.md` | Mục 1–5: mô tả, dữ liệu nhạy cảm, tính cần thiết, chuyển xuyên biên giới, quyền tài xế và sự cố | 10 |
| `ngay-06/rui-ro.csv` | Bước 4–5: ít nhất 5 rủi ro, biện pháp, owner, điểm sau | 15 |
| `ngay-06/dpia.md` | Mục 6: kết luận, điều kiện, rủi ro còn lại, người ký | 10 |

### Đầu vào có sẵn, chỉ đọc

- `du-lieu/mo-ta-tinh-nang.md`, `du-lieu/sdk-thu-thap.csv`, `du-lieu/danh-muc-truong.csv`.
- `docs/handouts/16-huong-dan-lab-6.md`, `RUBRIC.md`, slide Ngày 6.
- Văn bản pháp luật gốc khi đối chiếu căn cứ.

### Thứ tự làm và tự kiểm

1. Luồng dữ liệu: ít nhất 6 mũi tên; kiểm đủ hai chặng nước ngoài đã biết (API nhận diện và sao lưu); đánh dấu SDK chưa rõ nơi lưu. Tên trường theo danh mục.
2. Mục đích: mỗi mục đích một dòng, kể cả mục đích bổ sung; đánh giá tính tự nguyện, không gộp mục đích hoặc mặc định có cơ sở.
3. DPIA mục 1–5: trả lời trường thu thừa, phương án ít xâm phạm hơn, điều khoản nhà cung cấp, chuyển ra nước ngoài, quyền và xử lý sự cố của tài xế.
4. Rủi ro: ít nhất 5, đúng loại; điểm = khả năng × mức hại; mọi điểm ≥ 4 có biện pháp, owner nghiệp vụ và điểm sau. Không hạ điểm nếu thiếu căn cứ.
5. DPIA mục 6: kết luận nhất quán với rủi ro còn lại, điều kiện và người ký. Không tự nhận đã có phê duyệt thực tế.

Chạy sau từng bước:

```powershell
python scripts/kiem_dpia.py
```

- [ ] Không còn lỗi hình thức của DPIA; giải quyết hoặc giải trình mọi cảnh báo.
- [ ] Số chặng nước ngoài, trường thu thừa, dữ liệu nhạy cảm và điểm rủi ro khớp output script.
- [ ] Kết luận phù hợp với căn cứ, tính cần thiết, biện pháp và rủi ro còn lại.

Script tự sinh `ket-qua/dpia-tom-tat.md`. Người 2 được chạy script để kiểm tra nhưng **không commit file máy sinh**; Người 3 sẽ sinh và commit phiên bản cuối từ main đã tích hợp.

### Gói bàn giao cho Người 3 (gửi qua chat)

- Số chặng ra nước ngoài và danh sách chặng, tình trạng hồ sơ; số trường thu thừa máy in.
- Rủi ro còn lại cao nhất, kết luận, điều kiện, chức danh người ký và nhân sự bảo vệ dữ liệu.
- Câu hỏi cho Pháp chế, cảnh báo chưa giải quyết, nguồn gợi ý AI nếu có; một việc đã làm và một điều học được cho INDIVIDUAL.

**Không phải đợi kết quả H1–H8, bản đồ mục đích hay k-ẩn danh của Người 1.** Tất cả đầu vào để làm DPIA đã có trong đặc tả và danh mục trường của đề bài.

## 4. Người 3 — Capstone, Charter và tích hợp

### File sở hữu độc quyền

| File | Công việc |
|---|---|
| `capstone/dpia-nhap.md` | DPIA cho một tính năng có thật trong catalog nhóm, không phải FaceCheck/SafeScore |
| `capstone/van-hanh/charter-v0.md` | Kế thừa Charter Ngày 2–5, bổ sung mục Bảo vệ dữ liệu cá nhân |
| `TEAM.md` | 3 thành viên, bảng phân công, vai luân phiên, INDIVIDUAL |
| `ngay-06/lab-6.md` | Báo cáo chính thức, ghi kết quả thực tế và nguồn gợi ý AI nếu có |
| `ket-qua/dpia-tom-tat.md` | Chỉ sinh bằng script từ phiên bản cuối, không sửa tay |

### Làm ngay từ đầu (không đợi hai người còn lại)

- Chọn tính năng từ catalog Ngày 3 của nhóm; soát owner với RACI, catalog và phân loại Ngày 5. Nếu chưa có các tài liệu cũ, yêu cầu nhóm cung cấp ngay; không tự bịa owner hoặc nội dung kế thừa.
- Hoàn thành DPIA Capstone theo sáu mục của mẫu: mô tả, luồng, mục đích/cơ sở, cần thiết, rủi ro, kết luận; chọn tính năng không trùng hai tính năng Lab.
- Chép Charter đã nộp Checkpoint 1 (Ngày 2–5), kể cả sửa theo phản hồi. Giữ nguyên các mục dành cho những ngày sau.
- Soạn phần chính sách Ngày 6: cơ sở pháp lý cho ba hoạt động, quản lý đồng ý, quyền chủ thể, chuyển xuyên biên giới, quy trình DPIA, PETs, nhân sự bảo vệ dữ liệu và tiếp nhận báo cáo vi phạm. Phần kết quả Lab cụ thể phải đối chiếu sau khi tích hợp.
- Điền TEAM.md, thêm dòng thành viên thứ 3; trên fork công khai dùng tên GitHub và để trống họ tên/MSSV. Ghi phân công và chuẩn bị phần INDIVIDUAL; không viết thay trải nghiệm của người khác.
- Chuẩn bị bố cục `lab-6.md` theo mẫu; chưa có kết quả thì chưa khẳng định đã đạt hay điền số liệu dự đoán.

### Chỉ ở bước tích hợp cuối

1. Nhận hai gói bàn giao, cập nhật main, chạy lại các script trên repo đã tích hợp.
2. Hoàn tất `lab-6.md` theo output thực tế, ghi đầy đủ các câu trả lời, nguồn và kết luận.
3. Chốt số liệu, chặng chuyển dữ liệu, k/l, DPIA và người ký trong Charter, đảm bảo nhất quán với các file liên quan.
4. Ghi đủ INDIVIDUAL do từng người gửi; soát chéo nội dung và căn cứ, chạy kiểm tra tổng thể.
5. Commit file thuộc quyền sở hữu, bao gồm bản tóm tắt DPIA máy sinh; đẩy main và thông báo nhóm nộp LMS.

```powershell
python -m labkit
python -m labkit --capstone
```

**Capstone có thể làm độc lập ngay.** Báo cáo và một phần Charter bắt buộc cần kết quả cuối của Người 1–2; không thể loại bỏ phụ thuộc này mà vẫn đáp ứng đúng đề bài. Không cần chờ trong thời gian soạn Capstone và phần chính sách độc lập.

## 5. Quyền sở hữu file và Git

Mỗi file ở trên chỉ có một người được chỉnh sửa/commit. Người khác chỉ đọc. Không chỉnh dữ liệu trong `du-lieu/`, không chỉnh script, labkit, rubric hay tiêu chí chấm để qua kiểm tra. Không đưa dữ liệu cá nhân thật, khóa hoặc mật khẩu vào repo.

Theo `RULES.md` và `SUBMISSION.md`, cả ba làm trên **main của cùng một fork**, không mở PR vào repo đề bài. Làm song song trên máy riêng, đồng bộ các lần push ngắn; không cần chờ phần nghiệp vụ của nhau.

### Bắt đầu (cả ba người)

```powershell
$env:PYTHONUTF8 = "1"
git status
git switch main
git pull --ff-only origin main
python check_setup.py
```

Nếu working tree chưa sạch, xử lý các thay đổi đang làm trước khi switch/pull. Mỗi người chỉ `git add` file được giao; không dùng `git add .`.

### Người 1 — commit phần riêng

```powershell
git add ngay-06/co-so-phap-ly.csv ngay-06/dong-y.csv ngay-06/ban-do-muc-dich.csv ngay-06/khai-quat.json
git diff --cached --name-only
git commit -m "feat: complete privacy legal basis rights and anonymization"
git status
git pull --rebase origin main
git push origin main
```

### Người 2 — commit phần riêng

```powershell
git add ngay-06/luong-du-lieu.csv ngay-06/muc-dich.csv ngay-06/rui-ro.csv ngay-06/dpia.md
git diff --cached --name-only
git commit -m "feat: complete FaceCheck and SafeScore DPIA"
git status
```

Nếu `git status` chỉ ra `ket-qua/dpia-tom-tat.md` bị thay đổi do script, có thể bỏ thay đổi **chỉ ở file máy sinh đó** (sau khi đã lưu output cần bàn giao):

```powershell
git restore -- ket-qua/dpia-tom-tat.md
git pull --rebase origin main
git push origin main
```

Không dùng `git restore` cho file bài làm. Đảm bảo working tree sạch trước pull rebase.

### Người 3 — tích hợp và commit cuối

Có thể commit sớm phần Capstone và TEAM.md đã hoàn thiện. Trước khi tích hợp, commit hoặc stash riêng công việc đang dở của mình để working tree sạch, sau đó đồng bộ main; nếu stash thì khôi phục đúng stash trước khi hoàn thiện các file. Không commit bản báo cáo có số liệu giả hoặc kết luận chưa kiểm tra.

```powershell
git pull --rebase origin main
python scripts/kiem_dpia.py
python -m labkit
python -m labkit --capstone
```

Sau khi điền báo cáo, Charter và kiểm tra lại thành công:

```powershell
git add capstone/dpia-nhap.md capstone/van-hanh/charter-v0.md ngay-06/lab-6.md TEAM.md ket-qua/dpia-tom-tat.md
git diff --cached --name-only
git commit -m "feat: finalize privacy capstone charter and lab report"
git status
git pull --rebase origin main
python -m labkit
python -m labkit --capstone
# Nếu kết quả máy sinh thay đổi sau lần kiểm tra, xem diff và commit bổ sung trước khi push.
git push origin main
```

Nếu push bị từ chối do thành viên khác vừa push: kiểm tra working tree sạch, pull rebase rồi push lại. Không force-push. Nếu có conflict bất ngờ, kiểm tra file trùng và trao đổi với owner trước khi giải quyết. Phân công giúp tránh conflict nội dung nhưng không loại bỏ việc Git yêu cầu đồng bộ main.

`ket-qua/cong-bo-*.csv` đã được `.gitignore` loại trừ; không ép add. `ket-qua/dpia-tom-tat.md` phải được nộp theo SUBMISSION.

## 6. Mốc phối hợp

| Mốc | Người 1 | Người 2 | Người 3 |
|---|---|---|---|
| Bắt đầu | Pháp lý và đồng ý | Đọc đặc tả, luồng DPIA | Chọn Capstone từ catalog, chuẩn bị TEAM.md |
| Làm song song | Quyền chủ thể, k-ẩn danh | Mục đích, cần thiết, rủi ro, kết luận | DPIA Capstone, Charter kế thừa và chính sách |
| Xong phần riêng | Kiểm tra, commit/push, gửi output | Kiểm tra, commit/push, gửi output | Chuẩn bị báo cáo, kiểm chứng căn cứ |
| Tích hợp cuối | Sẵn sàng giải đáp/sửa lỗi thuộc gói mình nếu có | Sẵn sàng giải đáp/sửa lỗi thuộc gói mình nếu có | Đồng bộ, hoàn thiện báo cáo/Charter, sinh tóm tắt DPIA, kiểm tra và push |

Nếu thực hiện hoạt động luân phiên trong lớp, vẫn ghi đúng Người gõ/Người đọc/Người chạy thực tế vào TEAM.md theo hướng dẫn; vai học tập không thay đổi quyền commit file.

## 7. Điều kiện nộp bài

- [ ] Đủ 9 file trong `ngay-06/`, 2 file Capstone, `TEAM.md` và tóm tắt DPIA máy sinh.
- [ ] `python -m labkit` in `Sẵn sàng nộp`.
- [ ] `python -m labkit --capstone` in `Sẵn sàng nộp cả phần capstone`.
- [ ] Kiểm tra riêng k-ẩn danh thực sự ĐẠT, xử lý cảnh báo DPIA và bản sao lineage; checker tổng thể chỉ soát hình thức, không đảm bảo đúng chuyên môn.
- [ ] Charter kế thừa đủ nội dung Checkpoint 1, kết luận và owner nhất quán; Capstone đẩy trước 23:59 cùng ngày (giờ Việt Nam).
- [ ] Main trên fork chứa đủ bài, không có commit sửa đề hoặc script; mỗi thành viên nộp link fork trên LMS.
- [ ] Mỗi thành viên tự làm phiếu ra lớp (0/1/2 điểm) và bài cá nhân tối đa 400 chữ trước Ngày 7 theo Handout 17.

## 8. Căn cứ và giới hạn

Kế hoạch được đối chiếu trực tiếp với repo `K5-L3-Track5-Day06-PrivacyLaw-main.zip`: `RULES.md`, `SUBMISSION.md`, `RUBRIC.md`, `CHECKPOINTS.md`, `TEAM.md`, các mẫu `ngay-06/lab-6.md`, `ngay-06/dpia.md`, `capstone/dpia-nhap.md`, `capstone/van-hanh/charter-v0.md`, `labkit/__main__.py`, các script sinh kết quả và Handout 17. Cách chia gói, thời lượng và quy trình bàn giao là đề xuất tổ chức, không phải rubric mới. Tài liệu này không điền thay nội dung bài làm hay xác nhận đã pass; các thành viên phải tự phân tích, đối chiếu căn cứ gốc và ghi nguồn gợi ý AI theo quy định.
