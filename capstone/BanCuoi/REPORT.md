# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/<ten-nhom>/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](Rubric.md).

- **Nhóm:** …
- **Thành viên:** …
- **Ca được giao:** …

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận từ A1–A3:** Nhóm đã ghi nhận Mars Climate Orbiter bị mất ngày 23/09/1999 và bất thường được nhận thấy từ tháng 4/1999 (NASA, [tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)); kết luận về quyết định bị thiếu chờ nhóm chốt bản nháp A4: …
- **Con số đáng chú ý nhất:** Từ tín hiệu bất thường trong tháng 4 đến lúc xác định nguyên nhân ngày 29/09/1999 là **152–181 ngày**, khoảng suy ra từ các mốc của NASA ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18), [tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)), khác với thời gian từ lúc lỗi khởi phát.
- **Đề nghị theo định hướng Người 1:** Đối chiếu kết quả điều hướng độc lập trong quá trình vận hành, cảnh báo và yêu cầu xác minh khi vượt ngưỡng; ngưỡng, chức danh phê duyệt, hạn thực hiện và việc nhóm có chọn Thẻ 1 hay không còn **CHỜ XÁC NHẬN**: …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

Nguồn đối chiếu: NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10/11/1999 ([bản gốc](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf)). Số trang bên dưới là số in trên báo cáo, trùng thứ tự trang PDF của bản này. Đây là các mốc bằng chứng; chưa xác định được ngày lỗi bắt đầu.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước tháng 4/1999 | Tệp AMD chưa được dùng để xác định quỹ đạo trong bốn tháng đầu hành trình. | Kỹ sư điều hướng vận hành | NASA, tr. 17–18, mục 5, đoạn nối hai trang ([tr. 17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17)) |
| Tháng 4/1999, chưa rõ ngày | Bắt đầu dùng tệp đã sửa định dạng; nhận thấy bất thường trong vòng một tuần. | Kỹ sư điều hướng vận hành tại JPL | NASA, tr. 18, mục 5, hai đoạn đầu ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)) |
| 23/09/1999 | Mất tín hiệu lúc 09:04:52 UTC; không thu lại được sau khoảng che khuất dự kiến. | Nguồn mô tả ở cấp vận hành, không chỉ định một chức danh riêng cho mốc này | NASA, tr. 13, mục 2, đoạn cuối ([tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13)) |
| Đến 25/09/1999 | Tiếp tục thử thu lại tín hiệu nhưng không thành công. | Nguồn không chỉ định chức danh riêng cho mốc này | NASA, tr. 13, mục 2, đoạn cuối ([tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13)) |
| 27/09/1999 | Trao đổi kỹ thuật về các sai lệch điều hướng. | Kỹ sư điều hướng vận hành và kỹ sư tàu | NASA, tr. 14, mục 2, đoạn đầu ([tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)) |
| 29/09/1999 | Mốc xác định nguyên nhân sau sự cố; xem nội dung phát hiện tại nguồn. | Nguồn không chỉ định một chức danh riêng cho phát hiện ngày này | NASA, tr. 14, mục 2, đoạn đầu ([tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)) |
| 10/11/1999 | Công bố báo cáo Phase I. | Ban điều tra MIB (cơ quan công bố) | NASA, trang bìa ([trang bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1)) |

**Độ trễ và cách chọn mốc**

| Khoảng cần phân biệt | Kết quả | Căn cứ và giới hạn |
|---|---|---|
| Lúc lỗi khởi phát → lần đầu nhận thấy bất thường | Chưa tính được | Các đoạn đã đối chiếu không xác định ngày khởi phát lỗi; không lấy ngày phóng hoặc ngày bắt đầu dùng tệp làm ngày phát sinh lỗi. |
| Bắt đầu dùng tệp đã sửa định dạng → nhận thấy bất thường | Trong vòng một tuần | NASA nêu trực tiếp ở tr. 18; đây là thời gian từ lúc sử dụng tệp, không phải từ lúc lỗi khởi phát ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)). |
| Nhận thấy bất thường trong tháng 4 → xác định nguyên nhân ngày 29/09/1999 | **152–181 ngày** | Khoảng tính theo ngày, không cộng thêm ngày đầu: 29/09 − 30/04 = 152; 29/09 − 01/04 = 181; dùng toàn bộ 01–30/04 vì nguồn không nêu ngày cụ thể (NASA, tr. 18 và 14). |
| Mất tàu ngày 23/09 → xác định nguyên nhân ngày 29/09/1999 | **6 ngày** | Hiệu hai ngày trong NASA, tr. 13–14; không phải khoảng từ tín hiệu bất thường đầu tiên. |

