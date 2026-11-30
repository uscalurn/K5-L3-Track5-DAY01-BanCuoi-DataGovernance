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
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter của NASA bị mất ngày 23/09/1999 do dữ liệu xung lực không tuân thủ đơn vị đo đạc trong đặc tả giao tiếp, dẫn đến sai lệch tính toán quỹ đạo | Báo cáo NASA, ngày 10/11/1999, trang 6-7 và 16 |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES xuất dữ liệu xung lực trong tệp AMD theo đơn vị lbf·s thay vì N·s như quy định trong Software Interface Specification (SIS). Phần mềm điều hướng sử dụng dữ liệu này với giả định rằng đơn vị đã đúng, khiến ảnh hưởng của lực đẩy lên quỹ đạo bị đánh giá thấp khoảng 4.45 lần | Báo cáo NASA, trang 16-17 |
| 3 | Ai đã thấy, khi nào? | Tháng 4/1999, các kỹ sư điều hướng vận hành tại JPL nhận thấy dữ liệu AMD đánh giá thấp ảnh hưởng của lực đẩy lên quỹ đạo, trong vòng khoảng 1 tuần kể từ khi bắt đầu sử dụng các tệp đã chỉnh sửa định dạng. Những mâu thuẫn dữ liệu được trao đổi qua email thay vì quy trình xử lý bất thường chính thức ISA | Báo cáo NASA, trang 18 và 22 |
| 4 | Quyết định nào đã không được ra? | Quyết định chính thức việc đưa bất thường dữ liệu AMD vào quy trình ISA để điều tra, xác minh sự tuân thủ đặc tả SIS và xác nhận dữ liệu đủ tin cậy trước khi tiếp tục sử dụng cho các quyết định quỹ đạo quan trọng | Báo cáo NASA, trang 22-23, mục `Communications Among Project Elements` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Người tạo dữ liệu, người sử dụng dữ liệu và người chịu trách nhiệm bảo đảm dữ liệu đáng tin cậy không nhất thiết là cùng một người: nhóm phát triển phần mềm mặt đất của Lockheed Martin Astronautics (LMA) tạo dữ liệu AMD qua phần mềm SM_FORCES; nhóm điều hướng (Navigation Team) tại JPL dùng dữ liệu AMD để tính quỹ đạo; quản lý dự án và hệ thống kỹ thuật của JPL phải bảo đảm quy trình tích hợp, xác minh và chất lượng dữ liệu trước khi sử dụng.<br>**Vai trò: Steward. Chức danh: Mission Assurance Manager (Quản lý đảm bảo nhiệm vụ).** Lý do: người này phải theo dõi việc tuân thủ SIS, quản lý các ISA và bảo đảm bất thường được xử lý chính thức trước khi dữ liệu tiếp tục được sử dụng. | Báo cáo NASA, trang 6–7, 9–10 (các bên tạo, dùng, chịu trách nhiệm); trang 27–28 (Mission Assurance Manager có thể bảo đảm tệp AMD đáp ứng SIS và theo dõi việc giải quyết ISA); trang 22–23 (nhóm điều hướng dùng email thay vì quy trình ISA chính thức) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2: Chính sách không ai thực thi.** Quy trình ISA đã tồn tại, nhưng khi phát hiện xung đột dữ liệu, nhóm vẫn giải quyết qua email thay vì đưa vấn đề vào hệ thống theo dõi chính thức. Đây là thất bại trong thực thi quy trình, không đơn thuần là thiếu chính sách.<br>**Dấu hiệu đo được từ trước:** tháng 4/1999, chỉ trong vòng một tuần sau khi bắt đầu sử dụng các tệp AMD đã sửa định dạng, nhóm nhận thấy dữ liệu bất thường; AMD xảy ra thường xuyên gấp 10–14 lần dự kiến của nhóm điều hướng; sai lệch đơn vị gây chênh lệch hệ số 4,45 lần. | Báo cáo NASA, trang 17–18 và 22 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** báo cáo giai đoạn I không nêu giá trị bằng tiền của tàu MCO hoặc tổng chi phí sứ mệnh, vì vậy không tự gán một con số cho thiệt hại trực tiếp.<br>**Làm lại:** thành lập hai nhóm điều tra tại JPL trước khi có ban điều tra NASA; thành lập Mishap Investigation Board ngày 15/10/1999; họp điều tra tại JPL trong 5 ngày, từ 18–22/10/1999; rà soát phần mềm, quy trình xác minh, giao tiếp giữa các nhóm và xây dựng khuyến nghị phòng ngừa. Ước tính: 45 ngày công cho riêng ban điều tra, giả định 9 thành viên làm việc đủ 5 ngày (9 × 5). Đây chỉ là ước tính tối thiểu, chưa tính thời gian chuẩn bị, nhân sự kỹ thuật và hai nhóm điều tra JPL; không phải số liệu chi phí NASA công bố.<br>**Cơ hội bị lỡ:** mất nhiệm vụ vệ tinh thời tiết liên hành tinh đầu tiên của NASA tại sao Hỏa; mất vai trò chuyển tiếp thông tin liên lạc cho Mars Polar Lander; mất giai đoạn lập bản đồ khoa học dự kiến từ tháng 3/2000 đến tháng 1/2002, khoảng 22 tháng. Báo cáo giai đoạn I không có số liệu định giá bằng tiền cho những cơ hội này. | Báo cáo NASA, trang 6, 9–13 (trực tiếp, cơ hội bị lỡ); trang 15–16 (làm lại) |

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
| Tên kiểm soát | Kiểm tra đơn vị và giá trị xung lực của tệp AMD |
| Đặt ở đâu | Điểm trao đổi dữ liệu giữa SM_FORCES và phần mềm điều hướng |
| Ngưỡng hoặc điều kiện | Dữ liệu phải sử dụng N·s; bộ kiểm thử với giá trị chuẩn phải đạt 100%, sai số quy đổi không vượt quá 0.1% |
| Người ký (một chức danh) | Kỹ sư trưởng hệ thống (Chief Systems Engineer) |
| Tự động thế nào | Chạy kiểm thử giá trị chuẩn khi cập nhật phần mềm; kiểm tra đặc tả dữ liệu khi tiếp nhận tệp AMD. Nếu không đạt, đánh dấu dữ liệu chưa được xác minh và tự động tạo báo cáo ISA để xử lý |
| Bằng chứng để lại | Nhật ký kiểm thử, phiên bản phần mềm, giá trị đầu vào và đầu ra, trạng thái PASS/FAIL, mã ISA và bản ghi phê duyệt |
| Đáng làm không | So sánh chi phí triển khai và vận hành với mức thiệt hại kỳ vọng có thể tránh được |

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
