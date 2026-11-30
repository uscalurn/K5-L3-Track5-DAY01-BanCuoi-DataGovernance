# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/<ten-nhom>/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](Rubric.md).

- **Nhóm:** …
- **Thành viên:** …
- **Ca được giao:** …

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| … | Lỗi bắt đầu | … | … |
| … | … | … | … |
| … | Được phát hiện | … | … |
| … | Được xử lý | … | … |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | … | … |
| 2 | Lỗi gì tồn tại? | … | … |
| 3 | Ai đã thấy, khi nào? | … | … |
| 4 | Quyết định nào đã không được ra? | … | … |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

> **GỢI Ý CÂU 5–7 (Người 3) · XÓA TRƯỚC KHI NỘP**
>
> Làm sau khi nhóm đã chốt câu 4. Câu 5–7 đều xoay quanh quyết định ở câu 4.
>
> **Câu 5 · Vai trò** (video L2)
> - Quyết định ở câu 4 là quyết định về *nghiệp vụ* (con số này nghĩa là gì, có được dùng không) hay về *vận hành hệ thống*?
> - Trong hồ sơ ca, ai *muốn làm*, ai *chạy hệ thống*, ai *chịu trách nhiệm kết quả*? Người có quyền quyết thường là người thứ ba.
> - Ghi **một chức danh** và một câu lý do. "Phòng IT", "cả nhóm", tên một đơn vị chỉ được nửa điểm hoặc 0.
>
> **Câu 6 · Kiểu hỏng** (video L4). Năm kiểu:
> 1. Mua công cụ trước khi có vai trò: có công cụ, không có người quyết.
> 2. Chính sách không ai thực thi: quy tắc có trên giấy, không ai buộc làm theo.
> 3. Steward kiêm nhiệm: có tên vai trò, không có giờ thật cho việc đó.
> 4. Không đo được: không chứng minh được gì, nên mất ngân sách.
> 5. Chỉ biết nói không: đường chính thức quá chậm, nên người ta đi vòng.
> - Trong ca, đã có quy tắc hay điều kiện nào trên giấy chưa? Có ai được giao vai mà không làm? Có ai đi đường tắt không?
> - Phải kèm **một dấu hiệu đo được từ trước**: một con số, một bản ghi, một sự kiện có ngày. Ví dụ dạng: "từ ngày ..., bảng ... đã ...". Nếu không kiểu nào khớp gọn, lập luận vì sao; vẫn được đủ điểm.
>
> **Câu 7 · Chi phí** (video L3)
> - *Trực tiếp*: tiền mất ngay vì sự cố (lỗ, hoàn trả, phạt).
> - *Làm lại*: công sức truy lỗi, sửa, đối soát, điều tra.
> - *Cơ hội bị lỡ*: chỉ ghi khi hồ sơ có số liệu, không tự bịa.
> - Mỗi con số ghi nguồn (trang nào của báo cáo gốc). Số nào là ước đoán thì ghi **khoảng** (từ ... đến ...) và **giả định** (vì sao chọn khoảng đó).

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | … |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

### Thẻ 3

> **GỢI Ý THẺ 3 (Người 3) · XÓA TRƯỚC KHI NỘP**
>
> - **Chặn ở đâu?** Thẻ 1 và 2 của bạn khác có thể chặn ở chỗ khác. Thẻ 3 nên chặn ở một điểm khác trong chuỗi *lỗi tồn tại → có người thấy → quyết định chính thức*, để 3 thẻ không trùng nhau.
> - **Ngưỡng:** phải kiểm tra được bằng có/không hoặc một con số. "Lệch quá X%", "chưa có chữ ký thì không chạy" đạt; "theo dõi kỹ hơn" không đạt.
> - **Người ký:** đúng một chức danh. Thường khớp với vai trò ở câu 5.
> - **Tự động:** hệ thống tự chặn, tự báo hoặc tự ghi. Cuộc họp, email nhắc nhở không tính.
> - **Bằng chứng:** sau khi chạy, để lại gì để người khác kiểm lại được (log, bản ghi phê duyệt, phiếu)?
> - **Đáng làm không:** so *chi phí một lần chạy × số lần chạy* với *xác suất xảy ra × thiệt hại* (lấy từ câu 7). Ghi rõ giả định.
> - Viết xong, gửi cho bạn khác trong nhóm soát 4 tiêu chí: ngưỡng, người ký, tự động, bằng chứng.

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