Mốc 10/11/1999 là ngày báo cáo, không được dùng làm ngày phát hiện hoặc ngày khôi phục tàu. Các khoảng tính ngày ở trên là phép suy ra từ nguồn, không phải số đo được NASA công bố sẵn; nguồn ở [tr. 13–14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) và [trang bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1).

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter của NASA bị mất ngày 23/09/1999 do dữ liệu xung lực không tuân thủ đơn vị đo đạc trong đặc tả giao tiếp, dẫn đến sai lệch tính toán quỹ đạo | Báo cáo NASA, ngày 10/11/1999, trang 6-7 và 16; mục Executive Summary và mục 4 ([tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16)) |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES xuất dữ liệu xung lực trong tệp AMD theo đơn vị lbf·s thay vì N·s như quy định trong Software Interface Specification (SIS). Phần mềm điều hướng sử dụng dữ liệu này với giả định rằng đơn vị đã đúng, khiến ảnh hưởng của lực đẩy lên quỹ đạo bị đánh giá thấp khoảng 4.45 lần | Báo cáo NASA, trang 16-17; mục 4 và mục 5, Contributing Cause No. 1 ([tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16), [tr. 17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17)) |
| 3 | Ai đã thấy, khi nào? | Tháng 4/1999, các kỹ sư điều hướng vận hành tại JPL nhận thấy dữ liệu AMD đánh giá thấp ảnh hưởng của lực đẩy lên quỹ đạo, trong vòng khoảng 1 tuần kể từ khi bắt đầu sử dụng các tệp đã chỉnh sửa định dạng. Những mâu thuẫn dữ liệu được trao đổi qua email thay vì quy trình xử lý bất thường chính thức ISA | Báo cáo NASA, trang 18 và 22; mục 5: Contributing Cause No. 1, hai đoạn đầu tr. 18; Communications Among Project Elements, đoạn về email và ISA tr. 22 ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18), [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)) |
| 4 | Quyết định nào đã không được ra? | Quyết định chính thức việc đưa bất thường dữ liệu AMD vào quy trình ISA để điều tra, xác minh sự tuân thủ đặc tả SIS và xác nhận dữ liệu đủ tin cậy trước khi tiếp tục sử dụng cho các quyết định quỹ đạo quan trọng | Báo cáo NASA, trang 22-23, mục `Communications Among Project Elements` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

## Phần B · Thẻ kiểm soát

### Thẻ 1

> **Bản nháp từ định hướng Người 1 đã cung cấp.** Nội dung dưới đây trình bày lựa chọn của người học; đây là kiểm soát đề xuất, chưa phải kiểm soát NASA đã thực hiện hay quyết định được cả nhóm phê duyệt. Các mục **CHỜ NGƯỜI 1 XÁC NHẬN** chưa đủ để coi thẻ đã hoàn thành.

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối chiếu kết quả điều hướng độc lập để phát hiện sớm sai lệch dữ liệu |
| Đặt ở đâu | Trong quá trình tính toán và xác minh quỹ đạo khi vận hành |
| Ngưỡng hoặc điều kiện | Khi vượt ngưỡng: cảnh báo và yêu cầu xác minh trước khi tiếp tục sử dụng kết quả cho quyết định quan trọng, theo định hướng Người 1; **CHỜ NGƯỜI 1 XÁC NHẬN:** đại lượng đối chiếu, đơn vị và ngưỡng cụ thể: … |
| Người ký (một chức danh) | **CHỜ NGƯỜI 1 XÁC NHẬN:** đúng một chức danh có thẩm quyền phê duyệt việc tiếp tục sử dụng kết quả sau xác minh: … |
| Tự động thế nào | Phương pháp Người 1 đã chọn: đối chiếu kết quả từ các nguồn hoặc phương pháp điều hướng độc lập; **CHỜ NGƯỜI 1 XÁC NHẬN:** chọn nguồn/phương pháp cụ thể, cách bảo đảm tính độc lập, thời điểm chạy và cơ chế tự động đối chiếu, cảnh báo, yêu cầu xác minh: … |
| Bằng chứng để lại | Kết quả đối chiếu, nhật ký cảnh báo, trạng thái xử lý và bản ghi phê duyệt, theo định hướng Người 1 |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **CHỜ NGƯỜI 1 XÁC NHẬN:** tham số, nguồn, khoảng ước tính và giả định cho hai vế của phép so sánh: …; dữ liệu thiệt hại còn chờ phần A7 của Người 3, các giả định riêng cho kiểm soát do Người 1 chốt; chưa có căn cứ để kết luận kiểm soát đáng làm hoặc rẻ nhất |

**Đối chiếu rubric:** bằng chứng để lại đã được mô tả; ngưỡng chưa định lượng, người ký chưa có chức danh và tự động hóa chưa có cách chạy cụ thể, nên Thẻ 1 chưa đạt đủ bốn tiêu chí. Mục đáng làm không cũng còn thiếu tham số và giả định.

**Đối chiếu mục đích:** định hướng Thẻ 1 kiểm tra kết quả điều hướng trong vận hành; Thẻ 2 hiện có kiểm tra đơn vị và giá trị tại giao tiếp AMD. Hai định hướng khác nhau theo nội dung đã ghi; Thẻ 3 còn trống nên chưa thể xác nhận Thẻ 1 khác Thẻ 3.

**Bằng chứng để người học tự lựa chọn nguồn đối chiếu:** NASA, tr. 18, đoạn MPL Recommendation ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)) và tr. 22, đoạn về so sánh dữ liệu ([tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)). Khuyến nghị cho MPL là tài liệu tham khảo khi thiết kế đề xuất, không chứng minh MCO đã có thẻ kiểm soát này.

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
