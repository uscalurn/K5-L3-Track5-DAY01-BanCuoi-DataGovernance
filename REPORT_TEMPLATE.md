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
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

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
